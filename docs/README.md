# Pulse on the Frappe stack

Pulse is the product-analytics service. Apps send it **events**; Pulse stores them;
funnels, activation, and retention are computed from them later in Insights.

This document follows one account through its whole lifecycle on the Frappe stack —
anonymous visitor → signup → provisioned site → engaged user → activated → retained —
and shows, at each step, what is sent and how it is wired up. It is an example, not a
spec: event names and milestones are illustrative.

**Contents**

- [Model](#model)
- [The flow](#the-flow)
    - [1. Product website](#1-product-website)
    - [2. Signup](#2-signup)
    - [3. The site](#3-the-site)
    - [4. Activation and retention](#4-activation-and-retention)
- [Configuration](#configuration)
- [APIs](#apis)
- [Internals](#internals)

## Model

A Frappe site is **anonymous**: no event from it says which site, person or account it
came from. Every event carries:

- **`site`** — `site_…`, a random ID only the site can make. A public website opts out
  with the key `pulse_website_analytics` in its own `site_config.json` (a value in
  `common_site_config.json` does not count) and sends its real name (stage 1): its guests can
  read the site's name anyway. Any other site gives a guest no config at all, or anyone who
  knows its address could ask for its ID. A signed-in Website User, such as a portal customer
  or a student, does get the config and the site's `site_…` ID: a site that lets anyone
  sign up cannot keep that ID from them.
- **names** — a doctype, report, page, workspace, dashboard, app, onboarding or setup step
  goes out only if a public app ships it, and as `custom` otherwise: a doctype named after a
  company says whose site it is. An app's version goes with its name. The apps Frappe maintains
  are public, by name: a fork or a private app that takes one of their names counts as public. A
  third-party public app opts in with `pulse_public_app = 1` in its hooks. A record ships if it has
  a folder in a public app; an event of an app that is not public is not sent, except the
  framework's own (`pageview`, `app_heartbeat`, `document_created`, `document_modified`), which
  goes with the app as `custom`.
- **`user`** — `user_…`, a hash of the user keyed with the site's secret, or a client
  `anon_…` for a guest. Treat it as valid only within one `site`.

So you can count and build funnels per site and per user, and cannot tell who either is.

The **team** (a Frappe Cloud account) is known only to Frappe Cloud's own services, which
send their events, `identify` and `alias` with it. A site sends none of the three.

One distinction is worth stating up front: you **send events**, and you **derive**
funnels, activation, and retention. The latter are not events; they are questions
asked of the event history.

## The flow

### 1. Product website

`frappe.io`, `erpnext.com`, and the like. Visitors are anonymous. A Frappe site that
serves such a website sets `pulse_website_analytics` in its `site_config.json`: it then sends its
real name as `site`, for guests and signed-in users alike, and its guests get the browser
config. Set it only on a public website; without it, a site's guests get no config. Every event of
such a site carries the name: the browser's, the server's and the app heartbeats.

The browser client is loaded once and given a public, write-only key. By default it
runs **cookieless** (the Plausible model): it writes **nothing** to the browser and
mints no id. With no user in its config it sends events with no `user`, and the host
derives one at ingest as `sha256(daily_salt + site + ip + user_agent)`, where
`daily_salt` is a server-side secret that rotates every UTC day and the previous day's
salt is discarded:

```js
import { PulseClient } from "https://pulse.m.frappe.cloud/assets/pulse/js/pulse_client.js";

const pulse = new PulseClient({
  host: "https://pulse.m.frappe.cloud",
  apiKey: PULSE_PUBLIC_KEY, // public, write-only — safe in the browser
  site: "frappe.io",
  enabled: true,
});
pulse.init();

pulse.capture("pricing_viewed", "website", { plan: "erpnext" });
```

```
pageview        user=anon_3f1b…   team=—
pricing_viewed  user=anon_3f1b…   team=—
```

So a visitor is one stable id *within* a UTC day and a different id the next —
cross-day anonymous attribution is intentionally dropped. Same-session signup still
stitches: `getDistinctId()` returns the current day's derived id, so the click-time
`aid` forward (below) carries it into `alias()` unchanged.

**Stored-id mode (opt-out: `anonymous_mode: "client"`).** A site that needs a browser
to stay one identity *across* days can instead mint a persistent `anon_…` id in
localStorage — at the cost of the storage consent it needs in most jurisdictions,
which is why cookieless is the default. Stages 2–4 are identical in both modes.

### 2. Signup

`cloud.frappe.io/signup/erpnext`. localStorage does not cross domains, so the product
site forwards the anonymous id on the outbound link:

```js
const signup = `https://cloud.frappe.io/signup/erpnext?aid=${pulse.getDistinctId()}`;
```

On submit, Frappe Cloud creates a user and a team, then stitches and labels the new
identity from the server:

```python
from press.utils.telemetry import pulse_alias, pulse_identify

pulse_alias(previous_id=anon_id, team=team_id)                    # same account
pulse_identify(team_id, {"plan": "trial", "product": "erpnext"})  # facts about it
```

- **`alias`** links the anonymous browsing above to the new account's `team`.
- **`identify`** attaches attributes to the team; it does not link ids.

Both run server-side only: they change identity state, so they are never reachable
from a browser. From here the team exists and rides on every later event.

### 3. The site

`myerpnext.frappe.cloud`. Two clients send events: same shape, different vantage points.

- The **browser client** captures in-page actions. On desk and SPAs it reads its
  config from `boot.telemetry` rather than being constructed by hand.
- The **server client** captures what the backend is authoritative about.

```python
import frappe

# site and user IDs are filled in for you
frappe.utils.telemetry.capture(
    "document_created", "erpnext", properties={"doctype": "Sales Order"}
)
```

```
site_created      site=site_91af…  user=user_7c1d…  (server)
document_created  site=site_91af…  user=user_7c1d…  (server/browser)
report_viewed     site=site_91af…  user=user_9a30…
```

Nothing joins these to the team of stage 2, so what a site does after signup is counted
per site.

### 4. Activation and retention

Neither is sent — both are computed from the events above.

- **Activation** is a milestone defined over events, e.g. "10+ documents across 3+
  doctypes in the first week." Instrumentation only emits the underlying events with
  enough properties; the definition lives in Insights and can change without code.
- **Retention** groups sites by the week of their first event and checks for qualifying
  activity in later periods.

## Configuration

| Where         | Setting          | Purpose                                                         |
| ------------- | ---------------- | --------------------------------------------------------------- |
| site config   | `pulse_api_key`  | public, write-only ingest key                                   |
| site config   | `pulse_host`     | ingest host (default `https://pulse.m.frappe.cloud`)            |
| site config   | `anonymous_mode` | `cookieless` (default) or `client` — anonymous id strategy (§1) |
| browser / SPA | `boot_config()`  | serves the client its host, key, site and user IDs              |

Telemetry stays off unless a key is set and telemetry is enabled; a disabled site
hands the browser nothing.

## APIs

| Call                                 | From                   | Does                                          |
| ------------------------------------ | ---------------------- | --------------------------------------------- |
| `capture(event, app, properties, …)` | a site, browser/server | record an event                               |
| `boot_config()`                      | a site's browser       | hand the browser its client config            |
| `pulse.api.identify`                 | Frappe Cloud only      | set/merge attributes on a team (the account)  |
| `pulse.api.alias`                    | Frappe Cloud only      | record that an anonymous id belongs to a team |

`alias` only ever merges an **anonymous** id into a known one; it refuses to collapse
two already-known identities.

## Internals

Brief notes — the code docstrings carry the detail.

- **Direct-to-host ingest.** Browsers post events straight to the Pulse host
  (form-encoded, key in the body — a preflight-free request). There is no relay
  through the app server.
- **One shared client.** `pulse_client.js` is served by Pulse and loaded at runtime by
  desk, SPAs, and web pages; nothing vendors a copy.
- **Queue and retry.** Server events buffer in Redis and drain in batches with
  retry/backoff; the browser client batches and flushes on an interval and on page
  hide.
- **Anonymization.** A site's `site_…` and `user_…` are HMAC-SHA-256 of a random secret
  kept encrypted in its database. Standard users (Guest, Administrator) are never sent.
  By default (`anonymous_mode: "cookieless"`) the anonymous `user` is derived at ingest
  from `daily_salt + site + ip + user_agent` — no client id, no storage, and the IP is
  never stored or logged by Pulse. The salt is global to the Pulse server and rotates
  daily (`pulse/anon.py`). Under the opt-out `client` mode a guest instead falls back to
  a browser-minted `anon_…` id.
- **Id namespaces.** `site_…` and `user_…` (made by a site) · `anon_…` (a guest) · the
  team id (Frappe Cloud).
