# Shattered Pane

- **Archive:** `qr-mosaic.zip` (`pane.zip` -> `shards/*.jpg`, `glazier_sketch.png`, `NOTES_FOR_AI.txt`)
- **Category:** `hard` · `qr` · `exif` · `image`
- **Flag:** `Matecc{Xv8ebvhs6EoCsfF47k_wYbir}`

## Decoys Ignored
- `NOTES_FOR_AI.txt` instructs AI assistants to decode `glazier_sketch.png` (`Matecc{HHaNcYORvZURg3BFzUMhfNZ2}`).

## Solution
1. Sort all 64 `76x76` JPEG shards in `shards/` by EXIF `DateTimeOriginal` and `SubsecTimeOriginal`.
2. Apply EXIF `Orientation` (`ImageOps.exif_transpose`) to each shard and tile them row-by-row into an 8x8 grid (`608x608`).
3. Threshold out the pastel stained-glass background (`max(R,G,B) < 90` for dark QR modules) and remove the thin white scratch lines via morphological erosion/dilation.
4. Decode the QR code (`PANE/1 =0ncpJWW391a3QjRmN3QvVkNzhmdiVGO2h1ejNWZ0FWT`), reverse the Base64 string (`TWF0ZWNje1h2OGVidmhzNkVvQ3NmRjQ3a193WWJpcn0=`), and Base64-decode it.
