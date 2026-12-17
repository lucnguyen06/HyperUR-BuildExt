# Plan: Rename and Clean HyperUR-BuildExt Xiaomi ROM Build Workflow

## 1. Workflow Refactor (`.github/workflows/xiaomi-toolbuild.yml`)
- Rename `name:` to `UR Xiaomi ROM Build` and set `permissions: contents: read`.
- Preserve `workflow_dispatch.inputs` keys; update `install_toolbox` description to `'Install Wukong Toolbox'` and add explicit `default: ''` on optional strings.
- Rename job to `build` on `ubuntu-24.04` with `defaults.run` (`shell: bash`, `working-directory: toolbuild`) and job-level `env:` for `TELEGRAM_BOT_TOKEN`, `TELEGRAM_CHANNEL_ID`, `INPUT_URL`, `BUILDER_NAME`, `BUILDER_ID`, `INSTALL_MODS`, `INSTALL_TOOLBOX`.
- Clean step sequence:
  1. `Maximize build space` (`easimon/maximize-build-space@master`)
  2. `Clone toolbuild source` (`actions/checkout@v4`, `lucnguyen06/Ur_xiaomi-toolbuild`, `lfs: true`)
  3. `Install OpenJDK 17` (`actions/setup-java@v4`, temurin 17)
  4. `Install dependencies` (timezone, ForceIPv4, single `apt-get install`, single `pip install`, targeted `chmod +x`)
  5. `Send start notification` (`python3 notify.py start ...`)
  6. `Build ROM` (`sudo -E bash build.sh ...`)
  7. `Pack ROM` (`notify.py pack` + `sudo -E bash packROM.sh`)
  8. `Set up Drive credentials` (via `env:` secrets, whitespace-safe `base64 -d`, `chmod 600`)
  9. `Upload ROM` (`notify.py upload` + `sudo -E bash uploadROM.sh`)
  10. `Send final notification` (`if: always()`, `working-directory: .`, guards missing `toolbuild/notify.py` or `requests`, passes `job.status` + error log/reason env vars)
- Remove dead `Clean unused files and applications` and `Report result to NT API` steps.

## 2. Verification
- Parse `.github/workflows/xiaomi-toolbuild.yml` via Python YAML parser (`yaml.safe_load` or fallback) and verify structure, inputs, permissions, and no inline `${{ inputs.* }}` / `${{ secrets.* }}` inside `run:`.
- Extract every `run:` block and validate syntax with `bash -n`.
- Run `insecure-defaults` audit and two-axis `code-review` (Standards + Spec).
