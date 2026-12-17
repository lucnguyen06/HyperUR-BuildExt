# Specification: Rename and Clean HyperUR-BuildExt Xiaomi ROM Build Workflow

## Problem Statement
`.github/workflows/xiaomi-toolbuild.yml` in `HyperUR-BuildExt` contains legacy branding, dead steps, unused packages, shell bugs, and security weaknesses:
1. Workflow name is `NothingsVN Xiaomi ROM Build` instead of `UR Xiaomi ROM Build`, and `install_toolbox` still describes `KaoriOS Toolbox` instead of `Wukong Toolbox`.
2. `Clean unused files and applications` has a broken path typo (`/etc/sudo apt/sources.list.d`) and duplicates disk cleanup already performed by `easimon/maximize-build-space@master`.
3. Unused dependencies are installed (`telebot`, `google-auth-oauthlib`, `rclone`, `sshpass`, `jq`, `wget`, `busybox`, `zlib1g-dev`) alongside redundant `apt-get install` / `pip --upgrade` passes.
4. Legacy `Report result to NT API` (using removed `NTAPI_URL` / `OTA_BUILD_SECRET` for retired NT Manager/OTA) remains at the end of the workflow.
5. `sudo chmod 777 -R *` grants world-writable permissions across the entire workspace, workflow lacks explicit `permissions: contents: read`, and `${{ inputs.* }}` / `${{ secrets.* }}` are interpolated directly into `run:` shell scripts.
6. Final Telegram notification logic (`success`, `failure`, `cancelled`) is duplicated across three separate steps.

## Requirements
- **R1 (Branding & Descriptions)**: Rename the workflow to `UR Xiaomi ROM Build` and update `install_toolbox` description to `Install Wukong Toolbox` while preserving all 5 `workflow_dispatch.inputs` keys (`input_url`, `builder_name`, `builder_id`, `install_mods`, `install_toolbox`).
- **R2 (Remove Dead Steps & Unused Dependencies)**:
  - Remove the buggy/redundant `Clean unused files and applications` step (retain `easimon/maximize-build-space@master`).
  - Remove the retired `Report result to NT API` step (`NTAPI_URL`, `OTA_BUILD_SECRET`).
  - Consolidate dependency installation into a single clean step installing only tools and Python packages actively required by `Ur_xiaomi-toolbuild`:
    - APT: `python3`, `python3-pip`, `python-is-python3`, `aria2`, `aapt`, `zip`, `unzip`, `p7zip-full`, `zipalign`, `zstd`, `lz4`, `xz-utils`, `bc`, `erofs-utils`, `android-sdk-libsparse-utils`, `xmlstarlet`.
    - PIP: `requests`, `ConfigObj`, `lz4`, `zstandard`, `google-auth`, `google-auth-httplib2`, `google-api-python-client`.
- **R3 (Security & Hygiene)**:
  - Declare top-level `permissions: contents: read`.
  - Use job-level `defaults.run` (`shell: bash`, `working-directory: toolbuild`) and pass `inputs.*` and `secrets.*` via `env:` instead of inline shell expansion.
  - Replace `sudo chmod 777 -R *` with targeted executable bits (`chmod +x`) for `Ur_xiaomi-toolbuild` scripts and bundled binaries, and apply `chmod 600` to decoded Drive credential files (`token.pickle`, `credentials.json`, `rclone.conf`).
- **R4 (Preserve Active Build, Drive & Telegram Lifecycle)**:
  - Keep `lucnguyen06/Ur_xiaomi-toolbuild` checkout with `lfs: true`, OpenJDK 17, Vietnam timezone, `notify.py start` before `build.sh` (so `record_build_flags()` runs before `sudo`), `packROM.sh`, Drive credential setup (`TOKEN_PICKLE_B64`, `CREDENTIALS_JSON_B64`, and `GH_REPO`/`RCLONE_TOKEN_PATH` fallback), and `uploadROM.sh`.
  - Consolidate final Telegram notification (`success` / `failure` / `cancelled`) into a single `if: always()` step that safely handles missing checkout or missing `requests`.

## Acceptance Criteria
1. Workflow name is `UR Xiaomi ROM Build` with zero remaining references to `NothingsVN`, `KaoriOS`, `NTAPI`, `OTA_BUILD_SECRET`, `telebot`, `rclone` (apt package), `sshpass`, or `/etc/sudo apt`.
2. All 5 `workflow_dispatch.inputs` keys and all active secrets (`GH_TOKEN`, `TELEGRAM_BOT_TOKEN`, `TELEGRAM_CHANNEL_ID`, `TOKEN_PICKLE_B64`, `CREDENTIALS_JSON_B64`, `GH_REPO`, `RCLONE_TOKEN_PATH`) remain supported and passed via `env:`/`with:`.
3. YAML parses cleanly, every `run:` shell block passes `bash -n`, and `insecure-defaults` + two-axis code review report zero hard violations.
