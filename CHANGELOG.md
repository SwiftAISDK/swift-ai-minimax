# Changelog

## 1.4.2

- Align MiniMax request headers with @ai-sdk/minimax 3.0.88. The upstream per-model table keeps the language and video request policies already covered by Swift, including support for custom IDs. The owning MiniMax suite passed 70 offline tests. Reviewed npm @ai-sdk/minimax 3.0.84 to 3.0.88. Offline validation passed with 56 owning packages, 3839 reported owning tests, 1761 compatibility tests and 55 tooling tests. The source audit records matching-release changes and retained coverage gaps. Paid provider calls were skipped.
  Compatibility: Source-compatible user-agent refresh. Existing MiniMax language, image and video model IDs, aliases and request policies retain their behavior.
