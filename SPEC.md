# Audio Visualizer specification

| Implemented behavior | Acceptance |
|---|---|
| Capture live Windows WASAPI loopback or microphone and display six visualizers. | Feed a known stereo signal, check waveform/scope/spectrum/spectrogram, stereo and loudness readings, and confirm clean stream shutdown. |
| Float/reattach individual or all modules, pause docked rendering and select a frame rate. | Docked graphs freeze during pause while floating graphs continue; restore windows without losing capture. |
| Persist appearance and audio settings; reset loudness with `R`; check GitHub for updates. | Reload saved choices; mock the release API and confirm reset clears integrated statistics. |

Requires Windows and a compatible audio device/driver. Higher frame rates consume more CPU. Update lookup needs network access.
