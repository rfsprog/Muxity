# Christian Community App — Phased Implementation Plan

## System Overview

A multi-tenant social platform for churches. Each church runs its own independent
community ("tenant"): staff post **projects** and **events**, disciples (regular
members) browse a **calendar**, join **groups/ministries**, and **volunteer** for
roles/slots on projects. Social feed and discipleship-pathway tracking are
explicitly deferred past MVP (see Scope Decisions below).

This is planned as a **standalone product** — it does not reuse Muxity's video
pipeline. If sermon/livestream hosting is wanted later, Muxity's HLS pipeline is
a candidate to embed, but that's out of scope for this plan.

---

## Scope Decisions (locked in for this plan)

| Decision | Answer |
|---|---|
| Relation to Muxity | Separate product; no shared code/infra with the video pipeline |
| MVP focus | Projects/Events + Volunteering first; social feed & discipleship pathways come later |
| Tenancy | Multi-tenant — each church is its own isolated space; a user can belong to multiple churches |
| Roles | Two-tier: **Church Staff** (create/manage) vs **Disciples** (browse/join/volunteer) — no per-project custom permission roles |

---

## Open Questions to Resolve Before/During Phase 1

These weren't asked yet and materially affect the data model — flagging rather
than guessing:

1. **Volunteer safeguarding**: churches running children's/youth ministry
   projects typically require background checks before someone can sign up for
   those roles. Do we need a "requires clearance" flag on volunteer slots and a
   clearance-status field on disciple profiles? (Recommend: yes, even if the
   actual background-check integration is a later phase — the data model should
   support it from day one so it isn't a painful migration.)
2. **Invite/join model**: does a disciple join a church via public directory
   search, invite code/link, or admin-added-only? Affects onboarding UX.
3. **Notification channels**: push (mobile), email, SMS, or in-app only for MVP?
4. **Web-first vs mobile-first**: affects frontend stack choice in Phase 1.

---

## Architecture Summary

```
┌─────────────────────────────────────────────────────────────┐
│                      Clients (Web / Mobile)                 │
└───────────────────────────┬───────────────────────────────────┘
                            │
                   ┌────────▼─────────┐
                   │      API          │
                   │  Auth, Tenants,   │
                   │  Projects/Events, │
                   │  Groups, Calendar │
                   └────────┬──────────┘
                            │
                   ┌────────▼──────────┐
                   │     Database       │
                   │  Tenant-scoped:    │
                   │  Users, Memberships│
                   │  Projects, Events, │
                   │  Slots, Groups     │
                   └────────┬──────────┘
                            │
                   ┌────────▼──────────┐
                   │  Notification      │
                   │  Service (async)   │
                   │  email/push queue  │
                   └────────────────────┘
```

---

## Core Data Model

| Entity | Key Fields | Notes |
|---|---|---|
| `Tenant` (Church) | Id, Name, Slug, Address, TimeZone, CreatedAt | Top-level isolation boundary |
| `User` (person) | Id, Email, DisplayName, AuthProvider, CreatedAt | Global identity, can span tenants |
| `Membership` | UserId, TenantId, Role (`Staff` \| `Disciple`), JoinedAt, ClearanceStatus | One row per user-per-church; this is where role lives, **not** on User |
| `Project` | Id, TenantId, Title, Description, Status, CreatedByMembershipId | A volunteering initiative (ongoing or one-off) |
| `Event` | Id, TenantId, ProjectId (nullable), Title, StartAt, EndAt, Location, Capacity | Calendar-visible occurrence; a Project can have zero, one, or many Events |
| `VolunteerSlot` | Id, ProjectId or EventId, Label, CapacityNeeded, RequiresClearance | e.g. "Kitchen Team", "Greeter" — a label, not a permission role |
| `SlotSignup` | SlotId, MembershipId, Status (`Requested`\|`Confirmed`\|`Waitlisted`\|`CheckedIn`) | Volunteer's claim on a slot |
| `Group` (Ministry/Small Group) | Id, TenantId, Name, Description | e.g. "Youth Ministry", "Wednesday Small Group" |
| `GroupMembership` | GroupId, MembershipId, JoinedAt | Join/leave a group |
| `RSVP` | EventId, MembershipId, Status (`Going`\|`Interested`\|`Declined`) | For events without volunteer slots — plain attendance |

`Membership.Role` is the entire permission model for MVP: **Staff** can create/edit
Projects, Events, Groups, and Slots within their Tenant; **Disciple** can browse,
RSVP, join Groups, and sign up for Slots.

---

## Phase 1 — Foundation & Multi-Tenancy

**Goal:** A user can sign up, create or join a church, and see their membership role.

- [ ] Auth (email/password or OIDC — pick based on Open Question #2's onboarding model)
- [ ] `Tenant` CRUD: create church, set name/timezone/address
- [ ] `Membership`: join a tenant (via invite link/code), default role `Disciple`
- [ ] First staff member of a new tenant is auto-promoted to `Staff` (the creator)
- [ ] `POST /tenants/{id}/invite` — Staff generates invite link/code (Open Question #2)
- [ ] `GET /me/memberships` — list all churches the current user belongs to, with role per church
- [ ] Tenant-scoping middleware: every API call after auth resolves `TenantId` from route/header and enforces row-level isolation

**Deliverable:** Multi-church signup/join flow works; roles are enforced at the API layer.

---

## Phase 2 — Projects, Events & Volunteering (MVP core)

**Goal:** Staff post a project/event with volunteer slots; disciples sign up.

### 2.1 Projects & Events (Staff)
- [ ] `POST /projects` — title, description, optional linked events
- [ ] `POST /projects/{id}/events` or standalone `POST /events` — start/end, location, capacity
- [ ] `PATCH`/`DELETE` on both, restricted to `Staff` role in that tenant
- [ ] `POST /events/{id}/slots` — define volunteer slots (label, capacity, `RequiresClearance`)

### 2.2 Discovery & Signup (Disciple)
- [ ] `GET /tenants/{id}/projects` — list active projects
- [ ] `GET /tenants/{id}/events?from=&to=` — list events in a date range
- [ ] `POST /slots/{id}/signup` — claim a slot; auto-waitlist if capacity full
- [ ] `POST /events/{id}/rsvp` — plain RSVP for events without slots
- [ ] `DELETE /slots/{id}/signup` — withdraw, promotes next waitlisted signup
- [ ] If slot `RequiresClearance = true` and the disciple's `ClearanceStatus` isn't cleared, signup returns a clear error (not a silent block) — actual clearance workflow is a later phase

### 2.3 Staff Management View
- [ ] Roster per event/project: who signed up for what slot, waitlist, check-in status
- [ ] `POST /slots/{id}/signups/{signupId}/check-in` — mark attendance day-of

**Deliverable:** End-to-end: staff posts an event with volunteer roles, disciples find it and sign up, staff sees the roster.

---

## Phase 3 — Calendar & Groups

**Goal:** Users can browse a real calendar and belong to ongoing groups, not just one-off events.

- [ ] `Group` CRUD (Staff creates ministries/small groups)
- [ ] `POST /groups/{id}/join` / `leave` (Disciple)
- [ ] Events can optionally belong to a `Group` (e.g. all Youth Ministry events)
- [ ] Calendar views: tenant-wide calendar, "my calendar" (joined groups + signed-up events + RSVP'd events), group-scoped calendar
- [ ] iCal feed export (`/calendar/{membershipId}.ics`) so it syncs into Google/Apple Calendar
- [ ] Filter/search events by group, date range, "needs volunteers"

**Deliverable:** A disciple can subscribe to their personal calendar externally and discover events through groups they've joined.

---

## Phase 4 — Notifications & Engagement

**Goal:** Keep volunteers informed without staff manually chasing people.

- [ ] Notification service (async queue) — event reminders (24h/1h before), slot-confirmed, waitlist-promoted, event-updated/cancelled
- [ ] Channel choice per Open Question #3 (start with email; push if mobile-first)
- [ ] Staff broadcast: "message everyone signed up for Event X"
- [ ] Volunteer hours report: per-disciple and per-project totals (useful for church records)

**Deliverable:** Automated reminders reduce no-shows; staff get lightweight reporting.

---

## Phase 5 — Social Layer & Discipleship Pathways (post-MVP)

Deferred per scope decision — full breadth was explicitly de-prioritized for MVP.

- [ ] Posts/feed scoped to a Group or Tenant (not a public global feed, to avoid cross-denominational moderation issues)
- [ ] Comments, prayer requests, testimonies
- [ ] Discipleship pathway: sequential steps/courses a disciple progresses through
- [ ] Mentor assignment (a Staff or senior Disciple mentors N disciples) — this likely needs a role richer than the two-tier model; revisit RBAC here
- [ ] Content moderation tools (report/hide/mute) scoped per tenant since each church moderates its own space

**Deliverable:** Social/discipleship features layered on top of the working events platform, without having blocked MVP on them.

---

## Phase 6 — Admin, Trust & Safety, Multi-Tenant Ops

- [ ] Church admin dashboard: membership management, role promotion/demotion, remove member
- [ ] Volunteer clearance workflow: upload/track background-check status, gate `RequiresClearance` slots (Open Question #1)
- [ ] Data export (GDPR/member data requests), tenant-level data deletion
- [ ] Subscription/billing per tenant if this becomes a paid SaaS (plan tiers, member limits)
- [ ] Audit log for Staff actions (who edited/deleted what)

---

## Phase 7 — Scale & Mobile

- [ ] Native mobile app or PWA (decision depends on Open Question #4)
- [ ] Push notification infrastructure (APNs/FCM)
- [ ] Observability: structured logging, health checks, metrics
- [ ] Backups & multi-region considerations if usage grows beyond a handful of churches

---

## Phase Summary

| Phase | Focus | Key Deliverable |
|---|---|---|
| 1 | Foundation & Multi-Tenancy | Sign up, create/join a church, roles enforced |
| 2 | Projects, Events & Volunteering | **MVP** — post events with volunteer slots, disciples sign up, staff sees roster |
| 3 | Calendar & Groups | Personal/group calendars, iCal export, group join/leave |
| 4 | Notifications & Engagement | Reminders, broadcasts, volunteer-hour reporting |
| 5 | Social Layer & Discipleship | Feed, prayer requests, discipleship pathways, mentoring |
| 6 | Admin, Trust & Safety | Clearance workflow, audit log, billing |
| 7 | Scale & Mobile | Native/PWA app, push infra, observability |

The Deployment Track below is not a numbered phase — it runs in parallel,
starting alongside Phase 1, so there's always a working self-hosted
environment to deploy each phase's features into as they land.

---

## Deployment Track — Self-Hosted Docker + GitHub Actions (parallel track)

**Decision:** this app deploys as a Docker Compose stack on the owner's home
server. A self-hosted GitHub Actions runner installed on that server picks up
deploy jobs, so `git push` results in a live redeploy without any cloud
hosting cost. Setup instructions for the server side live in
[`SELF_HOSTED_SETUP.md`](./SELF_HOSTED_SETUP.md).

### D1 — Runner & Server Prep (parallel with Phase 1)
- [ ] Docker Engine + Compose plugin installed on the home server
- [ ] GitHub Actions self-hosted runner registered to this repo, running as a
      systemd service (survives reboot/crash), labeled e.g.
      `[self-hosted, community-app]` so workflows can target it specifically
- [ ] Deploy directory convention on the server (e.g. `/opt/community-app/`)
      holding `docker-compose.yml` + a `.env` that is **never committed to
      git**
- [ ] Reverse proxy in front of the stack (Caddy recommended — automatic
      Let's Encrypt TLS) so only 80/443 are exposed; every app service stays
      on the internal Docker network
- [ ] Host firewall: only 80/443 open publicly; SSH restricted to
      LAN/VPN only

### D2 — CI: Build & Deploy Pipeline (parallel with Phase 2+, once services exist)
- [ ] `.github/workflows/community-app-deploy.yml`: build job on
      `ubuntu-latest` builds each service's Docker image and pushes to GHCR
      (tagged with commit SHA + `latest`)
- [ ] Deploy job runs `runs-on: [self-hosted, community-app]` — i.e. on the
      home server itself — and does `docker compose pull && docker compose up
      -d --remove-orphans`, then prunes dangling images
- [ ] Secrets (DB password, JWT signing key, SMTP creds, etc.) live in GitHub
      Environment secrets and/or a `.env` that's provisioned once on the
      server and left alone — the workflow should never need to print or
      recreate real secrets on every run
- [ ] Use a GitHub **Environment** (e.g. `home-server`) with required
      reviewers if you want a manual approval gate before deploys go live

### D3 — Observability & Backups (parallel with Phase 6-7)
- [ ] Nightly `pg_dump` cron on the host, rotated (e.g. keep 14 days), copied
      offsite (a home server has no redundancy by default — a disk failure
      without an offsite backup is unrecoverable)
- [ ] Deploy success/failure notification (ntfy.sh, Discord/Slack webhook, or
      email) as the last step of the deploy job
- [ ] Basic health checks (`GET /health`) polled by a lightweight uptime
      monitor (e.g. Uptime Kuma, itself just another container in the same
      compose stack)

### Risk: home server as a single point of failure
No cloud provider SLA backs this — uptime depends on home power/internet, and
there's no automatic failover. Mitigate with: automated offsite backups (D3),
a documented restore procedure (restore from `pg_dump` + redeploy via the same
compose file), and treating the reverse-proxy TLS cert renewal and OS security
updates as routine maintenance, not one-time setup.

---

## Key Technology Decisions (recommendation, open to change)

| Concern | Suggested Choice | Rationale |
|---|---|---|
| Backend | Any typed web framework the team is comfortable with | Not locked to Muxity's .NET stack since this is a separate product — pick based on team familiarity |
| Database | Postgres | Relational, tenant-scoped rows with foreign keys map cleanly to the Membership/Project/Event model; strong support for row-level security for tenant isolation |
| Auth | OIDC or email/password + JWT | Depends on Open Question #2 (invite-only vs public join) |
| Frontend | Responsive web app first, PWA-installable | Defers native mobile cost until Phase 7 while still giving an "app-like" experience |
| Notifications | Transactional email first (e.g. SES/Postmark), push added in Phase 7 | Matches MVP scope; push requires mobile app investment |
| Multi-tenancy | Shared DB, `TenantId` column + row-level security | Simpler ops than DB-per-tenant; revisit if a church needs hard data isolation guarantees |
| Deployment | Docker Compose on a self-hosted home server, deployed via a self-hosted GitHub Actions runner installed on that server | No cloud hosting cost, full control over church-member PII; see Deployment Track below and `SELF_HOSTED_SETUP.md` |

---

## Risks / Things to Watch

- **Two-tier roles may not survive Phase 5.** Mentor/mentee and discipleship pathways likely need a richer permission model (e.g. "Group Leader" scoped to one group). Don't over-invest in the two-tier model being permanent — design `Membership.Role` so it's extendable (e.g. an enum today, but keep it isolated behind a permissions-check function rather than scattered `if role == Staff` checks).
- **Safeguarding/clearance is a liability issue, not just a feature.** If churches use this for children's ministry volunteer signups, get this right before real usage — recommend resolving Open Question #1 explicitly with the user before Phase 2 ships to production.
- **Cross-tenant social features are a moderation trap.** Keeping feed/discipleship content scoped per-tenant (Phase 5) sidesteps the doctrine-dispute/cross-denominational moderation problem that a shared global network would create.
