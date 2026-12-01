# Apna AI — release and test record

Live: https://mohdsohailbaig786-lab.github.io/apna-ai/

Development and scheduled durability sessions:29 November–1 December2026 (Asia/Kolkata). Waiting intervals were not active development. Only apna-ai was modified.

| Version | Capability | Recorded live check |
|---|---|---|
|V1|Core Roman Urdu chat, normalized/fuzzy FAQ, name, math, PWA/history|Greeting/FAQ/fallback/fuzzy/name/history; desktop and390px; active SW|
|V2|Local Knowledge CRUD/search/import/export|Add/edit/delete/search/read-only built-ins, JSON roundtrip, immediate chat and reload|
|V3|Opt-in WebLLM Worker/WebGPU neural Beta|AI-off lightness, capability fallback and cancellation; model download failed/stalled, no successful inference|
|V4|Lazy floating embed and technology story|embed-demo open/close/Escape;7×8=56;390px|
|V5|Optional voice input/output controls|Permission-denied/unsupported fallback, locale/output controls; real transcription/audio unverified|
|V6|Interactive math and knowledge quiz, identity|Correct/wrong/levels/stop/unrelated exit;40 arithmetic checks; persisted synthetic scores|
|V7|Session follow-up context|Channel/site/custom follow-up, reset, quiz exit; mobile|
|V8|Urdu script/RTL|Greeting/identity/custom answer/numeral math/scholar fallback/quiz commands|
|V9|Themes, text size, display name, reduced motion|Local persistence/reset, safe label rendering;390px|
|V10|Opt-in local insights and teach-this drafts|On/off/counts/misses/draft/export/reload|
|V11|Truthful shell/storage health|24/24 and simulated incomplete cache; update/storage controls|
|V12|Previewed portable backup and non-destructive restore|Optional chat, invalid/oversize rejection, dedup and100-message bound|
|V13|Canonical IndexedDB hydration/import bounds|Stale mirror repaired; duplicate collapsed; over2000 merge unchanged|
|V14|Original local knowledge packs|Adab4/mechanical5; add/dedup/immediate answer/persist/JSON roundtrip|
|V15|Bounded parser instead of evaluated math code|12 live cases incl.Unicode/Urdu/operators/limits; real390px chat|
|V16|Isolated repeatable core diagnostics|21/21 live,390px, generated report content; no personal-data scripts/model|
|V17|Safe HTTPS answer links and copy controls|Streaming/history, literal markup, no credential links,8-link cap; real clipboard denied→manual selection; simulated success branch|
|V18|Exact cached navigation and explicit cache-only shell probe|Live cache-only shell200withmarker, missingasset503, realchat4; exactcachedself-test21/21;390px/doc375/errors[];31/31 shell|

## Honest limits
This is an original educational app built on standard browser technologies, not a newly invented foundation model. The default brain matches authored knowledge and patterns; it does not know everything or browse live facts. Semantic embedding models were deliberately not added to the lightweight baseline.

The optional neural mode uses third-party WebLLM and model weights, downloaded only by consent, on suitable WebGPU hardware. No successful inference was verified in this test browser; keep the Beta label. Model answers may be wrong and religious safeguards are not a formal guarantee. Phones may lack enough memory/GPU; default mode remains available.

Voice recognition may involve the browser provider and internet. Actual voice input/output is unverified here. No always-listening/wake-word feature: unnecessary privacy/battery burden.

A full physical airplane-mode reload has not been verified. Cache inventory and V18 cache-only checks are narrower. Browser storage can be evicted; exported JSON is unencrypted and may contain private text. Back up carefully. Knowledge is per browser, not shared with the creator; cross-tab edits are not synchronized.

No AI API keys, paid AI backend, accounts or server for chat. Device, connectivity, hosting and third-party availability remain outside the app’s control; this is not a guarantee those services stay free forever.

Further version numbers alone do not improve this release. Expansion is stopping at the stable feature boundary once V18 verifies: extra heavy downloads or always-listening features have no demonstrated benefit for this slow-data baseline. No speculative capability is advertised as working.
