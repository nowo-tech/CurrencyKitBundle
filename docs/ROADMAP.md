# Roadmap

The bundle is built slice by slice from [CONTRACT.md](CONTRACT.md) (section 22). Each slice is one pull request with
tests, docs and a green CI; 0.x tags per slice after their audit, **1.0.0** after Beacon adopts 0.1 / 0.2,
`bundle-req-audit` at 100 % of the applicable REQs and the REQ-SEC-004 audit.

## Slices

| Slice | Version | Content | Status |
| --- | --- | --- | --- |
| **S0** scaffold | `main`, no tag | Composer, Docker, Makefile + `release-check`, CI matrix, PHPStan, Igor, Rector, CS, coverage gate, Spec Kit baseline, docs set, Flex recipe, strict config tree | Merged (shipped with 0.1.0) |
| **S1** core | 0.1.0 | Domain and ISO 4217 table, storage, ECB and Frankfurter-compatible sources, guarded fetcher, console commands, Scheduler bridge, converter, manual rates (CLI), Twig filter, events, audit and HttpLog bridges, 7 locales | Released (v0.1.0; patch v0.1.1: `#[AsMessageHandler]`, transaction-doctrine `^1.8.1`, docs and tooling) |
| **S2** UI | 0.2.0 | UiKit + FormKit admin pages, house access pattern, change-log CSV, demos on UiKit, e2e | Not started (no UI code on `main`) |
| **Later** | 0.3.x+ | Per-tenant manual rates (QC-8), public read API `<prefix>/currency/v1/rates` (QC-12), more sources, non-EUR pivot | Not started |

Status as of 2026-11-30 (latest tag v0.2.0, which shipped the Deptrac layer check and the retry docs, not the UI; S2
is still not started). There is no open pull request for a slice.

## Road to 1.0.0

1.0.0 is tagged after Beacon adopts 0.1 / 0.2, `bundle-req-audit` at 100 % and the REQ-SEC-004 audit
([CONTRACT.md](CONTRACT.md) section 22, QC-13).

- **Slices left:** S2 (the UI, an immediate permissions audit). The "Later" row is not needed for 1.0.0. Distance:
  small to medium (one medium slice).
- **Open REQ gaps** (re-audit 2026-11-30, graded at v0.2.0 plus `main`): none blocking. REQ-IDE-003 (the twig rule
  exists), REQ-DOCS-018 (About website and topics set) and REQ-MSG-001 (handler attribute, retry docs) are closed.
  REQ-RUNTIME-004 stays ⚠️ until its wave starts; the plan is below.
- **REQ-RUNTIME-004 plan (runtime settings through a provider port; wave not reached, nothing built yet):** one typed
  `CurrencyKitSettingsProviderInterface` in `Application` (no framework types) serving the per-use values:
  `conversion.max_lookback_days`, `max_staleness_days`, `on_stale`, `rounding_mode`, `sync.max_daily_change_percent`,
  `sync.lock.ttl_seconds`, `backfill.*`, `outbound.timeout` / `max_duration` / `retries` / `max_bytes`,
  `manual.max_deviation_percent`, `allow_past`, `cache.ttl`. The default adapter keeps today's behaviour (bundle
  config; InstanceSettings only when installed and the host opts in); a host overrides it by aliasing the port. The
  settings that build services or reach out stay env-only and are never read from the database: `doctrine.*`,
  `sources.*.enabled`, the three ECB URLs and `frankfurter.base_uri` / `allow_private_network` (outbound endpoints, rule
  8: only behind the fixed host list and the outbound guard), `outbound.enabled`, `scheduler.*`, `ui.*`. The bundle
  clamps each value it gets (the documented ranges; a bad value falls back to the config default). Services ask the
  port on each use (the rate memo and the cache keep their versioned invalidation). Needs a settings table in
  `docs/CONFIGURATION.md` (key, type, default, secret, env-only) and a `settings()` list in code. Planned as one minor
  when the wave reaches the bundle; the 0.2 runtime-setting registration (audit VR answer Q3) folds into it.
- **REQ-SEC-004:** appendices VR and VR2 cover 0.1.0. No appendix covers v0.1.1 (a small change). S2 is an immediate
  audit (permissions), then the batch audit before 1.0.0.
- **Owner decisions still open:** none recorded. Decided: runtime-setting registration is deferred to 0.2 (audit VR
  answer Q3); instance-wide rates only in 0.x (QC-8, QB-4).
