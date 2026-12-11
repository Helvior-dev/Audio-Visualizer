# Progress

- PyQt6 UI in `gui/`; `core/` captures WASAPI audio into a ring buffer, computes DSP and owns configuration and update checks. Docked graphs share a timer; floating graphs have individual timers.
- The 2.2.1 baseline previously passed 21 offline tests and live WASAPI loopback/mic checks. No new package, audio capture or release was produced in the documentation task.
- Documented current behavior and acceptance checks. Next: see `PLAN.md` for verification when capture, UI or packaging changes.
