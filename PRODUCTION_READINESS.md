# Muxity — Production Readiness Plan

An audit of the current codebase (all 7 phases of PLAN.md implemented) and a phased plan to
close the gaps between "feature-complete demo" and "production-ready service."

Legend: 🔴 blocker — must fix before any public deployment · 🟠 high — fix before real traffic ·
🟡 medium — fix within the first iterations after launch.

---

## Part 1 — Audit: What Exists vs. What's Missing

### What is already solid

- Clean 5-project layout with a shared kernel (`Muxity.Shared`); vertical-slice endpoints (FastEndpoints).
- Refresh-token rotation is atomic (`FindOneAndUpdateAsync` marks tokens used) and tokens have a TTL index.
- OIDC ID-token validation goes through the providers' discovery documents/JWKS with lifetime + audience checks.
- Transcode jobs are claimed atomically in MongoDB, RabbitMQ uses manual acks, prefetch=1, durable queues and a DLQ routing key.
- Streaming key lookups are cached in-memory; segment responses set immutable-friendly `Cache-Control`.
- Deployment story exists on three targets (Compose, Helm, Azure Bicep) with CI image builds.

### Gap summary

| Area | State | Severity |
|---|---|---|
| Tests | **Zero test projects** in the solution | 🔴 |
| Health endpoints | Helm probes & compose healthchecks hit `/health` — **no service implements it**; K8s pods will crash-loop | 🔴 |
| Path traversal | User-controlled filename & route segments flow into storage paths | 🔴 |
| Secrets | Default `CHANGE_ME` JWT secret accepted at runtime; secrets in appsettings/.env | 🔴 |
| Refresh tokens | Stored **in plaintext** in MongoDB | 🟠 |
| Observability | No structured logging, no metrics, no tracing, no error handler | 🟠 |
| Job resilience | Claimed jobs orphaned on worker crash; no retry policy; DLQ never drained; no RabbitMQ reconnect | 🟠 |
| Upload pipeline | Orphaned files/records on partial failure; content-type trusted from client; no resumable upload | 🟠 |
| CI/CD | No PR validation (build/test), no vuln scanning, deploy-on-push-to-main only | 🟠 |
| AuthZ / abuse | No logout/revocation, no per-user quotas, rate limiting only on streaming, not on auth/upload | 🟠 |
| Repo hygiene | No `.gitignore`, no LICENSE, 2-line README, no `.editorconfig`, no Dependabot | 🟡 |
| Scale-out correctness | In-memory rate limiter and key cache break behind >1 replica | 🟡 |

---

## Part 2 — Detailed Findings

### 2.1 Security 🔴

1. **Path traversal via uploaded filename.** `UploadEndpoint` builds
   `rawStoragePath = $"raw/{videoId}/{req.File.FileName}"` (src/Muxity.Api/Features/Videos/UploadEndpoint.cs:114).
   `LocalStorageProvider.FullPath` just does `Path.Combine(BasePath, path)` with no `..` rejection
   (src/Muxity.Shared/Storage/LocalStorageProvider.cs:57-60). A filename like `../../etc/cron.d/x`
   writes outside the storage root. Same class of issue in `SegmentEndpoint`/`QualityPlaylistEndpoint`,
   where `{quality}` and `{segment}` route values are concatenated into storage paths.
   *Fix:* never use the client filename (store as `raw/{videoId}/source.{ext}` with a whitelisted
   extension); canonicalize (`Path.GetFullPath`) and verify the result stays under `BasePath`;
   validate route params against `^[A-Za-z0-9_-]+$` / `^seg_\d+\.ts$`.

