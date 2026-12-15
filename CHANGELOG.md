# Changelog

## [0.1.0] - 2026-12-15

### Added

- `/persistent` command: runs GPT-6.3 Astra at the `disabled` (persistent) reasoning effort, with relabeled replies so replayed configuration updates match what was sent.
- Per-turn deadline in the system prompt: Codex's default 24h budget renewed every 12h, or a fixed budget such as `/persistent 4h`.
- Codex-style `<current_time_reminder>` after every tool batch.
- `curr_time` and `sleep` tools.
