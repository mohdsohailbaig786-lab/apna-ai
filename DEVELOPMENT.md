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
