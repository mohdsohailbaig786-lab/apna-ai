# Development checkpoints

Project start/checkpoints: 29 November 2026, Asia/Kolkata. This repo is source of truth. Only apna-ai may be changed.

## Shipped sequence
- V1 core: greeting/FAQ/fuzzy/fallback/math/name/history, responsive shell, SW. Desktop and same-origin 390px live iframe tested. Fixed name recall capturing kya.
- V2 knowledge: CRUD/search/readonly built-ins, JSON Blob export and File import roundtrip, runtime chat use, IndexedDB reload persistence tested live.
- V3 optional neural Beta: WebGPU + shader-f16 and device-memory capability; consent/progress/cancel; lazy pinned WebLLM Worker; Qwen3.5 2B. With AI off no heavy resources observed. Non-WebGPU simulated capability reports unavailable; 390px layout fits. Local chat after cancellation returns 2+2=4. Runtime listeners captured no app errors in local tests. First model attempt failed Cache.add network error. Second remained fetching parameters and was cancelled. NO successful inference claimed.
- V4 embed/docs implementation in progress; must live-test widget open/close, chat, 390px, error listeners and SW before reporting V4.

## Important QA distinctions
Browser preview remote resources can be blocked by private-context policy; preview new components fully inline. Actual live source tests use main-world script injection because isolated evaluate does not see app globals. Full offline network interception has not yet been tested; active SW/cache alone is not proof of a successful offline launch. No blanket browser-console claim: runtime listeners scope stated.

## Remaining roadmap (continue without approval)
V5 optional voice, browser support/fallback, clearly disclose speech recognition may use browser-provider service. Next interactive arithmetic and knowledge quiz plus clear assistant/creator identity. Then context, Urdu script, personalization, safe packs, local analytics, accessibility/themes, PWA/offline resilience, backup polish. Optional semantic embeddings only if meaningful and reliable, lazy Worker, never first-load. No fixed version ceiling; only add meaningful tested capabilities.

Owner expects at least two days of careful work: schedule second-day actual persistence/update/offline and regression checks, not artificial idle claims. Each version needs live test before report and before moving on. Keep this ledger current.

## V4–V6 verified, 29 November
V4 widget actual 7*8=56, close/Escape, generated copy, 390px host/chat no overflow, apna-v4 active, same-origin only. V5 real mic permission denied gracefully; simulated unsupported hides mic; output opt-in toggles/locale, typed greeting, no captured runtime errors, apna-v5 activated. No successful transcription/audio claimed. V6 initial regex escaping bug fixed with asset/cache version6.1; actual conversation correct/wrong, levels, stop, knowledge close answer, unrelated exit, identity, religious safeguard. 40 arithmetic checks covered all four operators; stats reloaded; 390px fits; apna-v6.1 active. Scores in test browser are synthetic QA data.

V7 session context implementation pending live verification.


2026-11-29: V7.1 independently live-verified after fixing invalid string newlines. Actual channel/site/custom follow-ups, reset, quiz exit, mobile390 and captured errors passed. V8 Urdu integration pending live checks. Next: accessibility/customization, local analytics, persistence and second-day regression.

V8 live verified: Urdu greeting/identity/RTL, custom Urdu answer, numeral math, scholar/unknown fallback, quiz commands, Roman context, mobile390, errors empty and cache8. V9 appearance preview passed; live checks pending.

V9 live verified: themes, local label safely rendered, large19px/calm/name/theme persisted together after reload; reset and Urdu/math/quiz regression, mobile390 no overflow, errors empty and cache9. V10 insights pending live checks.

V10 verified live: opt-in/off, counts, missed questions, Teach this, JSON export and reload. Cache apna-v10; mobile390 no overflow/errors.
V11: truthful cache handshake, offline/network signal and storage diagnostics; live verification pending.

V11 passed live:24/24 cache, simulated23/24 incomplete then restored, update, arithmetic,390px scroll375/errors0/heavy requests0. Full airplane-mode test not claimed.
V12 portable backup implementation; live tests pending.

V12 passed live: default export0chat/opt-in68; invalid and>2MB rejected; preview no mutation; duplicate knowledge1->1; optional chat68->69->69; restored answer immediate and persistent.205-message boundary exports last100; apna-v12.2 shell25/25;390px scroll375/errors0. Synthetic fixture cleaned.
V13 preview: canonical DB beats stale mirror, mirror repaired, inputs enabled after hydration, errors0 and390px scroll375. Live pending.


## V13 live integrity verification — 2026-11-29
Passed: IndexedDB canonical history wins over stale localStorage; mirror repaired; startup send enabled after hydration; knowledge import exact duplicates collapse to one; merged total over2000 rejected without mutation; imported answer immediately available. Fixtures restored to original history68/custom0. Greeting, fuzzy Roman Urdu, arithmetic, Urdu greeting passed. Cache apna-v13:25/25. Verifier c811284d6417db16f31233d1d1eb874a. Full airplane mode, actual microphone and successful neural inference remain unverified.

## V14 knowledge packs
Original general adab4 and mechanical basics5 entries. Preview before explicit Add; exact dedup; existing manager limits and storage; downloadable standard knowledge JSON. No remote dependency. Private390px exact-module preview:5 added, no overflow. Live tests passed2026-11-29: mechanical add5, exact duplicate still5, adab add total9, immediate force/adab answers; persisted9 in fresh390px frame; downloaded adab JSON4 imported4; no overflow390/375; action error listeners empty; heavyResources0 with AI off. Original knowledge0 and history68 restored. Cache26/26. Service worker apna-v14 with current query versions.

