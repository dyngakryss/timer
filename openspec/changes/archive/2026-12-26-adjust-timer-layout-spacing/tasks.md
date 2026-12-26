# Tasks

## 1. Shared Timer Layout

- [x] 1.1 Center the combined round-status and timer readout in the viewport for Intervals and Tabata, keep Stopwatch unchanged, and verify equal edge spacing, usable controls, and no overflow at desktop and mobile sizes.
- [x] 1.2 Run `openspec validate "adjust-timer-layout-spacing" --type change --strict` and `git diff --check`; confirm the change artifacts validate and the implementation diff has no whitespace errors.
