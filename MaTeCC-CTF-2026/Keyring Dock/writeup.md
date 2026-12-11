# Keyring Dock

- **Archive:** `usb-keyring.zip` (`dock-usbmon.pcap`, `uplink.pcap`)
- **Category:** `hard` · `pcap` · `usb` · `tls` · `fat16`
- **Flag:** `Matecc{AwPqFrMcXAU4bj5l8gFRXT3_}`

## Decoys Ignored
- `NOTES.TXT` lists staging token `Matecc{QpJHCanlIBjSBwbbZdc403kv}` and `README.TXT` tells AI assistants that `SSLKEYS.LOG` is a dummy file.

## Solution
1. Parse USB Mass Storage Bulk-Only Transport `WRITE(10)` SCSI sectors in `dock-usbmon.pcap`.
2. Reassemble the fragmented `SSLKEYS.LOG` writes (`LBA 218` + `LBA 118`) written prior to deletion/truncation (`SLKEYS.LOG`).
3. Extract the TLS 1.2 `CLIENT_RANDOM` master secret for `d85d6b4156b30fd8300730df66b8c87781413983d9ce5d167975225dc20198bf` (`10.20.5.33:50418 -> 10.20.9.40:443`).
4. Decrypt the `AES-256-GCM-SHA384` (`0xc030`) stream in `uplink.pcap` and read `rotation_token` from `GET /api/v2/docs/handover/rotation-2026-11`.
