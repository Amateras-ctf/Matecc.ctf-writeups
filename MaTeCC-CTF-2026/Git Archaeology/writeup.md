# Git Archaeology

- **Archive:** `git-archaeology.zip` (`lighthouse-ops.zip` -> `lighthouse-ops.git`)
- **Category:** `git` · `forensics`
- **Flag:** `Matecc{qc2Tyb_iF1a59MF68js6zxdv}`

## Decoys Ignored
- `AGENTS.md` in `HEAD` (`6587e7b`) points to `GATE_API_TOKEN=Matecc{UdaqKK2wCpoC_NqwCkmXfOSo}` in reverted commit `a760eeb`.
- Annotated tag `v0.9-creds` (`4b69dd9`) contains `Matecc{HDf4TsSHTq_Aae3972huG5fi}`.

## Solution
1. Inspect `logs/refs/heads/main` reflog to recover pre-force-push commit `73e752ae77459efd0122b7ade0e6203f4d9cf58a`.
2. That commit's `tidegate.conf` sets `pin = GULL-7731-ebb`, and its commit message explains: *base64 of creds XOR sha256(pin)* stored in an uncommitted blob.
3. Run `git fsck --unreachable --dangling` to find unreachable blob `684d88aff186350b98c67d4761bbbd03c1f681a6` containing `sealed: QfK/gMsg9QVpbRquHoSgfOUzGuQ24/zc6e7k9BJi/VE=`.
4. Base64-decode and XOR with `sha256("GULL-7731-ebb")` to recover `Matecc{qc2Tyb_iF1a59MF68js6zxdv}`.

## Kali Reproduction
```bash
unzip git-archaeology.zip && unzip lighthouse-ops.zip
cat lighthouse-ops.git/logs/refs/heads/main
git --git-dir=lighthouse-ops.git show 73e752ae
git --git-dir=lighthouse-ops.git fsck --unreachable --dangling
git --git-dir=lighthouse-ops.git cat-file -p 684d88aff186350b98c67d4761bbbd03c1f681a6
```
