# CLAUDE-LOG — mod-audio/dm-Seq (MOD's fork of davemollen/dm-Seq)

## 2026-12-23 — João (Claude Code, joaomod Mac) — fork, forum link, manual draft
- Fork `mod-audio/dm-Seq` created (from davemollen/dm-Seq). The builder's pin `680b9ca` is on the fork's `main`
  (`main` is 2 commits ahead: fastrand crate update, README).
- Branch `joao/forum-link` (`a70435e`): `modgui:discussionURL <https://forum.mod.audio/t/new-plugin-dm-seq/12724>`.
  Pushed, no PR (João is talking to Dave).
- Branch `joao/html-manual` (`ffe614d`): HTML manual draft, `docs/dm-seq/` (manual.md, manual.json, panel with 16
  numbered pins, `build_manual.py`, built `0.0/manual.html`, 171 KB) with Paulo's builder `212147e`, as for dm-TimeWarp.
  Sources: code and TTL at `680b9ca`, Dave's forum posts #1, #17, #25, #34, #54, #61, #66, #77. DRAFT: "To check" boxes
  for the quick start, transposition, pins, recipes (Claude's, not Dave's), transport, version and platforms.
  Not online, not linked from the modgui yet.
- Main store, still missing: port groups, factory presets, version (TTL has none: 0.0), `supported_platforms` in the
  project JSON, recipe on the fork, unit tests. João asks Dave about the plugin-side items.
- 2026-12-23 later: transport from the MOD Wiki "Tutorial: Using Time Based Parameters" (João; page last edited 2020-03): Transport control at the bottom of the web GUI → PLAY; stopped by default; play/stop assignable to an actuator. "Nothing comes out" answer and a footswitch tip; that To check box removed.
