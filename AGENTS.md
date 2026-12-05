# AGENTS.md

- **Repository**: `ShitBot-Team/ShitBotUltra-CLI`
- **Component**: `shitbotteam.ultra.cli` (`github.com/ShitBot-Team/ShitBotUltra-CLI`, binary `sbu` / `sbu.exe`)
- **Status**: **Unimplemented (planning docs + baseline CI/release workflow templates only).** Do not scaffold Go modules or application source code unless explicitly requested.
- **License**: `AGPL-3.0-only` (`ShitBot-Team and contributors`)
- **Org Rules**: Read `../ShitBotUltra/AGENTS.md` (or upstream `ShitBot-Team/ShitBotUltra/blob/main/AGENTS.md`). `AGENTS.md` is the only agent file; do not recreate `agent.md`.

## 1. Current Contents & Scope

- `plan.md` — Planned CLI UX, flags (`--config-dir`, `--webui`/`--no-webui`, `--debug`, `--help`/`--version`, `config validate`, `update`), and Core integration contract
- `.github/workflows/{ci.yml,publish-release.yml}` — Baseline checks while unimplemented; Go test/build (`cmd/sbu`) and cross-platform `sbu_<ver>_<os>_<arch>` release templates activate once `go.mod` lands
- `LICENSE` — Full `AGPL-3.0-only` license

## 2. Architecture Boundaries (For Future Implementation)

- Use Go stdlib `flag` (no Cobra) calling only public `ShitBotUltra/runtime` (`New`, `Run`, `ValidateConfig`) and `sdk/*`.
- Never duplicate Core business logic, WebUI assets, adapter code, or direct SQLite access; never introduce `.sig`/key-rotation mechanisms for releases (SHA-256 only).
- Follow `../ShitBotUltra/AGENTS.md` for Git commits, PR issue linking, and licensing.
