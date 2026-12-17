# HyperUR-BuildExt Constitution

## Core Principles

1. **UR Xiaomi Branding & Clean Pipeline**: Workflows use `UR Xiaomi ROM Build` branding and reflect the active `Ur_xiaomi-toolbuild` pipeline (Fastboot-only delivery, Wukong Toolbox, Telegram notifications, Google Drive upload). Legacy NothingsVN, KaoriOS, NT Manager, and OTA/NT API steps are out of scope.
2. **Dispatcher Input Compatibility**: Existing `workflow_dispatch` input names (`input_url`, `builder_name`, `builder_id`, `install_mods`, `install_toolbox`) and active secret contracts must remain backward-compatible for external trigger bots.
3. **Security & Least Privilege**: Workflow tokens use minimal `permissions`, secrets and untrusted inputs are passed through `env:` (never interpolated directly inside `run:` shell commands), credentials use restrictive file modes (`chmod 600`), and broad `chmod 777 -R *` is avoided.
4. **Verification Gate**: Workflows must pass YAML parsing, `bash -n` syntax validation on every shell `run:` block, and security/code review checks before completion.
