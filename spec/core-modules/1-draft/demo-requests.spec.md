# Core Module Spec: Demo Requests — Request a Demo

**Implements:** no PRD requirement yet: lead capture is not in [`OBS_B2B_Platform_PRD.md`](../../../documents/PRD/OBS_B2B_Platform_PRD.md) and nothing in it has been proposed. It follows `SEC-03` (what a stranger types stays out of logs and monitoring), `SEC-09` (per-person limits against spam) and `ADM-01` (a team never reads another party's records), and uses `SEC-07`'s fan-data rules as the yardstick for what is **not** yet covered (see "Not built / open").

**Depends on:** [`fan-support.spec.md`](fan-support.spec.md): the channel this one is deliberately kept apart from, the fan app's side menu, and the report form it links from. [`admin-surface.spec.md`](admin-surface.spec.md): the OBS Internal nav section and the rule that Overboard staff are a property of the user, not the active organization. [`admin-lists.spec.md`](admin-lists.spec.md): how the console pages a list. [`../../webapp/fan-preview-mode.spec.md`](../../webapp/fan-preview-mode.spec.md): what the console's phone preview offers. [`prize-delivery.spec.md`](prize-delivery.spec.md): the mail transport and sender the notification rides on.

**Status:** Draft. Built on `b2b-lead-capture` in `overboard-b2b-template`, and uncommitted in `obs-b2b-shared`, `overboard_sports_backend` and `obs-b2b-admin-frontend` (2026-11-28; the demo-booked flag added the same day). Not merged, not deployed. The spec is written from that code.

**Revised 2026-11-28 (owner):** a demo request carries only what the person typed, the team app it was submitted from, and the time. The `source` (which door the person used) and the `contestId` (the contest the page was opened from) are removed in every layer: model, request body, admin row and filter, notification email, log line, the fan app's link state and the console's "Opened from" column and filter. `organizationId` and `fanId` stay (the daily limit counts by `fanId`, and the fan is looked up from it when needed); `membershipId` is not stored. Rule `DR-06` concerned only the contest and is removed; the other rules keep their numbers. No stored row carries a removed field (checked on dev, 2026-11-29), and no code tolerates one.

**Revised 2026-11-28 (owner):** Overboard staff can mark a **demo as booked** for a demo request, and mark it **not booked** again. The model gains one optional field, `demoBookedAt`; the staff list gains a `status` filter (`not_booked` or `booked`) and returns `demoBookedAt`; a new staff route, `PATCH /admin/demo-requests/:id`, sets or clears it; the console's Demo requests tab gains a Demo status filter, a Demo column and a button on each row. Each change is audited (`demo_request_booked`, `demo_request_unbooked`, ids only). Rule `DR-04` ("read-only") is replaced; reply and delete stay out. Rows stored before this have no `demoBookedAt` and read as no demo booked, so nothing is migrated.

**Revised 2026-11-28 (owner):** the flag means a demo has been booked with the person, for Overboard's own team to check off; it does not say the request has been dealt with. Every request starts as "No demo booked" and staff mark it "Demo booked" once a demo is scheduled. `demoBookedAt` records when staff marked it, not the date of the demo. The names, the filter values, the `PATCH` body (`{ demoBooked }`), the audit actions, the console wording and rules `DR-03`/`DR-04` follow.

## Overview

The fan app is white-labelled for a team, and the people in its crowd include people who work for other teams, schools, leagues, venues and sponsors. Today they have no way to say "we want this". A team's own support channel is the wrong place for it, and Overboard has no way to hear it.

**The whole change, in one line:** a signed-in fan opens **Request a demo** from the side menu (or from a link under the Report a problem form), says who they are, where they work and what kind of organization it is, and Overboard gets a record on the console's Support inbox, under its Demo requests tab, and, once an address is configured, an email. The team whose app it was sent from never sees it. A plain "Powered by Overboard" credit also appears on the board page.

**In scope:**

- the `B2BDemoRequest` model and its contracts (`obs-b2b-shared/src/{interfaces/b2b/B2BDemoRequest,models/demo-request,api/b2b/demo-request,api/admin/demo-requests}.ts`, and `DEMO_REQUEST.TOO_MANY_TODAY` in `src/errors/copy.ts`);
- one fan endpoint (`POST /b2b/demo-requests`) and two staff endpoints (`GET /admin/demo-requests`, and `PATCH /admin/demo-requests/:id` for the demo-booked flag);
- the notification email to Overboard;
- the fan app's **For teams** group in the side menu, the Request a demo page (`/for-teams`), and the cross-link under Report a problem;
- the console's **Demo requests** tab on the Support inbox (OBS Internal);
- the "Powered by Overboard" credit as a shared component, and where it is placed.

**Not in scope:**

- **Fan reports.** A demo request is **not** a fan report and is not part of [`fan-support.spec.md`](fan-support.spec.md). Fan reports are a fan's conversation with their own team's support desk, read in that team's console. A demo request is a sales lead for Overboard about some *other* organization. It goes to Overboard, never to the team whose app it was sent from, and it has no thread and no team-side reader, and its only state is whether Overboard staff have marked a demo as booked.
- **A reply or a delete in the console.** Staff can mark a demo as booked or not booked and nothing more (see "Not built / open").
- **Signed-out requests.** Only signed-in members of the team can send one.
- **Anything per team.** There is no switch for a team to hide the menu entry or the credit.
- **A CRM or an outbound sequence.** Overboard follows up by hand, from the email's reply-to or the console's mailto link.

---

## Why a separate collection and channel

Fan reports are tenant-owned: the team reads them and answers. Tell Overboard is a workspace-to-Overboard conversation with a no-fan-PII promise. A demo request fits neither: its words are a stranger's contact details, it belongs to Overboard, and a team that read it would be reading a pitch meant for Overboard about someone else (perhaps a rival). So it is its own collection, `B2BDemoRequest`, tenant-stamped only to record which team's app it came from, and read from Overboard's side only.

---

## The model

`B2BDemoRequest`: one row per request, collection `<prefix>demo_requests`. It holds contact details a person typed, and the fan identifiers needed to limit it.

| Field | Notes |
|---|---|
| `organizationId` | The team whose app the person was using. Set by the server from `?tenant=`. |
| `fanId` | The sender's platform identity. Set by the server from the session, never read from the body. It is what the daily limit counts, and the reference for looking the fan up; nothing else about the fan is copied onto the request. |
| `name` | 1 to 100 characters, trimmed. |
| `email` | A valid email, at most 200 characters, trimmed. |
| `organization` | The team, school, league or venue they want Overboard for. 1 to 120 characters, trimmed. |
| `role` | What kind of organization it is: `team`, `league`, `school`, `venue`, `sponsor`, `other` (`DEMO_REQUEST_ROLES`). The field is named `role` in the code and wire; the fan sees it as "Organization type". |
| `message?` | Optional, at most 1,000 characters, trimmed; an empty one is not stored. |
| `demoBookedAt?` | When Overboard staff marked a demo as booked with this person (not the date of the demo). Absent means **no demo booked**, which is how every new request starts (the fan's request never sets it). Staff can clear it again. Nothing else is kept about it: not who marked it or why; the audit entry records who and when. |
| `createdAt`, `updatedAt` | Timestamps. The only update after creation is staff setting or clearing `demoBookedAt`. |

The role labels both apps show (`DEMO_REQUEST_ROLE_LABELS`): Team, League, School or college, Venue, Sponsor or brand, Something else.

### What is attached without being shown

The form shows the person every field they type. One thing goes with the request that is not a field:

- **The team app** (`organizationId`): from `?tenant=`, so Overboard knows which team's crowd the lead came from.

**Why it is not shown.** It says nothing about the person that they did not already choose, and it is not a personal detail; it is the context of where the request came from, so a lead can be read in context ("a Sponsor, from the Wild's app") without asking the person. The page's lead text says it goes to Overboard; it does not itemize it. This differs from Report a problem, which lists everything attached before Send (`FS-03`); here the open question is whether it should (see "Open questions").

The sender's own fan profile is never read for anything but the name and email prefill on the fan's own screen.

---

## Limits and refusals

One limit, counted in the handler:

| Limit | Value | Counted as | Refusal |
|---|---|---|---|
| Requests in any 24 hours | 3 (`DEMO_REQUEST_DAILY_MAX`) | the fan's requests (`fanId`) created in the last 24 hours, **across every team's app**, not per team | `DEMO_REQUEST.TOO_MANY_TODAY`, 429 |

The count is per person, not per team: the person is asking for the same product whichever app they were in. A request is checked in this order: validation (400), then the daily limit.

**Refusal copy** (`obs-b2b-shared/src/errors/copy.ts`, fan side only):

| Code | HTTP | Fan copy |
|---|---|---|
| `DEMO_REQUEST.TOO_MANY_TODAY` | 429 | "You've already sent 3 requests today. Overboard has your details and will be in touch, or you can try again tomorrow." |

The refusal answers `{ success: false, code, message }` (`demoRequestRefusalSchema`). The page shows the message in a card with a **Back** button in place of the form. Any other failure shows its copy above Send and keeps what the fan typed.

---

## Endpoints

### The fan's: `POST /b2b/demo-requests`

Contract: `obs-b2b-shared/src/api/b2b/demo-request.ts`. Route: `node-server/src/routes/demo-requests/index.ts`. Handler: `src/handlers/demo-requests/fan.ts`.

- **Auth:** `requireMembership`, with `?tenant=` as on every fan call. The sender is the session's and the team is `?tenant=`'s; nothing about who is sending is read from the body. A paused or suspended team's fans are refused by the tenant middleware as for every fan route.
- **Body** (`postDemoRequestRequestSchema`): `{ name, email, organization, role, message? }`. Strings are trimmed; `email` must be a valid address; `role` is the closed list above. A value that does not validate is a 400. Unknown keys are ignored, not refused and not stored: an older client that still sends `source` or `contestId` gets a 201 and neither is kept.
- **Success:** 201 `{ id }`. Nothing is read back, so there is no GET for the fan.
- **Refusals:** 429 `DEMO_REQUEST.TOO_MANY_TODAY` (above); 500 `{ success: false, message }` for an unexpected failure.
- **Logging:** one line on success, `{ event: "demo_request.created", id, tenant, role, hasMessage }`. A failure logs the error's own message only. No name, email, organization or message text is ever logged, here or in the notification.
- **Notification:** started after the row is saved and never awaited (below).

### The staff's: `GET /admin/demo-requests` and `PATCH /admin/demo-requests/:id`

Contract: `obs-b2b-shared/src/api/admin/demo-requests.ts`. Route: `node-server/src/routes/admin/demo-requests.ts`. Handler: `src/handlers/admin/demo-requests.ts`.

**Auth, both routes:** `requireAdmin` identifies the caller; the handler then refuses everyone but Overboard staff as its first action, before it reads or writes anything (`refuseNonObsStaff`), with a 403 "Only Overboard can do this." A team's admin or member gets the refusal, including for requests sent from their own team's app, and naming a team does not change it. The refusal is the same whether or not the id exists, so the write is not a way to probe ids. The routes are listed apart in `route-auth.test.ts`, as the routes that release a stranger's words.

**The list: `GET /admin/demo-requests`**

- **Query** (`adminDemoRequestsQuerySchema`): the usual paging (`cursor`, `limit`) and optional filters `role`, `organizationId` (the team whose app it was sent from) and `status`: `not_booked` (no demo booked) or `booked`; omitted means both. An unknown filter value is a 400. The status is part of the cursor's filter hash, so a cursor replayed against another status (or other filters) is refused and the console restarts the list.
- **Order:** newest first (by `createdAt`, not by when a demo was marked booked), ties on id, paged like every admin list.
- **Answer:** `{ success: true, demoRequests, page }`. A row (`adminDemoRequestSchema`) is `{ id, createdAt, name, email, organization, role, message | null, demoBookedAt | null, tenant: { id, name, subdomain } | null }`. `demoBookedAt` is an ISO string, or null when no demo is booked. `tenant` is null when the team has since been removed.

**The write: `PATCH /admin/demo-requests/:id`**

- **Body** (`patchAdminDemoRequestRequestSchema`): `{ demoBooked: boolean }`. Anything else is a 400.
- **`demoBooked: true`** sets `demoBookedAt` to now only if it is not already set: a repeat keeps the original time. **`demoBooked: false`** unsets it. Both are idempotent and both answer with the row as it now stands. The write is conditional on the state that was read, so two staff clicking at once cannot overwrite the first booked time.
- **Answer:** `{ success: true, demoRequest }` (`patchAdminDemoRequestResponseSchema`), the same row shape as the list.
- **Not found:** an id that is malformed or names no request is a 404, `{ success: false, message: "We couldn't find that demo request." }`. Nothing is written.
- **Audit:** see "Audit". A change that changes nothing (marking a booked request booked, marking one with no demo booked as not booked) writes none.
- **It is the only write.** There is no reply and no delete.

---

## Audit

Staff writes are audited by convention (the support inbox's resolve and reopen, fan reports' reopen), so marking a demo request as demo booked and as not booked are. Two actions in `ADMIN_AUDIT_ACTIONS`, both of kind `support` in `AUDIT_ACTION_KINDS` (so they appear in Operations' Recent activity, and under Support in its kind filter):

| Action | Written when | Operations wording |
|---|---|---|
| `demo_request_booked` | staff marked a demo as booked for a request (none was) | "marked a demo request as demo booked" |
| `demo_request_unbooked` | staff marked a booked request as not booked | "marked a demo request as not booked" |

- **After the write, never blocking it.** Like reopening a fan report, a change the next click can undo does not hold the request on the audit store; a failed audit write is logged loudly with the ids (`writeAdminAuditOrLog`) and the change stands.
- **Platform-scoped:** no `organizationId`. The lead is Overboard's, not the team's whose app it came from, and a team's own activity feeds must never mention it.
- **`detail` is `{ demoRequestId }` and nothing else.** No name, email, organization or message, in the entry or in any log line (`DR-08`). The actor is the staff user's id and org slug, as for every entry.
- **Only real changes are recorded.** An idempotent repeat writes no entry.
- **Reading the list is still not audited** (see "Not built / open").

---

## The notification email

Overboard is emailed when a request is saved, so a lead does not wait for someone to open the console. The row is the record; the email is a nudge.

- **When:** after the row is saved, started without being awaited. A slow or failing mail provider never delays or fails the fan's 201; a failure is logged (the error's own message) and nothing else.
- **To whom:** the address in **`DEMO_REQUEST_NOTIFY_EMAIL`**. Unset or blank, nothing is sent and the request is still stored. It is set in the API's environment, documented in `node-server/.env.example`. It is **not** set by CDK and is not in any deployed environment yet (see "Not built / open").
- **Needs a working sender too.** It rides the prize email's transport: the same provider (`PRIZE_MAIL_PROVIDER`, Resend by default), the same sender (`PRIZE_FROM_ADDRESS`) and the same key (`RESEND_API_KEY`). When the server has neither a local outbox nor a sending address, the send is skipped quietly.
- **From:** "Overboard Sports" at the prize sender address.
- **Reply-to:** the requester's own email, so replying reaches them.
- **Subject:** `Demo request: {organization} via {team subdomain}`, with line breaks removed so a name cannot add a header.
- **Body:** plain text (also sent as escaped HTML in a preformatted block): who asked and from which team's app; then Name, Email, Organization, Role (the label), Team app (name and subdomain), Request id, and the Message (or "(none)").
- **Tags** on the send: the team's subdomain and `kind: demo_request`.
- **No words in logs.** The email carries the stranger's details to Overboard, as intended. Nothing in it is repeated in a log line, an audit entry or the monitoring tools (`SEC-03`).

---

## The fan app

Routes and screens follow the Help pages ([`fan-support.spec.md`](fan-support.spec.md), "The fan app"): the logo-and-menu top row (`ReportTopRow`), an uppercase heading, rounded cards on the team's colours. The path is `FOR_TEAMS_PATH` (`/for-teams`, `src/pages/help/forTeamsPaths.ts`), signed-in only (inside the app shell with every other protected route).

### The entry points

| Entry point | Where | Wording |
|---|---|---|
| The side menu | A **For teams** group, between **Legal** and the staff group, with one item | Group label "For teams", item "Request a demo" (a megaphone icon) |
| The Report a problem form | A line under the form, hidden once a report is sent | "Work with a team and want this for your fans? **Request a demo**" |
| The direct URL | `/for-teams` typed or followed from outside the app | none |

The menu and the report link carry router state (`{ from }`); nothing lands in the URL. `from` is the page the fan was on, so **Back** returns there. Opened from the page itself, the menu item keeps the page's own `from`. A visit with no state has no Back target. `from` is only used as a return path when it is a plain in-app path. Which entry point was used is not recorded or sent.

The board page's credit is not a link (below): the only paths are the menu item, the report form's link and the URL.

### Request a demo (`/for-teams`)

`src/pages/help/ForTeamsPage.tsx`. Heading "Request a demo"; lead "Want games like this for your own fans? Tell Overboard Sports where you work and we'll get in touch."

The form, in this order:

1. **Your name.** Prefilled from the signed-in profile's full name, editable. Required; up to 100 characters.
2. **Work email.** Prefilled from the profile's primary email, editable. Required; up to 200 characters. A value that does not look like an address shows "Enter an email address like name@team.com." and keeps Send off.
3. **Team or organization.** Required; up to 120 characters.
4. **Organization type.** The six roles as pill radios, in the order above. Required.
5. **Message (optional).** Up to 1,000 characters, with a "0 / 1,000" counter.
6. **Send request** ("Sending…"). Enabled with a name, an email that looks valid, an organization and a type. A name or organization of only spaces does not count. The page checks the same schema the server holds before it sends, so a server-side validation refusal is the rare case.

Under Send: "This goes to Overboard, not to {team}. For help with the game, use **Report a problem**." ({team} is the app's team name, "your team" if it is not known.) The link goes to `/report`, carrying the same `from`.

**Sent.** The form is replaced by "Request sent" and "Overboard Sports will get in touch by email.", with **Back** (to the page the fan came from) or **Back to contests** when there is none. Focus moves to the heading.

**Over the daily limit.** The form is replaced by a card with the refusal's copy and the same back button. Nothing the fan typed is kept; they have already sent three.

**Any other failure** shows its message above Send, in an alert, and keeps what was typed.

### The side menu

`components/layout/SideMenu.tsx`. The **For teams** group renders like the other groups (label, one row with `aria-current="page"` and the raised background when the fan is on it). The footer credit is the shared component below. In the menu's footer, Log out comes first and the credit under it.

### The "Powered by Overboard" credit

`src/components/brand/PoweredByOverboard.tsx`: a small muted "Powered by" and the Overboard wordmark. **Plain text and an image: never a link**, and never louder than the team's own branding. It appears in three places:

| Where | How |
|---|---|
| The side menu's footer | Under Log out (unchanged in look; now the shared component) |
| The board page | Centred after the nine-cell grid, dimmed to 70% opacity so it does not compete with the team's or a sponsor's branding |
| The start screen (signed out) | Under the sign-in buttons, as before; this is its own markup, not yet the shared component |

The credit on the board is not a path to Request a demo.

### In the console's phone preview

`/for-teams` is not offered in the preview ([`fan-preview-mode.spec.md`](../../webapp/fan-preview-mode.spec.md), "Screens not offered"): it is in `ROUTES_NOT_OFFERED` (`src/preview/links.ts`), so the menu's For teams row renders as in the app and tapping it is inert, and the link under Report a problem is inert too. The preview makes no request, so nothing can be sent from it. The credit renders in the preview as it does in the app. No preview screen id is added.

---

## The console

`pages/DemoRequests.tsx`.

- **Route:** `/inbox/demo-requests`, in `App.tsx`: the Support inbox page with its third tab selected.
- **Nav:** no item of its own. It is the third tab of **Support inbox** (From workspaces, From fans, Demo requests), which sits in the staff-only **OBS Internal** section. Owner decision 2026-11-28: a tab on the inbox, not a new nav item. The inbox's badge does not count demo requests.
- **If someone else reaches the URL:** a non-staff user sees the Support inbox's own refusal: its head without tabs and the card "Overboard staff only". No request is made. The server's 403 is the real gate.
- **Head:** the Support inbox's own: eyebrow "OBS INTERNAL", heading "Support inbox", and on this tab the line "People who asked, from a team's fan app, for a demo of Overboard for their own organization.", then the tabs.
- **Filters:** **Organization type** ("Any organization type", then the six labels) and, beside it, **Demo status** (`aria-label`; "Any status" (the default), "No demo booked", "Demo booked"). Changing either restarts the list; both go to the server (`role`, `status`).
- **Columns:**

| Column | Shows |
|---|---|
| When | The date and time, and how long ago |
| Who | The name; the email as a mailto link; when there is a message, a **Read message** button that opens it in place ("Hide message") |
| Organization | What the person typed |
| Type | The role's label |
| From the app of | The team's name ("Team removed" when it is gone) |
| Demo | On a request with no demo booked, the muted text **No demo booked** and a quiet button **Mark demo booked**. On one with a demo booked, a green **Demo booked** chip, small dim text "Marked " and the date and time staff marked it beneath it (when it was marked, not when the demo is), and a quiet button **Mark as not booked**. |

- **States:** loading rows; empty ("No demo requests yet."); empty under a filter ("No demo requests match." with a way to clear); a failed read ("Couldn't load demo requests." with the reason, a retry and the console's report-a-problem action); more rows load as the list is scrolled (cursor paging).
- **Marking a request.** The button calls `PATCH /admin/demo-requests/:id` (`{ demoBooked: true }` or `{ demoBooked: false }`) through the console's ordinary fetch helper. While it saves, its label reads "Saving…" and every row's button is disabled (one change at a time). On success the row updates in place from the server's answer, with no refetch and no change to the list's order or scroll place. If a status filter is on and the row no longer matches (marking it booked under "No demo booked", marking it not booked under "Demo booked"), it leaves the list and the count drops by one. On failure the row is left exactly as it was, the button is enabled again and the error is shown above the list in the console's usual way (`error publish-line`, using the server's message), until the next change.
- **Booked rows are quieter.** Their text is the console's secondary colour instead of its primary one, so a long list reads at a glance as "who still needs a demo"; it stays readable, and the Demo cell keeps full strength.
- **Nothing else writes.** There is no assignee, reply, export or delete.

---

## Access rules

| Who | Does what |
|---|---|
| A signed-in member of a team | Sends a demo request from that team's app; reads nothing back. Cannot see anyone's requests, including their own. |
| A team's console users (`org:admin`, `org:member`) | Cannot read any demo request, including those sent from their own team's app: the server refuses with a 403, and the console shows no tab or data |
| Overboard staff | Read every team's requests, newest first, filtered by type, team and status (the API); the console page offers type and status. Mark a demo as booked or not booked for a request |
| Anyone signed out | Cannot send. No public route. |

Both sides are enforced on the server: `requireMembership` for the send, and `refuseNonObsStaff` as the first action of both staff handlers, the write included. The console's page hides the data from non-staff as a courtesy; it is not the gate.

---

## Privacy

- **What is collected.** A name, an email address and an organization name, an optional free-text message, and the fan's id (`fanId`) and the team that let Overboard rate-limit and place the lead. The email is typed by the person (prefilled from their profile, editable) and is a *work* email by the form's label; nothing stops them typing a personal one.
- **Who can read it.** Overboard staff, in the console and, once configured, in the notification mailbox. Never the team the app belongs to. Never another fan.
- **Never in logs, audit or monitoring.** One log line carries ids and the role only; failures log the error's message only; no audit entry is written for a send or a read, and the entries for a demo marked booked or not booked carry the request's id only; the monitoring tools receive no request body (`SEC-03`).
- **Not part of fan data erasure yet.** A demo request holds a fan's identifiers and a person's contact details but is not deleted with the fan or the team (see "Not built / open").
- **Consent wording.** The page's own lead and the "goes to Overboard, not to {team}" line are the only notice the person gets. No consent checkbox or privacy-policy link is shown. That is an open question, not a decision.

---

## Indexes

Declared in `obs-b2b-shared/src/models/demo-request.ts`:

| Keys | For |
|---|---|
| `{ fanId: 1, createdAt: -1 }` | One fan's recent requests: the daily limit |
| `{ createdAt: -1 }` | Overboard's list, newest first |

The status filter has no index of its own: it filters the same newest-first scan, and the collection is a small list of leads.

Connectors run with `autoIndex: false`, so these are not created at runtime. `scripts/ensure-indexes.mjs` creates every index the registered models declare, so it covers this collection (per its header; not run here). `create-list-indexes.mjs`, which fan-support's indexes name, does not include it. See "Not built / open".

---

## Rules

1. **`DR-01`: A demo request is not a fan report.** It is its own collection and channel and goes to Overboard only. It never appears in a team's console, in Tell Overboard, or in the fan's Your reports.
2. **`DR-02`: The sender is the session's.** Who is sending, and from which team's app, is never read from the body. Only members of the team can send.
3. **`DR-03`: Staff only, enforced on the server.** `GET /admin/demo-requests` and `PATCH /admin/demo-requests/:id` refuse everyone who is not Overboard staff before reading or writing anything. A team never reads a demo request, not even one sent from its own app.
4. **`DR-04`: The only write is the demo-booked flag.** Staff set or clear `demoBookedAt`, idempotently, and each real change is audited with the request's id only. No route replies to, edits or deletes a demo request. (Revised 2026-11-28; it was read-only.)
5. **`DR-05`: The limit is three in any 24 hours per fan,** counted across every team's app, and held in the handler.
6. **`DR-06`: Removed 2026-11-28.** It covered the contest a request could name, which is no longer recorded.
7. **`DR-07`: The notification is best effort.** It is started after the row is saved, never awaited, never fails the request, and is off when `DEMO_REQUEST_NOTIFY_EMAIL` is unset.
8. **`DR-08`: A stranger's words are never logged.** No name, email, organization or message in a log line, an audit entry or a monitoring event.
9. **`DR-09`: The credit is never a link.** "Powered by Overboard" is plain, muted and never louder than the team's own branding.
10. **`DR-10`: The preview offers nothing here.** `/for-teams` is inert in the console's phone preview, and the preview can send nothing.

---

## Not built / open

Known gaps, recorded and not blocking the code:

- **The notify address is not set in any deployed environment and is not in deploy config.** `DEMO_REQUEST_NOTIFY_EMAIL` is documented in `.env.example` only; CDK does not set it. Until it is added to the API task's environment, requests are stored and no email is sent.
- **The indexes are declared on the model but must be created per environment.** Connectors run with `autoIndex` off, so each stack needs its indexes created by the index script before the daily-limit count and the list are fast. Not done in any environment.
- **Demo requests are not included in fan-delete or tenant-delete cascades.** Deleting a fan ([`admin-fans.spec.md`](admin-fans.spec.md), `SEC-07`) and deleting a team ([`admin-tenant-lifecycle.spec.md`](admin-tenant-lifecycle.spec.md)) do not remove or count their demo requests, unlike fan reports. After a team is deleted, its requests still list with "Team removed".
- **No audit entry is written when staff read the list.** The list releases strangers' contact details but, like the cross-team fan inbox, writes nothing. (Marking a demo booked or not booked is audited: see "Audit".)
- **No per-team switch to hide the credit or the menu entry.** Every team's app shows the For teams item and the credit.
- **No reply or delete in the console.** Follow-up happens in email or elsewhere; the console can mark a demo as booked or not booked but cannot answer a lead or remove one. "Demo booked" is a flag with a time: it does not record who marked it (the audit does), the date of the demo, a note, or an outcome.
- **No index on `demoBookedAt`.** The status filter scans the newest-first order. Add one if the list ever grows large enough to notice.
- **No WAF rule specific to the endpoint.** Only the per-fan daily limit and the platform-wide rules apply.
- **No click analytics.** Nothing counts how often the menu item, the report link or the page is opened; only requests that were sent are recorded.

### Open questions

- **A consent or privacy line** on the form for the contact details collected.
- **The start screen's credit** is its own markup and could use the shared component.
- **Named code, differing words.** The field is `role` in the code and on the wire; the fan and the console say "Organization type".

---

## Function audit

There was no mock for this feature. The fan page follows the Help pages (Report a problem), and the console page follows the existing list pages.

| Screen | Reads | Writes | States |
|---|---|---|---|
| **Fan: side menu, For teams** | the current route, for the link's state | none | Row, current page |
| **Fan: Request a demo** (`/for-teams`) | the signed-in profile (name, email); the team's name; router state (from) | `POST /b2b/demo-requests` | Form; invalid email; sending; sent; over the daily limit; other failure |
| **Fan: Report a problem**, cross-link | nothing new | none | Shown until a report is sent |
| **Fan: board page**, credit | none | none | Always |
| **Console: Support inbox, Demo requests tab** (`/inbox/demo-requests`) | `GET /admin/demo-requests` (paged, filtered by type and status) | `PATCH /admin/demo-requests/:id` (demo booked or not) | List; empty; no matches; error with retry; staff-only card; a change saving; a change failing |

## References

- PRD: none yet; `SEC-03`, `SEC-07`, `SEC-09`, `ADM-01` in [`OBS_B2B_Platform_PRD.md`](../../../documents/PRD/OBS_B2B_Platform_PRD.md).
- Shared: `src/interfaces/b2b/B2BDemoRequest.ts`, `src/models/demo-request.ts`, `src/api/b2b/demo-request.ts`, `src/api/admin/demo-requests.ts`, `src/errors/copy.ts` (`DEMO_REQUEST.*`).
- Backend (`node-server`): `src/handlers/demo-requests/fan.ts`, `src/handlers/admin/demo-requests.ts`, `src/routes/demo-requests/index.ts`, `src/routes/admin/demo-requests.ts`, `src/util/demo-request-notify.ts`, `src/util/messages.ts` (`DEMO_REQUEST`), `.env.example` (`DEMO_REQUEST_NOTIFY_EMAIL`); audit actions in shared `src/interfaces/b2b/B2BAdminAudit.ts` and `src/api/admin/audit.ts`; tests `src/__tests__/{demo-requests,admin-demo-requests}.test.ts`, `src/routes/__tests__/route-auth.test.ts`.
- Console: `src/pages/DemoRequests.tsx`, `src/pages/demoRequests.css`, `src/pages/SupportInbox.tsx`, `src/App.tsx`, `src/pages/Operations.tsx` (the audit wording); test `src/pages/__tests__/DemoRequests.test.tsx`.
- Fan app: `src/pages/help/{ForTeamsPage,ReportProblemPage}.tsx`, `src/pages/help/forTeamsPaths.ts`, `src/lib/forTeams.ts`, `src/store/api/demoRequestApi.ts`, `src/components/brand/PoweredByOverboard.tsx`, `src/components/layout/SideMenu.tsx`, `src/pages/board/BoardPage.tsx`, `src/preview/links.ts`, `src/AppRoutes.tsx`.
