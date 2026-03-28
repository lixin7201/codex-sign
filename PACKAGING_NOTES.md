## Packaging Handoff

This folder is a minimal handoff set for another person to package the project on macOS.

Included:
- `ncs_register.py`
- `auto_scheduler.py`
- `ncs_register.spec`
- `requirements.txt`
- `README.md`
- `CHANGELOG.md`
- `.env.example`
- `config.json`
- `zhuce5_cfmail_accounts.json`

Notes:
- `config.json` has been sanitized. Sensitive fields such as bearer tokens and upload tokens were replaced with placeholders.
- `zhuce5_cfmail_accounts.json` was also sanitized. The `accounts` list was cleared on purpose.
- Generated runtime data was intentionally excluded: `NCS_Register.exe`, `NCS_Register_Setup.exe`, `build/`, `codex_tokens/`, `ak.txt`, `rk.txt`, `registered_accounts.txt`, `ref_debug.log`, and `__pycache__/`.
- The current project is a console app, not a GUI app. A macOS packager should treat it as a CLI-first build.
- If the packager wants to keep `cfmail` support, they will need to refill `zhuce5_cfmail_accounts.json` with valid values after packaging.
- If the packager needs the original Windows installer chain for reference, it remains in the source project root and was not copied here.
