# Plan

| Order | Task | Depends on | Verification |
|---|---|---|---|
| 1 | Record the 2.2.1 source baseline. | — | Cross-check README, six modules and settings code. |
| 2 | Recheck configuration, DSP and capture lifecycle after changes. | — | Run `python -m unittest discover -s tests -v` in the venv. |
| 3 | Recheck live WASAPI and module windows when capture/GUI changes. | 2 | Switch loopback/mic and close all windows without recording audio. |
| 4 | Validate a new Windows artifact if requested. | 2 | Check launch/close and asset/version metadata; no release publication without approval. |

Independent: 1 and 2; 3 and 4 can be done separately after 2.