2. **FFmpeg argument injection.** `FfmpegService.BuildFfmpegArgs` interpolates file paths into a
   single argument string with quotes (src/Muxity.Transcoder/Services/FfmpegService.cs:231-263). A
   filename containing `"` breaks out and injects arbitrary ffmpeg options. *Fix:* switch to
   `ProcessStartInfo.ArgumentList` (no shell-style parsing), which also becomes moot once uploads
   are renamed server-side (fix #1).

3. **Plaintext refresh tokens.** `TokenService.IssueAndPersistAsync` stores the raw token
   (src/Muxity.Api/Services/Auth/TokenService.cs:43-50). A DB leak = full account takeover for 30 days.
   *Fix:* store only `SHA-256(token)`; look up by hash. Add reuse detection: if a *used* token is
   presented, revoke the whole token family (standard rotation-theft response).

4. **No logout / revocation.** There is no endpoint to revoke refresh tokens and no way to kill a
   session. *Fix:* `POST /auth/logout` (revoke current family), plus revoke-all on user demand.

5. **Weak-secret startup acceptance.** Services throw only when `Jwt:Secret` is *missing* — the
   committed default `CHANGE_ME_...` is happily accepted. *Fix:* fail startup if the secret is the
   known placeholder or < 32 bytes; long-term move to asymmetric signing (RS256/ES256) so the
   Streaming service only needs the public key instead of the shared HMAC secret.

6. **Secrets management.** Real values are expected in `appsettings.json`/`infra/.env`. *Fix:* wire
   Azure Key Vault (Bicep already deploys to ACA — use managed identity + secret refs), K8s secrets
   via external-secrets, and document that env vars are the only supported secret channel.

7. **Streaming keys are eternal bearer tokens.** `TranscoderWorker.CreateStreamingKeyAsync` creates
   keys with no `ExpiresAt`; anyone who ever obtains a key can stream a *private* video forever, and
   `StreamingKeyService` never re-checks visibility or ownership. *Fix:* short-lived signed keys for
   private videos (e.g. 6-hour expiry, re-issued by the API to authorized viewers), key revocation
   on visibility change, and a `Revoked` flag checked in `ResolveAsync`.

8. **Missing HTTP hardening.** No HSTS/HTTPS redirection (fine if TLS terminates at ingress — must be
   documented/enforced there), no security headers (`X-Content-Type-Options`, `Referrer-Policy`,
   CSP for the Blazor app), Kestrel request-body limit is a global 10 GB (should be per-endpoint:
   10 GB on `/videos/upload`, ~1 MB everywhere else).

9. **No rate limiting on auth or upload.** Only `/stream/*` is limited. Auth endpoints are a
   brute-force/enumeration target; upload is a disk-exhaustion target. *Fix:* per-IP fixed-window
   limits on `/auth/*`; per-user concurrent-upload cap and daily quota (bytes + count) on upload.

### 2.2 Correctness & resilience 🟠

10. **Health endpoints don't exist but infra expects them.** Helm liveness/readiness probes call
    `/health` and `/health/ready` (infra/helm/muxity/templates/api/deployment.yaml:44-51) and
    docker-compose healthchecks curl `/health` — nothing registers them. On K8s the pods will be
    killed in a loop. *Fix:* `AddHealthChecks()` with MongoDB, RabbitMQ and storage checks; map
    `/health` (liveness = process up) and `/health/ready` (readiness = dependencies reachable).

11. **Orphaned transcode jobs.** A worker that crashes (or is OOM-killed) after claiming a job
    leaves it `Claimed`/`Processing` forever; the RabbitMQ redelivery goes to another worker, which
    then *cannot claim it* (claim filter requires `Status == Queued`) and silently drops it —
    message ack'd, video stuck in `Transcoding`. *Fix:* worker heartbeat on the job document; a
    reaper (in the API or a worker sidecar) that re-queues jobs whose heartbeat is stale; allow
    claiming jobs in `Claimed/Processing` state when `WorkerNodeId`'s node is dead.

12. **Upload is not transactional.** Video doc → file upload → job doc → MQ publish run in sequence
    with no compensation: a failure at any step leaves an orphaned doc or file, and a RabbitMQ
    outage means the video stays `Pending` forever. *Fix:* adopt the outbox pattern (persist the
    message in Mongo in the same logical step, background dispatcher publishes with retry), and a
    janitor job that deletes `Pending` videos older than N hours plus their raw files.

13. **No RabbitMQ reconnect.** `JobConsumer` connects once in `StartAsync`; if the broker restarts,
    the transcoder idles forever. `RabbitMqPublisher` re-creates a closed channel but has no retry
    policy around publishing. *Fix:* enable automatic recovery (`AutomaticRecoveryEnabled`,
    `TopologyRecoveryEnabled`) + Polly retry with backoff on publish; surface connection state in
    the readiness check.

14. **DLQ is declared but never drained.** Failed jobs land in `transcode_jobs.dlq` and rot. *Fix:*
    retry with backoff (delayed-message redelivery, capped attempts recorded on the job doc) before
    DLQ; expose DLQ depth as a metric + alert; add an admin "requeue job" endpoint.

15. **Graceful shutdown loses work.** `TranscoderWorker` runs jobs via fire-and-forget `Task.Run`
    tied to `stoppingToken`; on SIGTERM an in-flight 30-minute transcode is killed mid-way and the
    message may already be nack'd/DLQ'd. *Fix:* track in-flight tasks, on shutdown stop consuming,
    wait up to `terminationGracePeriodSeconds` for completion, otherwise nack **with requeue**;
    raise the K8s grace period for the transcoder (e.g. 600 s).

16. **Progress-report bug.** The condition
    `parsed.Percent != last && (now - lastReport).TotalSeconds >= 5 || parsed.Percent == 100`
    (FfmpegService.cs:166-167) misgroups due to precedence — the 100% short-circuit fires on every
    late line, and throttling logic is wrong. Parenthesize properly.

17. **Video deletion never cleans storage.** `DeleteVideoEndpoint` soft-deletes and leaves raw +
    HLS + thumbnail files forever ("deferred to a background job" that was never built). *Fix:*
    background cleanup queue: on delete, enqueue a storage-purge job; also lifecycle policy for raw
    uploads after successful transcode (raw file is never needed again — currently kept forever).

18. **Content-type validation trusts the client.** Upload checks `req.File.ContentType` only.
    *Fix:* after upload, `ffprobe` the file in the worker as a validation gate (it already probes
    duration — reject when duration=0/no video stream) and cap resolution ladder to source height
    (currently a 480p source is upscaled to 1080p, wasting CPU and storage).

### 2.3 Observability 🟠

19. **No structured logging.** Add Serilog (JSON console output) with request logging, correlation
    IDs propagated API → MQ message → worker (put `TraceId` in `TranscodeJobMessage`).
20. **No metrics/tracing.** Add OpenTelemetry (traces + metrics + logs export via OTLP):
    ASP.NET Core + MongoDB driver + RabbitMQ instrumentation. Key custom metrics: uploads/min,
    transcode duration & queue latency per preset, DLQ depth, active streams, segment latency,
    storage bytes. Wire Prometheus scraping in Helm; Azure Monitor/App Insights on ACA.
21. **No global error handling.** Unhandled exceptions return raw 500s. Add ProblemDetails
    (`AddProblemDetails` + FastEndpoints error handler), never leak stack traces in production.
22. **No alerting/runbooks.** Define SLOs (upload success rate, time-to-ready p95, stream 5xx rate)
    and alert rules; add a `docs/runbooks/` for the top failure modes (broker down, DLQ growth,
    storage full, stuck jobs).

### 2.4 Testing & CI/CD 🔴

23. **No tests.** Target pyramid:
    - Unit: `TokenService` (rotation, reuse-detection), `StreamingKeyService`, `FfmpegProgressParser`,
      storage-path sanitization (the traversal cases above), quality-ladder selection.
    - Integration (Testcontainers: MongoDB, RabbitMQ, MinIO): auth flow, upload → job publish,
      claim/heartbeat/reaper, playlist/segment endpoints incl. key expiry.
    - E2E smoke (compose in CI): upload tiny fixture video → poll status → fetch master playlist →
      fetch one segment. This one test protects the entire happy path.
24. **CI gaps.** `azure-deploy.yml` builds images and deploys straight from a push to `main`.
    Add: PR workflow (`dotnet build` + `dotnet test` + `dotnet format --verify-no-changes`),
    CodeQL + `dotnet list package --vulnerable`, Trivy scan on images, Dependabot (nuget,
    github-actions, docker), branch protection requiring the PR workflow, deploy gated on tests,
    staging environment + manual approval for prod, image tags pinned to digest in deploys.
25. **Supply-chain basics.** Enable NuGet lock files, pin GitHub Action versions to SHAs,
    add `Directory.Build.props` with `TreatWarningsAsErrors` + nullable enforced solution-wide.

### 2.5 Scale-out correctness 🟡

26. **In-memory state breaks behind replicas.** Rate limiter partitions and the streaming-key cache
    are per-instance; N replicas ⇒ N× the intended rate limit and stale-key windows differ per pod.
    *Fix:* Redis for both (distributed rate limit counters + key cache with pub/sub invalidation on
    revocation). Redis is also the natural home for future view-count/session state.
27. **Single-flight uploads through the API.** 10 GB bodies proxied through the API pod (memory OK
    since streamed, but slow, ties up ingress, no resume). *Fix (post-launch):* presigned direct-to-S3
    multipart upload (tus or S3 multipart), API only issues the presigned URLs and finalizes.
28. **MongoDB**: enable retryable writes explicitly, add `maxPoolSize` tuning, page all list
    endpoints with cursor-based pagination (verify `ListVideos/Search` aren't unbounded), move text
    search to Atlas Search / OpenSearch when catalog grows.

### 2.6 Product gaps for a video platform 🟡

29. Upload resume + client-side chunking (large files over flaky connections).
30. Viewer analytics (view counts, watch time) — needed for creators; feed from segment logs.
31. Admin surface: requeue jobs, ban users, storage stats, DLQ browser.
32. User quotas & moderation hooks (abuse: copyrighted/illegal content, storage bombing).
33. Blazor web hardening: keep access token in memory + refresh token in `HttpOnly` cookie
    (verify current `AuthStateService` isn't using `localStorage` — XSS-stealable), add CSP.
34. Subtitle/caption support and audio-only rendition (accessibility + bandwidth).

### 2.7 Repo hygiene 🟡

35. Add `.gitignore` (bin/obj/.vs/.idea/*.user/.env.local) — **currently none**, one `dotnet build`
    away from committing binaries. Add LICENSE, expand README (quickstart, architecture link,
    config reference), `.editorconfig`, `CONTRIBUTING.md`, `CLAUDE.md` for agent sessions,
    PR template, CODEOWNERS.

---

## Part 3 — Execution Plan

### Phase A — Stop-the-bleeding (security & correctness blockers) · ~1 week
> Exit criteria: no known path to RCE/traversal/token theft; services boot healthy on K8s.

- [ ] A1. Sanitize all storage paths: server-generated filenames on upload, canonical-path check in
      `LocalStorageProvider`, strict regex validation on `{key}/{quality}/{segment}` route params. (#1)
- [ ] A2. `ProcessStartInfo.ArgumentList` in `FfmpegService`; fix progress-condition precedence. (#2, #16)
- [ ] A3. Hash refresh tokens (SHA-256) + reuse-detection revocation + `POST /auth/logout`. (#3, #4)
- [ ] A4. Startup guard: reject placeholder/short JWT secret; per-endpoint body-size limits. (#5, #8)
- [ ] A5. Implement `/health` + `/health/ready` (Mongo, RabbitMQ, storage checks) in API, Streaming,
      and a lightweight TCP/health file for the Transcoder; align Helm/compose probes. (#10)
- [ ] A6. Add `.gitignore`, LICENSE, `.editorconfig`, `Directory.Build.props` (warnings-as-errors). (#25, #35)

### Phase B — Test foundation & CI gate · ~1–2 weeks
> Exit criteria: PRs blocked on green build+tests; happy-path E2E runs in CI.

- [ ] B1. Create `tests/` with `Muxity.UnitTests`, `Muxity.IntegrationTests` (Testcontainers). (#23)
- [ ] B2. Unit tests for everything touched in Phase A (regression-lock the security fixes).
- [ ] B3. Integration tests: auth rotation, upload→publish, key resolution/expiry.
- [ ] B4. E2E smoke via docker-compose in CI with a 5-second fixture video.
- [ ] B5. PR workflow (build/test/format), CodeQL, Trivy, Dependabot; branch protection;
      gate `azure-deploy.yml` on the test job; pin action SHAs. (#24)

### Phase C — Resilience of the pipeline · ~2 weeks
> Exit criteria: kill any pod at any time and every upload still reaches `Ready` or `Failed` with a reason.

- [ ] C1. Job heartbeats + stale-job reaper + reclaim semantics. (#11)
- [ ] C2. Outbox pattern for job publish + janitor for orphaned `Pending` videos/files. (#12)
- [ ] C3. RabbitMQ auto-recovery + Polly retry on publish; readiness reflects broker state. (#13)
- [ ] C4. Retry-with-backoff before DLQ, attempt count on job doc, DLQ depth metric,
      admin requeue endpoint. (#14, #31 partial)
- [ ] C5. Graceful shutdown: drain in-flight transcodes, requeue on timeout, raise K8s grace period. (#15)
- [ ] C6. Storage cleanup worker: purge on delete; delete raw file after successful transcode. (#17)
- [ ] C7. ffprobe validation gate + cap ladder at source resolution. (#18)

### Phase D — Observability & operations · ~1 week
> Exit criteria: a stuck video is diagnosable from dashboards alone, no pod exec needed.

- [ ] D1. Serilog JSON logs + correlation ID through MQ. (#19)
- [ ] D2. OpenTelemetry traces/metrics; Prometheus scrape config in Helm; App Insights on ACA. (#20)
- [ ] D3. ProblemDetails error handling everywhere. (#21)
- [ ] D4. Dashboards + alert rules for the SLOs; `docs/runbooks/`. (#22)
- [ ] D5. Secrets to Key Vault (ACA managed identity) / external-secrets (K8s); rotate the
      committed placeholder secrets everywhere. (#6)

### Phase E — Production auth & streaming hardening · ~1–2 weeks
> Exit criteria: private videos are actually private; abuse has a cost ceiling.

- [ ] E1. Expiring streaming keys for private videos + revocation check + re-issue endpoint. (#7)
- [ ] E2. Move to RS256 signing; Streaming validates with public key only. (#5)
- [ ] E3. Rate limits on `/auth/*` and upload; per-user storage/upload quotas. (#9, #32)
- [ ] E4. Redis-backed rate limiting + streaming-key cache (multi-replica correctness). (#26)
- [ ] E5. Blazor token storage review (memory + HttpOnly refresh cookie), CSP, security headers. (#8, #33)

### Phase F — Scale & product polish · ongoing
- [ ] F1. Presigned direct-to-storage multipart/resumable uploads. (#27, #29)
- [ ] F2. Cursor pagination audit; Atlas Search when needed. (#28)
- [ ] F3. View analytics pipeline. (#30)
- [ ] F4. Admin dashboard (jobs, DLQ, users, storage). (#31)
- [ ] F5. Captions + audio-only rendition. (#34)
- [ ] F6. README/docs expansion, CONTRIBUTING, CODEOWNERS, PR template. (#35)

### Suggested sequencing

Phases A and B are strictly first and in order — A because the issues are exploitable, B because
every later phase needs the safety net. C/D can run in parallel if two people are on it; E follows D
(needs Redis + secrets infra); F is backlog. Total to "production ready with confidence":
**roughly 6–8 focused weeks** for one engineer, ~4 with two.
