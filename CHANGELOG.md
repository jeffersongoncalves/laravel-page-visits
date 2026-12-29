# Changelog

All notable changes to this project will be documented in this file.

## 1.9.2 - 2026-12-29

### What's Changed

- perf: the daily `page-visits:aggregate-and-prune` schedule is now registered only when the scheduler is used, so web requests no longer build it on boot. No upgrade steps.

**Full Changelog**: https://github.com/jeffersongoncalves/laravel-page-visits/compare/1.9.1...1.9.2

## 1.8.0 - 2026-11-04

### What's new

- `PageVisit::farmUserAgentHashes($from, $to, ?$connection = null)`: user_agent_hash values seen from more than `farm_ua_ip_threshold` distinct IPs in \[$from, $to). Empty when the threshold is off. Fractional bounds are rounded up to whole seconds.
- `PageVisit::query()->excludingFarms($from, $to)` scope: drops farm user agents, keeps rows with a null hash, and runs the lookup on the builder's connection.
- `page-visits:aggregate-and-prune` uses the shared lookup and aggregates over a half-open \[day start, next day start) range.

Consumers (dashboards, trending lists) can now use these instead of copying the crawler-farm query. Closes #25 (#26).

## 1.7.0 - 2026-11-02

### What's new

Flags crawler farms behind rotating residential proxies, which pass both bot detection and `datacenter_asns` (#23, #24).

- **`require_accept_language`** (default `true`, `PAGE_VISITS_REQUIRE_ACCEPT_LANGUAGE`): a request with no or empty `Accept-Language` header is flagged `is_bot`, and skipped entirely when `store_bots` is `false`.
- **`farm_ua_ip_threshold`** (default `null`, off, `PAGE_VISITS_FARM_UA_IP_THRESHOLD`): `page-visits:aggregate-and-prune` counts a day's rows whose exact user agent came from more than N distinct IPs as bots, moving them from `visits_count` / `unique_visits_count` to `bot_visits_count`. Raw `is_bot` is not rewritten, so re-running with `--date` recomputes the day. Scale it with traffic.

### Behavior change

`require_accept_language` is on by default: visits without `Accept-Language` now count as bots. Some privacy proxies strip the header. Set `PAGE_VISITS_REQUIRE_ACCEPT_LANGUAGE=false` to keep the old behavior.

No new migrations. Republish the config to get the new keys (optional, defaults apply).

## 1.6.0 - 2026-10-28

### What's new

- **`skip_status_codes`** (#20, closes #19): response statuses `TrackPageVisit` doesn't store — exact codes (`404`) or `x` wildcard ranges (`'4xx'`, `'50x'`). E.g. `[404]` keeps scanner probes with browser-like UAs from residential ASNs out of `page_visits` and `visits_count`. No `TrackPageVisitJob` is dispatched for a skipped status.

### Upgrade

No migration needed. Default is `[]`, so behaviour is unchanged. To opt in, add `'skip_status_codes' => [404]` to a published config.

**Full Changelog**: https://github.com/jeffersongoncalves/laravel-page-visits/compare/1.5.1...1.6.0

## 1.5.1 - 2026-10-28

### Fixed

- Stored strings are now clamped to their column size, so an oversized `path`, `Referer` or `utm_*` value no longer aborts the insert on PostgreSQL / strict MySQL. Array query values (`?utm_source[]=x`) are stored as `null`. (#17, #18)

## 1.5.0 - 2026-10-25

### What's new

- **Datacenter traffic detection by ASN** (#15): `TrackPageVisitJob` now flags `is_datacenter` when the GeoIP ASN matches `page-visits.datacenter_asns` (AWS, Google Cloud, Azure, Tencent, Huawei, DigitalOcean, OVH, Hetzner by default; `AS` prefix optional). Requires a GeoIP driver that resolves the ASN (e.g. `ip_api`).
- **`store_datacenter`** (default `true`, `PAGE_VISITS_STORE_DATACENTER`): set to `false` to drop datacenter visits entirely.
- **`page-visits:aggregate-and-prune`**: `visits_count` / `unique_visits_count` exclude datacenter visits; matching non-bot visits are counted in the new `datacenter_visits_count` column.

### Upgrade

New migration — republish and migrate:

```bash
php artisan vendor:publish --tag="page-visits-migrations"
php artisan migrate





```
**Full Changelog**: https://github.com/jeffersongoncalves/laravel-page-visits/compare/1.4.0...1.5.0

## 1.4.0 - 2026-10-24

### What's new

- New `store_bots` config (`PAGE_VISITS_STORE_BOTS`, default `true`). Set it to `false` to skip crawler requests entirely: no raw `page_visits` row is written for visits `BotDetector` flags as bots, which keeps the table small without shortening `retention_days` for human visits (#14, closes #13).

With the flag off, `bot_visits_count` stays `0` and `response_time_stats` covers human visits only. It applies to new visits only: bot rows stored before the switch are still aggregated until `retention_days` prunes them.

### Upgrading from 1.3.x

No migration needed. Default behaviour is unchanged. To opt in, set `PAGE_VISITS_STORE_BOTS=false` (or add `'store_bots' => false` to a published config).

## 1.3.0 - 2026-10-10

### What's new

- Daily response time metrics: `page-visits:aggregate-and-prune` now stores `response_time_stats` on `page_visit_daily_stats` with `count`, `avg`, `min`, `max`, `p50`, `p95`, `p99` (ms), or `null` when no visit was timed. Computed with SQL aggregates, so memory stays flat on busy days (#11).

### Upgrading from 1.2.x

A new migration adds the column:

```bash
php artisan vendor:publish --tag="page-visits-migrations"
php artisan migrate







```
## 1.2.0 - 2026-09-13

Self-schedule page-visits:aggregate-and-prune by default (dailyAt 02:30), with an opt-out toggle via page-visits.scheduling.aggregate_and_prune.enabled. Closes #5.

## 1.1.0 - 2026-09-12

Add page-visits:aggregate-and-prune command with page_visit_daily_stats table for daily aggregation and retention pruning. Closes #3.

## 1.0.3 - 2026-09-11

Fixed

- Excluded paths now cover the bare root of a prefix, not just its
  sub-paths — Str::is('horizon/*', 'horizon') is false, so visiting
  /horizon itself leaked into page_visits despite horizon/* being
  excluded. Same gap fixed for admin/*, app/*, _debugbar/*, og/*.

## 1.0.2 - 2026-09-11

Fixed

- Routes whose path is unpredictable (e.g. a short-link redirect
  fallback route matching an arbitrary key at the root) leaked into
  page_visits, double-tracking the same visit already recorded by
  the redirect package itself. Fixes #2.

Added

- page-visits.exclude_route_names: glob-matched against the current
  route name, for routes a path glob can't target. Empty by default —
  add your app's redirect-style route names after publishing config.
- sitemap.xml, llms.txt, robots.txt now excluded by default (path
  glob) — never real page views.

## 1.0.0 - 2026-09-11

Initial release.

- Terminable `TrackPageVisit` middleware — zero added latency, captures
  after the response is sent
- `TrackPageVisitJob` — full UA parse, IP anonymize/hash, referer
  classification, GeoIP resolution off the request thread
- Captures: path, route name, method, status code, device/browser/OS,
  geo, referer, browser language, app locale, UTM params
- Per-field `track_*` config toggles, glob-based path exclusion,
  `compliance.analytics_only` mode
- GDPR-style personal data export/erasure via `PageVisitPersonalDataService`
- Auto-registers into the `web` middleware group (toggle-able)

Built on jeffersongoncalves/laravel-visitor-fingerprint 1.0.0 for every
fingerprinting primitive.

## \[Unreleased\]
