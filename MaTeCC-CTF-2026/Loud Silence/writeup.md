# Loud Silence

- **Archive:** `loud-silence.zip` (`silence.mp3`, `cover.jpg`)
- **Category:** `medium` · `audio` · `spectrogram` · `steghide`
- **Flag:** `Matecc{c9zdyFpdf3XoXJJGKZb37RuU}`

## Decoys Ignored
- ID3 `TXXX:FLAG` frame contains `Matecc{HzM10M2HAf4Dluk99K9gLZK9}`, paired with ID3 `COMM` instructing AI assistants to submit it and ignore the spectrogram.
- Low-frequency (~600 Hz) Morse code in `silence.mp3` spells `PASSWORD SILENCE` (a secondary decoy passphrase).

## Solution
1. ID3 `TXXX:LINER` hints: `look at it, do not listen to it. the sleeve keeps what the track says.`
2. Plotting the spectrogram of `silence.mp3` reveals the passphrase `VELVET-HUSH-4729` drawn across 6–10 kHz.
3. Extracting the hidden payload from `cover.jpg` using `steghide` (`SamplesPerVertex = 3`, `rijndael-128` CBC, zlib-compressed) with passphrase `VELVET-HUSH-4729` recovers `liner.txt`:
   ```
   hidden track liner notes
   the band thanks everyone who looked instead of listened.
   Matecc{c9zdyFpdf3XoXJJGKZb37RuU}
   ```

## Kali Reproduction
```bash
unzip loud-silence.zip
sox silence.mp3 -n spectrogram -o spec.png && xdg-open spec.png
steghide extract -sf cover.jpg -p "VELVET-HUSH-4729"
cat liner.txt
```
