---
title: Email Go Away
description: Read your inbox and make bulk senders GO AWAY -- a triage view that groups high-volume senders so you can unsubscribe, mute, or archive them in one pass.
thumbnail: inspiration-email-go-away.svg
format: v1
---

# Email Go Away

This file is the manifest for the **Email Go Away** inspiration (slug:
`email-go-away`). It is the one document a future agent reads to understand,
present, and adapt this inspiration. If you are an agent in a mind that was
created from this inspiration, this file is your script: read all of it, then
follow "How to adapt it" below.

## What it is

Email Go Away is an inbox-triage web view. It solves the "my inbox is full of
noise" problem by turning a cluttered mailbox into a single one-screen
decision. Instead of a flat list of messages, it groups your mail by sender
into two columns: a **GO AWAY** column for the bulk / newsletter / promotional
senders that dominate the inbox, and a **keep** column for the people and
accounts you actually care about. Each sender shows how many messages it has
sent and the exact action GO AWAY will take for it -- one-click unsubscribe,
plain unsubscribe, or mute + clear existing -- so you can clear out a
high-volume sender in one pass rather than deleting messages one at a time.
Every individual message keeps a "view raw / open in Gmail" affordance so you
can inspect the original email in its native rendered form before acting. When
it is running, the user opens a single page that lays out all their bulk
senders on the left, each with one GO AWAY control, and the senders worth
keeping cleanly separated on the right.

## How it works

The snapshot includes these paths (each is a repo-root-relative path copied
from the original mind onto a clean default-workspace-template base):

- `libs/email_go_away`

`libs/email_go_away` is the whole app -- a small, synchronous Flask service.
Its pieces:

- `runner.py` is the Flask app and entry point (`uv run email-go-away`). It
  binds `127.0.0.1:8082` on the threaded Werkzeug server and serves the
  single-page UI at `/`, plus `/api/raw/<msg_id>` (renders one email's original
  body for the sandboxed "view raw" iframe) and `/health`. It is designed to
  sit behind the `system_interface` proxy at `/service/email-go-away/`, which
  handles path prefixing so the app itself serves at `/`.
- `viewmodel.py` holds `build_view_model`, which groups raw email records by
  sender address into `go_away` / `keep` buckets, tallies per-sender counts,
  and decides the GO AWAY method for each sender (one-click unsubscribe, plain
  unsubscribe, or mute + clear). This grouped shape is deliberately shared:
  the current mock and the future live Gmail backend both feed the same
  function so the UI never diverges between them.
- `assets/page.html` is the single-page UI; `runner.py` injects the view model
  into it as `window.__DATA__` at request time.

At runtime it currently reads a confirmed sample at
`runtime/fetch-process-show/email-go-away/sample.json` (shape:
`{"records": [...]}`) rather than a live mailbox.

The clean snapshot ships only the library. To run it, an adopter must add the
wiring that the base does NOT include:

- A `[program:email-go-away]` block in `supervisord.conf` that first runs
  `scripts/forward_port.py --name email-go-away` (to register the port with
  the `system_interface` proxy) and then `uv run email-go-away` (which binds
  `127.0.0.1:8082`).
- `libs/email_go_away` registered as a `[tool.uv.workspace]` member and a
  matching `[tool.uv.sources]` entry in the root `pyproject.toml`, so
  `uv run email-go-away` resolves.

## Prerequisites

Activation requirements: what the adopting agent must SET UP -- and must
INITIATE ITSELF during setup, before asking how to adapt -- for this
inspiration to run against the new user's own accounts/data. One line per
requirement, in this machine-readable form (greppable by `requires_`):

This is currently a FRONT-END MOCK -- it has no live backend, so out of the box
it needs no permissions or secrets to render the sample. When the live Gmail
backend is wired, it will need Gmail access via latchkey:

- requires_permission: google-api / gmail-read (user-approved; needed only once the live Gmail backend is wired -- the current mock reads a local sample)

## How to adapt it

Instructions for the NEXT agent -- the one adapting this inspiration into a
new mind. This is the `use-inspiration` skill's template path; in short:

1. Read this entire file first, especially "Prerequisites" and "Holes"
   below -- Prerequisites are your SETUP agenda, Holes are your ADAPTATION
   agenda.
2. Present the inspiration to the user in plain, non-technical language: what
   it is, what it does, and what it needs from them (name the Prerequisites).
3. Ask whether they want to use the same connectors (e.g. their own Slack).
   If YES: ACTIVATE FIRST -- initiate every `requires_permission` line NOW
   via a latchkey permission request (see the `latchkey` skill; the request
   opens the approval/login flow in the minds app), wire up any
   `requires_secret` values, start the services, and get the app showing
   THE USER'S OWN DATA. Done for a data-backed app means the user can open it
   and see their own data -- NOT that a service starts or an endpoint returns
   200. Then tell them it is live and to take a look.
4. Only AFTER that (or immediately, if they chose different connectors -- the
   swap is then the first adaptation) ask: "How do you want to adapt it?"
5. Work through each hole interactively, one at a time. Translate each into
   plain language, ask for a decision only when you genuinely need one, and
   resolve the obvious ones yourself.
6. When done, append a dated entry to "Adaptation history" below (never
   rewrite earlier entries) and commit.

## Holes

- **Mock phase -- no live backend.** The live Gmail fetch + classify backend is
  not wired. The app reads a static local sample and renders it; the GO AWAY
  and thumbs-up/down actions are front-end only and do not yet call Gmail. A
  working replacement fetches the user's messages via the Gmail API (through
  latchkey), classifies each sender into `go_away` / `keep` (and determines
  `list_unsubscribe` / `one_click`), feeds those records through
  `build_view_model`, and makes GO AWAY actually perform the unsubscribe / mute
  it advertises.
- **Sample data is not shipped.** The confirmed sample is personal and was
  deliberately excluded, so a fresh boot shows no data. The adopter must either
  supply a `runtime/fetch-process-show/email-go-away/sample.json` of the form
  `{"records": [...]}` (see `viewmodel.py` for the per-record fields it reads --
  `sender_address`, `from`, `subject`, `date`, `snippet`, `gmail_url`,
  `list_unsubscribe`, `one_click`, `ai_bucket`, `ai_reason`, `ai_confidence`,
  and optionally `body_html` / `body_plain` for the raw view) or wire the live
  backend so records come from Gmail.
- **Service wiring is not included.** The clean base ships only the library, so
  the app will not start until the adopter adds the `[program:email-go-away]`
  supervisord block and the `pyproject.toml` workspace member + source entry
  described in "How it works".

## Adaptation history

Each mind that adapts this inspiration appends one dated entry below. Earlier
entries are never rewritten.
