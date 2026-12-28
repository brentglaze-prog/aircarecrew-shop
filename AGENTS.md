# Repository Hygiene & Architecture Rules

## 1. Refactor in Place (No Patch-on-Patch)
- **Fix root causes, never symptoms:** When modifying behavior or fixing bugs, refactor the existing module directly. Do NOT create wrapper scripts, monkey-patches, duplicate utility files, or conditional bypasses to work around broken code.
- **Single source of truth:** Never duplicate configuration constants, asset manifests, or core logic across files. Import from the canonical module.
- **Delete dead code immediately:** When replacing a function, scene, script, or asset, remove the obsolete implementation in the same commit. Do not leave commented-out blocks or unused legacy files in the codebase.

## 2. Strict File & Asset Discipline
- **No versioned filenames:** Never create files named `*_v2`, `*_new`, `*_old`, `*_backup`, `*_fixed`, or `*.bak`. Edit the target file directly; Git tracks history.
- **No temporary clutter:** Delete all scratch scripts, debug logs, temporary exports, and throwaway test files before concluding a task.
- **Runtime assets only:** Never commit raw source files (`.blend`, `.psd`, uncompressed textures, or scratch renders) into the repository. Only optimized runtime assets belong in the project tree.

## 3. Branch & Worktree Isolation
- **Never commit directly to `main`:** Always work on a dedicated, task-specific branch (`feat/<name>`, `fix/<name>`, or `phase-<n>-<name>`).
- **Atomic scope:** Keep changes strictly scoped to the assigned task or phase. Do not make unrelated opportunistic edits across untouched subsystems.

## 4. Mandatory Pre-Completion Audit
Before finishing any task or reporting completion, you MUST run and verify the following checks:
1. Run `git status` and ensure zero untracked scratch files, temp folders, or stray artifacts exist.
2. Run `git diff --stat` to confirm every modified or added file is intentional and actively referenced by the project.
3. Verify the project builds/loads cleanly with zero broken paths or missing imports.
