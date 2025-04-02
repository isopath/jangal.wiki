# Editor Specific Tips

## Zed

Zed uses `clangd` as the language for C and needs to be configured with a `compile_commands.json` file. This file grows with the number of files so we avoid tracking it with version control, however we include a script that you can use to create such a file at `.github/dev/generate_clangd_cfg.sh` which you can configure as a Zed task.

```json
[
    {
        "label": "Generate clangd configuration",
        "command": ".github/dev/generate_clangd_cfg.sh",
        "cwd": "$ZED_WORKTREE_ROOT",
        "show_summary": false,
        "show_output": false
    }
]

```