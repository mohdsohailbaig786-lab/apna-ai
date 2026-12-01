# Apna AI

Apni zubaan. Apna ilm. Original lightweight Roman Urdu browser chatbot by Mohd Sohail Baig.

Live: https://mohdsohailbaig786-lab.github.io/apna-ai/

## Technology
- Vanilla HTML/CSS/JS; no build step, server or AI API key.
- Fast normalized intent, keyword and fuzzy matching; editable local knowledge.
- IndexedDB history/knowledge with small localStorage backup. JSON import/export.
- Optional WebLLM 0.2.89 in a module Worker using WebGPU, Qwen3.5-2B-q4f16_1-MLC. Third-party library/model retain their own licenses; see upstream repositories/model card.
- Versioned service worker, manifest, original SVG/PNG icons, installable in supporting browsers.
- Embed widget: load widget.js on a host page; iframe mounts only after opening. Demo: embed-demo.html.

## Run and deploy
Serve this folder over localhost or HTTPS; opening file:// will not support workers/service worker. GitHub Pages: main branch, root. No npm/build command needed. For updates bump all local asset version queries and the apna-v cache version in sw.js. Commit dependencies before index and sw. Never alter another repo to test embeds.

## Limits and privacy
Rule-based mode is not general intelligence. Neural AI is optional Beta and can hallucinate. Download requires substantial data/storage/memory; use local mode on weaker phones. No remote AI inference endpoint or keys. CDN and model hosts receive download requests/IP as normal; app does not send chat to them. Local data is not shared between visitors and may be cleared by the browser. Export backups. Embedded same-origin instances may share browser storage. Host-site policy can block scripts/iframes.

Free app code has no subscription/paywall; device/data/electricity and external hosting policies are outside the app. No promise of perpetual third-party availability.

## Content
Friendly Roman Urdu/Hinglish; respectful mainstream Sunni general content. No fatwa service or invented hadith citations. Ask a qualified Sunni scholar for religious rulings. No depictions of Prophet (SAW) or Sahaba.

## Files
index.html / style.css: UI; brain.js / knowledge.js: local brain; storage.js / manager.js: local data; app.js: chat; ai.js / ai-worker.js: optional neural mode; embed.js / widget.js / embed-demo.html: integration; sw.js / manifest.json / icons: PWA.

See DEVELOPMENT.md for checkpoints and remaining QA.

## Learning and voice
Math/knowledge quiz: ask mujhe math pucho, select easy/medium/hard, bas to stop. Knowledge grading uses token heuristics, not authoritative assessment. Local score/streak stored on-device. Optional voice input requires browser support/permission and may use provider servers; transcript is reviewed before sending. Output is off by default; hardware speech quality not guaranteed. Session context remembers channel/site or exact custom entry; forget context resets it.


## V7–V8
V7.1: bounded session topic follow-ups and explicit forgetting; live chat/mobile regression passed. V8: limited Urdu-script replies, Unicode/custom-Q&A normalization, Urdu/Persian digits, RTL messages. Quiz/context output may remain Roman Urdu. No universal translation claim.


## V9 appearance
Three lightweight themes, larger chat text, instant replies/reduced motion, and a local display label. Actual assistant identity remains Apna AI. No assets or frameworks added.


## V10 local insights
Explicitly opt-in; records future local questions only. No server, no cross-visitor analytics, quiz turns excluded. Bounded 200 unique questions/240 chars. Unknown local queries can prefill a Knowledge draft; JSON export contains question text. Clear separately from chat.

### V11 offline health
Settings checks active service worker shell files via MessageChannel; network signal is not proof of connectivity. Shell cache excludes the optional model. Storage estimate/persistence is browser-dependent; keep JSON backups. Full airplane-mode behavior must be checked separately.

### V12 portable backup
Settings exports custom knowledge and optionally last100 chat messages as unencrypted JSON. Schema-validated preview before merge; exact duplicates skipped, no deletion. Optional chat merge uses role+text, not date chronology. Max2MB/2000 entries/100 messages. Atomic IndexedDB transaction then best-effort local mirror. Excludes profile/name, preferences, insights, voice and model cache.

### V13 data integrity
IndexedDB is canonical for validated chat on startup; stale local mirrors no longer overwrite it. Input waits for startup, histories are bounded to100 messages, malformed records cannot become message markup. Knowledge imports deduplicate within a file and validate the merged2000-entry ceiling. Storage failures show a fallback/session-only warning, not a false save claim. IndexedDB open is bounded to5 seconds, handles blocked/version-change states, and writes snapshot data. Edits across multiple tabs are not live synchronized; reload before editing in a different tab.


### V13–V14: reliability and topic packs
V13 adds bounded IndexedDB startup, canonical-history hydration, validated imports and truthful local/session fallback notices. V14 adds9 original optional knowledge entries (general adab4, mechanical basics5). Open Knowledge, expand a pack to review, then Add. Duplicate exact entries are skipped; existing custom knowledge is retained. Download pack JSON works with ordinary knowledge import. All packs are local/light; no model or network download needed. These are basic study notes, not fatwas or professional engineering design advice.


## Complete release/test matrix
See [RELEASES.md](RELEASES.md) for V1–V18 features, scoped test results and limitations. [Run core checks](self-test.html) for21 fixed examples; this does not certify model/voice/offline behavior.

### V15–V18 hardening
Bounded non-evaluating arithmetic with Unicode operators and numeral support; isolated core diagnostics; safe text-based HTTPS answer links and copy/manual-select controls; exact cached-page navigation and an explicit cache-only shell probe (not a physical airplane-mode test). No embeddings or always-listening feature is bundled. Neural inference and real voice remain unverified.
