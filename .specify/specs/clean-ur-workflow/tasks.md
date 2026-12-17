# Tasks: Rename and Clean HyperUR-BuildExt Xiaomi ROM Build Workflow

- [x] T1: Initialize Spec Kit in `HyperUR-BuildExt` and write `constitution.md`, `spec.md`, `plan.md`, `tasks.md`
- [x] T2: Rewrite `.github/workflows/xiaomi-toolbuild.yml` with `UR Xiaomi ROM Build` branding, cleaned steps/dependencies, and hardened secrets/permissions
- [x] T3: Validate YAML structure, `bash -n` on all `run:` blocks, and verify zero legacy strings or inline secret/input shell expansions
- [x] T4: Run `insecure-defaults` check and two-axis `code-review` (Standards + Spec), apply hardening fixes, and mark all tasks complete
