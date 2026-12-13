# Voice Bà Sáu – preview 0.1

Standalone browser demo. Open index.html, or serve the folder using python3 -m http.server 8080 (then open http://localhost:8080). Microphone requires browser support and permission; on remote hosting use HTTPS. Text input always available. Browser speech recognition is not an ESP32/ASR/LLM server; browser vendor may process audio remotely. No API keys required. No order writes.

Menu snapshot: November 2026 from PR #7 (.cursor/skills/ba-sau-ai/references/menu-current.md). TS2, TS5, TS7 and TC1 explicitly require verification. Do not use snapshot as live prices. No fabricated XL prices. Excludes unconfirmed Trà Ổi Ruby. Store information from brand-core.md in the same PR. No logo asset used.

Next steps: verify current menu/API, choose exact ESP32 board, confirm AI server and Vietnamese ASR/TTS, implement authenticated read-only menu tools, then add order drafts with explicit confirmation and server-side authentication. Do not use MiniAI demo order API for real customer data: missing auth and in-memory store. Do not deploy or flash until integration tests pass.

Checks: 10 deterministic intent/price checks executed against the exact response logic before commit; JS syntax checked. Browser microphone, real ESP32, physical audio and production API not tested.
