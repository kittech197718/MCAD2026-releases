# MCAD2026 — Releases

Official installer distribution for **MCAD2026**, a professional 2D CAD drafting
application (DWG/DXF) by **MET Mechatronics Designed Co.,Ltd.**

> This repository hosts **installers only** — no source code. The shipped
> `MCAD2026.exe` is a natively compiled binary (no Python source inside).

## Install

### Option A — winget (recommended, no security warning)

```
winget install MET.MCAD2026
```

### Option B — direct download

1. Download `MCAD2026-Setup-2026.exe` from the latest
   [Release](../../releases/latest).
2. (First time on a MET-commissioned machine, to remove the "Unknown publisher"
   warning) download `MET-CodeSigning.cer` + `install_MET_cert.cmd` and run
   `install_MET_cert.cmd` **as administrator** once — Windows will then show
   "MET Mechatronics Designed Co.,Ltd." as the verified publisher.
3. Run the setup.

## Verify signature

The installer is Authenticode-signed by
`MET Mechatronics Designed Co.,Ltd. (C=TH)` and timestamped.

## License

Proprietary. Copyright (c) 2026 MET Mechatronics Designed Co.,Ltd. All rights
reserved. The installer is provided for licensed use only.
