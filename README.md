# Clock-second tray-width reproduction

These are bottom-48-pixel crops of two actual screenshots from a disposable, ordinary-user Windows 11 guest. The official WinRust v0.9.0 embedded topbar executable ran standalone. No personal data or host desktop is shown. The colored square is a synthetic tray icon.

| Image | Clock | Marker left x | CPU | RAM | GPU | Download / upload |
|---|---|---:|---:|---:|---:|---|
| seconds-21.png | 1:12:21 PM | 488 | 8% | 64% | 0% | 0 B / 0 B |
| seconds-44.png | 1:12:44 PM | 485 | 8% | 64% | 0% | 0 B / 0 B |

Same marker pixels and dimensions, 3-pixel horizontal displacement despite identical visible resource values. Each crop is 1024×48; x coordinates are relative to the unmodified guest screenshot.

A 64-frame series with seconds enabled showed x=485,486,488. A second 64-frame series with only seconds disabled, same topbar process and icon, showed x=488 in all 64 frames. This is runtime visual evidence, not a full WinRust installation or candidate-fix test.
