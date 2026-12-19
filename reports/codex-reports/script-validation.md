# Script validation

## 2026-12-15 — Validate Zsh scripts without running macOS tuning operations

All five scripts passed zsh -fn locally. CI uses their native shell because ShellCheck lacks Zsh support. No macOS settings are changed.

The pull request carries the signed change and hosted check results. Revert the merged change to restore the previous behavior.

## Bound dependency review runtime · December 18, 2026

Limit dependency review to ten minutes with the existing read-only token.

Actionlint and diff checks passed. Revert through a reviewed change if validation regresses.
