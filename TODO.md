# TODO — Nest Protect v1

Handoff document: what is done, what was decided, what comes next. Keep it
up to date at the end of every milestone.

## Working method

- One milestone at a time, one commit per milestone, tests green before moving on.
- After each milestone: `npm run format:check`, `npm run lint`, `npm test`
  (Node 22 and 24), `npm run audit`, `npx github:GladysAssistant/integration-store .`,
  then update README, `docs/en.md`, `docs/fr.md`, `CHANGELOG.md` and this file.
- No forum topic of its own, no forum post from a module session: the batch
  reserved in /t/10385 (post #262, lot 7) gets one recap message there.
- The `gladys-assistant-integration` topic is added at the first real release only.

## Status

- [x] **Milestone 1 — core** (2026-10-18): cookie sign-in ported from
      ha-nest-protect (issue_token + cookies → Google token → Nest JWT →
      Nest session), session kept in `/data`, app_launch at start / after a
      failure / hourly, long poll in between, read-only detectors (smoke,
      CO, hush, battery, battery to replace, online, self-test, days since
      the last manual test, night light), scene triggers "smoke detected"
      and "CO detected", persisted stops and pauses, badges, test button,
      docs en/fr, cover. Tested against made-up answers only (Node 22 and
      24). No Docker on this PC: the image was not built here (the CI
      builds it).
- [x] **Milestone 1 fixes — review** (2026-10-18): 7 important and 10 minor
      points of the review (see "Decisions": cookie writes, long poll
      floor, 502/504 in a row, pending scene events, level triggers,
      binary types, stricter checks, persisted pause).
- [ ] **Milestone 2 — real account**: run against a real account (see "To
      check on a real account"), turn the answers (anonymized) into
      fixtures, fix what differs.
- [ ] **Later (needs a decision)**: heat (`heat_status`, no core category),
      replacement date (`replace_by_date_utc_secs`), wired Protect
      occupancy and line power, night light brightness, Nest temperature
      sensors (`kryptonite`), the Chrome extension code of ha-nest-protect
      (one field instead of two). Commands (hush, test) only behind an
      option off by default, as `button/push`, if ever.

## To check on a real account

- The issueToken answer: `access_token`, the `Set-Cookie` headers (which
  cookies rotate, how often), and what an expired or signed-out session
  answers (`USER_LOGGED_OUT` at 200, or a 4xx?).
- The Nest session: the `expires_in` format (`Sun, 17-Nov-2026 10:00:00 GMT`
  parsed; one hour assumed otherwise) and its real lifetime.
- `app_launch` with `widget_track`: is the online flag there
  (`widget_track.<topaz id>.value.online`)? pynest's NEST_REQUEST does not
  ask it, its FULL_NEST_REQUEST does; `is_online` in the topaz bucket is the
  fallback ha-nest-protect reads. Without either, no "online" feature.
- The topaz ids: the key suffix of `topaz.<id>` (used for the external id);
  check it is stable and matches `[A-Za-z0-9_-]{1,64}`.
- The long poll: how long Nest holds it, what an empty answer looks like
  (`text/plain` at 200 handled), how often 502/504 come.
- The smoke / CO status codes: 1 is "testing" for ha-nest-protect's enum
  sensor but "on" for its binary sensor (kept: any non-zero is 1).
- The battery curve on a wired Protect (backup battery).
- Whether `setConfig` of a `secret` field is accepted by the core and does
  not echo a restart (handled: the same cookies do not restart).

## Decisions

- Logo/trademark (2026-12-08): no logo: Google's brand terms (https://about.google/brand-resource-center/brand-terms/) require an approved permission request for any Google Brand Feature; owner Google LLC read there and on https://store.google.com/.
- **Version 0.1.0 set by hand** in `package.json`, `package-lock.json`, the
  manifest and the `docker_image` tag (`ghcr.io/lm1lc3n7/gladys-nest-protect:0.1.0`);
  the first patch release gives 0.1.1. `test/manifest.test.js` checks the
  four agree.
- **License**: ha-nest-protect is MIT (Mick Vleeshouwer, 2022), checked
  before use; its logic is ported (full notice in `THIRD_PARTY_NOTICES.md`,
  shipped in the image). `LICENSE`: the standard Apache-2.0 text, no name.
- **No duplicate**: gladys-google-nest (SDM API) does not cover the Protect
  (Google's SDM has no smoke alarm trait); checked by the brief.
- **Read only**: no write call exists in the client; `onSetValue` refuses;
  every feature `read_only`, none a `switch` (an "everything off" of a voice
  assistant or a scene can reach nothing). ha-nest-protect's night light
  switch and brightness select are not ported.
- **Categories** (core `server/utils/constants.js`): smoke
  `smoke-sensor/binary`, CO `co-sensor/binary` (no unit: `ppm` is for a
  level), hush `smoke-sensor/muted` (the core's own type for a detector
  silencing itself), battery `battery/integer` %, battery to replace
  `battery-low/binary`, days since the last manual test
  `duration/integer` days, online / self-test / night light `unknown/binary`
  0/1 (no core category fits; never `switch`).
- **Smoke / CO = 1 for any status but 0** (ha-nest-protect's binary
  sensors), "testing" included: a test shows and fires the scene trigger, as
  documented. An unknown or missing status publishes nothing (never 0).
- **Scene triggers**: `smoke_detected`, `co_detected`, one event at every
  rise of the level (review 6 below; the first read after a start that finds
  an alarm fires once, a missed alarm being worse than a repeated one),
  never on the way down; `device` and `level` filters, `level`, `room` and
  `delayed` variables; at most 60 events a minute, replays included
  (review 5).
- **Credentials**: two `secret` fields (`issue_token`, `cookies`), as
  ha-nest-protect's manual method; the extension's combined code is not
  accepted (later). The issue_token must be an `https://accounts.google.com/o/oauth2/iframerpc`
  URL with `action=issueToken` and the cookies must hold a Google sign-in
  cookie, checked before any request: the cookies never go anywhere else.
  A leading `cookie:` copied from the browser is dropped. The refresh-token
  method of ha-nest-protect (dead since Google removed it) is not ported.
- **Rotated cookies**: merged in memory (pynest `merge_cookies`) and written
  back to the `cookies` field with `gladys.setConfig` (ha-nest-protect
  updates its config entry the same way), never to `/data`; tied to the
  request that got them, saved one at a time, a failed save tried again
  (review 1, 2 below). Accepted limit: a `setConfig` already sent when the
  user saves new cookies (a window of a few milliseconds) can still land
  after them in Gladys; the integration keeps using the user's cookies, and
  the next configuration it receives settles it.
- **/data** (the brief: "only the token strictly needed"): the Nest session
  (access token, user id, end, transport URL) so a restart does not ask
  Google again (ha-nest-protect's `NestSessionManager` keeps it too), tied
  to a salted fingerprint of the issue_token; the stop tied to a salted
  fingerprint of the issue_token and the cookies; the end of a 429 pause and of an error pause (review 14). Never the
  cookies, the issue_token, the Google token, the JWT, nor the e-mail
  (`/session` returns it: dropped).
- **Refusals** (lesson: never a loop): Google refusing the cookies
  (`USER_LOGGED_OUT`, any other error, any non-transient 4xx) → the
  `refused` stop, persisted, until new credentials or the button. Nest
  refusing the session (401/403 on app_launch or the long poll) → the
  session is made again once (Google, JWT, session) and the read retried;
  refused within 2 minutes of being made (or the JWT / session step itself
  refused) → `session_refused`: one new try after 1 h, 6 h, then every 24 h,
  persisted; the retry count is reset only by a working long poll.
  ha-nest-protect retries three times with 30–120 s backoff then asks for a
  re-auth; here no re-auth flow exists, so the spaced retries replace it.
- **Long poll** (pynest `subscribe_for_data`): the known revisions of every
  bucket, 10 min 30 s client timeout (pynest: 600 s); a timeout or an empty
  `text/plain` answer → poll again; at least 2 s between two polls, one
  minute after three quick (< 10 s) empty answers in a row (pynest has no
  floor). 502/504 → 2 minutes (pynest). Network, 5xx, unexpected answers →
  15 s, 1, 2, 5, 10, 15 min (pynest retries at once on disconnects: a floor
  added); the next try starts with a full read; status and badges
  "unreachable" from the second failure in a row (a long poll cut after
  minutes open is common). 429 → `Retry-After` bounded to 1 min – 6 h,
  10 min without it, persisted. A long poll in progress is cut (AbortSignal)
  by a stop and by the button.
- **Full read** (`app_launch`, buckets `topaz`, `where`, `widget_track`): at
  start, after any failure, every hour, and on the button; pynest also asks
  `kryptonite`, `structure`, `user` (not used). An account without a Protect
  gets no long poll, only the hourly read.
- **Transport URL**: accepted only over HTTPS on `*.nest.com` (from the
  session or app_launch), so the session token never goes elsewhere.
- **Session renewal**: 15 minutes before its end (the long poll lasts up to
  10 min); ha-nest-protect renews 5 minutes before.
- **Device ids**: `protect:<topaz id>` (the `topaz.<id>` key ha-nest-protect
  keys its entities on), not the serial number (not always present).
  Name "Nest Protect (<description or room>)". Params: model, software
  version, power (wired / battery).
- **Battery**: ha-nest-protect's L91 voltage curve (mV → %), unknown outside
  3000–6000 mV (nothing published).
- **Self-test**: 1 when every component test ha-nest-protect shows passed
  (smoke, CO, Wi-Fi, LED, PIR, buzzer, speaker, humidity; heat left out as
  there), 0 when one failed.
- **Publication never shrinks** (lot 6 lesson): a created device keeps its
  features as Gladys has them; a feature appears once its source field is
  seen (smoke and CO always).
- **Category `security`** in the store.

### Decisions of the review fixes (2026-10-18)

- **Cookie writes** (review 1, 2): the client gives back, with the rotated
  cookies, the cookies the Google request was sent with and the start it
  belongs to (`tag` = the app generation); `saveCookies` ignores a rotation
  of another start or of cookies no longer configured. The `setConfig`
  calls are chained (one at a time). `pendingCookies` (not saved yet) is
  tried again at the start of every run and at every `connected`;
  `storedCookies` is what Gladys really holds: in `configUpdated`, a value
  equal to it (Gladys still holding the old cookies) is not new
  credentials, a value equal to the cookies in use is an echo (clears the
  pending save), anything else restarts.
- **Long poll floor** (review 3): "quick" = back in < 10 s without moving
  any revision (`subscription()` compared before and after the merge), not
  only empty answers; three in a row → one minute.
- **502/504 in a row** (review 4): counted; from the second, "Nest
  unreachable … states may be old", offline, grey badges; reset by the
  first working long poll.
- **Pending scene events** (review 5): an event Gladys refused is kept and
  sent again (with `delayed: true`; first sends carry `delayed: false`) at
  the start of every run and at every `connected`, while the reading is
  still 1, 15 minutes at most; dropped otherwise. Not kept in `/data` (a
  restart re-reads, and an alarm still on fires again anyway).
- **Triggers by level** (review 6): a `level` select filter (testing,
  warning, emergency) added next to `device` (keys unchanged); one event at
  every rise of the severity rank (testing 1 < warning 2 < emergency 3; an
  unknown non-zero code ranks 1), never on the way down (3 → 2 → 3 fires
  again: it rises).
- **Types** (review 7): online, self-test, night light `unknown/binary`
  (0.1.0 not released: no created device to keep).
- **Checks** (review 8, 9, 10): the issue_token path must be
  `/o/oauth2/iframerpc` and `action` exactly `issueToken`; cookies in
  visible ASCII (`/^[\x20-\x7e]+$/`); a Set-Cookie with `Max-Age <= 0` or an
  `Expires` already past is not taken.
- **Sign-in anomalies** (review 11): an unexpected answer of a sign-in step
  (`bad_response`, odd 4xx `http`) twice in a row → `nest_refused` (1 h,
  6 h, 24 h); reset by a sign-in that works or by a real refusal.
- **Session end** (review 12): an end less than 30 minutes away (or
  unreadable) → one hour; no new sign-in sooner than 10 minutes after the
  previous one, except after a refusal (made in `authorized`).
- **Button** (review 13): a failure of the button's read always sets the
  status (even the first network error or a 502/504), so the button shows
  it.
- **Persisted pause** (review 14): the end of any error pause (`pausedUntil`)
  is kept in `/data` (capped at 6 h when read back), cleared by a success
  and by the button. New credentials saved by the user ignore it (only a
  429 pause holds for them): they are tried at once.
- **Replays in the window** (approval): sent-again scene events count in
  the 60-events-a-minute window; one over it stays pending for later.
- **Another account** (review 15): a new issue_token empties the published
  devices list (`known`).
- **Not checked here (PIPELINE step 1, main session)**: duplicates in the
  store, the core and the forum were checked when the batch was reserved
  (post #262).
