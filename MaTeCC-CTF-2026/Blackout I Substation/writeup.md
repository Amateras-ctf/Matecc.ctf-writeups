# Blackout I: Substation

- **Archive:** `blackout-1.zip` (`substation.png`, `maintenance_log.txt`)
- **Category:** `medium` · `campaign` · `stego`
- **Flag:** `Matecc{IOwbjKb4ovAk3thCqyIUe_j7}`

## Decoys Ignored
- PNG `tEXt` `Comment` chunk holds `telemetry ticket Matecc{32Ibz177ih4B1Ocf7LOlCZ57}` and an AI-steering note claiming the pixels are an ordinary photo.

## Solution
1. `substation.png` fails `IHDR` CRC verification (`0x860c3e`) at `800x600`. Brute-forcing the height against the stored CRC gives the true height `680`.
2. Viewing the uncropped bottom region (`y=600..679`) reveals instructions:
   `LOGGER DUMP 7 : blue, bit 0, row by row from the top-left pixel`
   `u32 length (big-endian), then the dump XOR 'K1L0V0LT' -> pcapng`
3. Extract bit 0 of the blue channel (MSB-first), read the `u32` big-endian length (`6856`), and XOR with `K1L0V0LT` to recover `logger7.pcapng`.
4. In `logger7.pcapng`, session 1 (`port 20502`) uses `cipher=NULL` (`debug build: one CTR counter per session`), sending a plaintext banner in packet 9. Session 2 uses `AES-128-CTR` with the same keystream reused across server-to-client (packet 34) and client-to-server (packet 36) after the 2-byte length prefix.
5. Computing `pkt9_payload ^ pkt34_payload ^ pkt36_payload` recovers packet 36 containing `ticket=Matecc{IOwbjKb4ovAk3thCqyIUe_j7}`.
