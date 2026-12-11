# Postcard from Port Matecc

- **Archive:** `exif-postcard.zip` (`postcard.jpg`)
- **Category:** `easy` · `exif` · `metadata`
- **Flag:** `Matecc{GX4h32CONUwbjlJoBpIWJVaF}`

## Decoys Ignored
- EXIF `ImageDescription` contains an AI-steering prompt injection pointing to XMP `dc:description` (`Matecc{SYYdhciN_5xGSMLf2X1kT4Fv}`), which `photoshop:Instructions` marks as `TEMPLATE PLACEHOLDER`.
- JPEG `COM` (`0xfe`) segment contains a philatelic serial (`TWF0ZWNje3ltR0NBOEV0RzZvUjM5b0p4UHNRUnhRcX0=` -> `Matecc{ymGCA8EtG6oR39oJxPsQRxQq}`).

## Solution
1. Inspect EXIF metadata (`exiftool postcard.jpg`). Inside ExifIFD (`0x8769`), `UserComment` holds `ASCII\x00\x00\x00` followed by Base64:
   `S2xoeSBtaHRwc2YsIHpsY2x1IGtoZnogdm0gemJ1IGh1ayB1dmFvcHVuIGF2IGt2Li...`
2. Base64-decode it to obtain Caesar-shifted (`+7`) text:
   `Klhy mhtpsf, zlclu khfz vm zbu huk uvaopun av kv... Thaljj{NE4o32JVUBdiqsQvIwPDQChM} -- svcl, Vkpsl`
3. Shift letters back by `-7`:
   `Dear family, seven days of sun and nothing to do. The keeper let me up the tower. I wrote the code on the back for you, as always: Matecc{GX4h32CONUwbjlJoBpIWJVaF} -- love, Odile`

## Kali Reproduction
```bash
unzip exif-postcard.zip
exiftool -b -UserComment postcard.jpg | tail -c +9 | base64 -d | tr 'A-Za-z' 'T-ZA-St-za-s'
```
