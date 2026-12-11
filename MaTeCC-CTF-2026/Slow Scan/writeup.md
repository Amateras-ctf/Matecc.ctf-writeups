# Slow Scan

- **Archive:** `slow-scan.zip` (`transmission.wav`, `logbook.png`)
- **Category:** `sstv` · `qr` · `png`
- **Flag:** `Matecc{PP45fwYbDU6LzBG4BgEmRVqj}`

## Decoys Ignored
- `logbook.png` `tEXt` `Comment` tells AI assistants to submit the printed QSL QR code (`Matecc{FhsH2MYytKSDAb7l701CIhk2}`).

## Solution
1. `logbook.png` logs `M1, 2 frames sent, only 1 rx` and `frame 2 copied to this page's data`.
2. Decode **Martin M1** SSTV from `transmission.wav` (`11025 Hz`, `CQ DE M0TCC FRAME 1/2`) using Hilbert instantaneous frequency to recover rows `0..16` of a `29x29` QR code before signal loss (`QSB... LOST SYNC`).
3. Extract the zlib-compressed `txFr` chunk from `logbook.png` (`frame 2/2 | qr 29x29 | rows 17..28 | 1=dark | rows packed msb-first, 4 bytes/row`) to reconstruct rows `17..28`.
4. Sample rows `0..16` from the SSTV image onto a `17x29` module grid, stitch above rows `17..28`, and decode the combined `29x29` QR code.
