# Keeper's Light

- **Archive:** `gif-timing.zip` (`lighthouse.gif`)
- **Category:** `medium` · `gif` · `animation` · `timing`
- **Flag:** `Matecc{_boD5ZkfcQrTOrfrt4l0AH2U}`

## Decoys Ignored
- GIF comment claims the flag is spelled in the top-right corner of frames `0–31` and supplies Base64 decoy `TWF0ZWNje2E3YVlRWHFNX0Myc3NuMFdtUVBMTVhuaH0=`.

## Solution
1. Inspecting the image frames reveals `KEEPER: HALVARD` painted along the base of the lighthouse.
2. Frame durations consist of 4 lead-in frames of `500` ms followed by 128 frames with delays in `{30, 40, 50, 60}` ms.
3. Map `{30: 0, 40: 1, 50: 2, 60: 3}` (2 bits per frame, MSB-first, 4 frames = 1 byte) to produce 32 bytes, then XOR with repeating key `HALVARD`.

## Kali Reproduction
```bash
unzip gif-timing.zip
python3 -c '
from PIL import Image
im = Image.open("lighthouse.gif")
d = [im.seek(i) or im.info["duration"] for i in range(im.n_frames)][4:]
mp = {30:0, 40:1, 50:2, 60:3}
raw = bytes((mp[d[i]]<<6)|(mp[d[i+1]]<<4)|(mp[d[i+2]]<<2)|mp[d[i+3]] for i in range(0, len(d), 4))
key = b"HALVARD"
print(bytes(raw[i]^key[i%len(key)] for i in range(len(raw))).decode())
'
```