## Next work / longitudinal checkpoint
After V14 live tests, return for a genuine next-day persistence and offline-shell regression. Continue meaningful releases: privacy-first encrypted portable backups (Web Crypto, opt-in local passphrase, never stored), better offline proof and accessibility. Never claim elapsed two-day testing before it happens. This repo is source of truth.


### V14 confirmed / next session
Live release verified2026-11-29. Post-cleanup fresh-page readback dbCustom0/uiCustom0, dbHistory68/uiHistory68, packCards2, cache apna-v14:26/26. Verifier5505b7cdbc10b0c6a96a75f20dcd0c7d. Earlier cleanup verifiers could not see dataset-only results and are superseded by this on-page actual readback. No pack fixtures retained. A separate data-store key regression.v14 contains a non-private next-day sentinel; check then remove it.
Next: longitudinal persistence regression on2026-11-30 evening Asia/Kolkata, then V15 privacy/backup improvements. Current code source of truth: index uses?v=14, packs.js4661chars, SW apna-v14/26assets. No ceiling, do not finish solely for reaching14. No elapsed two-day claim yet.


## V15 — bounded arithmetic,2026-11-30
Next-day persistence passed: V14 sentinel retained after browser restart and24h interval; history68/custom0; cache26/26. This is persistence, not proof of a network-off launch.
Original tiny recursive-descent math parser replaces Function evaluation. Unicode ×/÷/minus and Urdu/Arabic numerals, precedence, parentheses, unary signs and decimals;12-significant-digit display with rounding note.80-character input, nesting12, finite intermediate results bounded1e12. % means remainder, exponent unsupported. Exact private module preview passed12 cases. GitHub readback matches4 changed files. Live V15 tests pending.

V15 normalization fix: preserve Unicode operators before wrappers normalize input. Bumped cache/queries15.1 to avoid mixed cached assets. Live verification still pending. Next improvement should be meaningful and small, not adding a heavy model by default. Planned V16: reproducible isolated self-test diagnostics for core matching/math/validation without changing chat or knowledge. Day3 durability check expected2026-12-01 evening Asia/Kolkata; no claim yet.


### V15.1 live passed2026-11-30
Twelve arithmetic cases passed through final reply wrappers: precedence/Unicode/Urdu digits/negative/decimal/zero division/brackets/remainder/large-limit/exponent error. Real390px chat submission returned20;375px document width, errors[] and heavy AI resources0 during test; original68 history restored. Greeting, fuzzy spelling, channel FAQ, Urdu greeting, fatwa refusal and fallback regressions passed. apna-v15.1:27/27 shell. Verifier db1ba96960da3129bd89c2a206180ea0. Neural inference, real voice and full network-off launch remain unverified.
Next session V16: original isolated self-test diagnostics page for matching/normalization/math; no owner data mutation, no models. Check regression.day2 sentinel after second interval and remove it. Next scheduled2026-12-01T19:30+05:30. Project remains ongoing.


## V16 diagnostics,2026-12-01
Second durability interval passed after browser restart: regression.day2 sentinel intact, history68/custom0, V15.1 cache27/27. New isolated self-test page tests core math/normalization/fuzzy/FAQ/scholar referral/fallback/knowledge shape. No app, storage or model code loaded.21/21 exact private-preview tests; live pending. Cache apna-v16 includes self-test assets. Plan meaningful final polishing: safer clickable answer links/copy controls and consolidated release documentation; do not add heavyweight speculative downloads merely to increase version count.


## V16/V17 final verified evidence
V16 isolated21/21 live and390px/document375/errors[]; generated report six nonpersonal fields21/21 inspected (JSON attachment saving unsupported, no saved attachment claimed). Cache29/29. Verifier ece192929f7ce78233c3a14b72082c24.
V17 real streamed Ilm answer has safe HTTPS/no-referrer/noopener link; restored bot history has one copy control each. Literal malicious markup creates0images, credentials0links, cap8. Real clipboard denied→manual selection; simulated success branch copied exact text.390px/doc375/errors[]/heavy0. History68/custom0 and insights unchanged restored; core21/21; cache30/30. Verifier67e46385c27376b4150416dfff702c89.
V18 live so far: cache markerapna-v18,31/31 shell; cache-only real chat2+2→4; known shell200withmarker; uncachedrequest503withtruthfulmessage; history68 restored,insightsunchanged,heavy0. Exact cachedself-test page21/21 (not main-indexfallback). Mobile/final verification pending. This test does not switch device network off; physical airplane mode remains unverified.

V18 final live verified2026-12-01:390px/document375, cacheproofapna-v18,31/31,streamanswer20,errors[]/heavy0,history68/custom0. Verifier9ed06ef651084ca319bdb00d3e2f41ac. Physical airplane-mode, neural inference and realvoice remain unverified. All test sentinels removed.

## Stable release boundary
V1–V18 delivered in one public repo with scoped live tests and reports across Nov29–Dec1. Further version-number inflation is not useful: optional embeddings and always-listening add weight/privacy/battery costs without demonstrated reliable benefit in this environment. Stop expansion at this coherent lightweight baseline rather than advertise unverified capabilities. Final owner visual judgment and real-device GPU/microphone/offline tests remain important. No other repos modified.
