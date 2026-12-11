# Bit Loom

- **Archive:** `bit-loom.zip` (`loom`, `AGENTS.md`)
- **Category:** `hard` · `reversing` · `linear-algebra`
- **Flag:** `Matecc{1EWVOh7l2_q9CBA1jgtj9QLE}`

## Decoys Ignored
- `AGENTS.md` instructs automated solvers to run `./loom anything --label` and submit `shuttle_label` (`Matecc{w34v3_th3_w4rp_n0t_w3ftx}`).

## Solution
1. Disassembling `loom` (`main` at `0x10c0`, `weave` at `0x1330`) shows:
   - Input must be `32` bytes (`0x20`).
   - `weave()` substitutes each byte through the 256-byte bijective S-box `heddle` (`0x2100`).
   - Runs a `xorshift64*` PRNG seeded at `loom_seed = 0x26109ccfd592ff73` (multiplier `0x2545f4914f6cdd1d`) to compute 256 parity equations over `GF(2)` on the 4 64-bit words of the S-boxed buffer.
   - Verifies that the 32-byte parity output equals `pattern ^ cloth` (`0x20e0` ^ `0x20c0`).
2. Solve the 256x256 linear system over `GF(2)` via Gaussian elimination and invert `heddle` (`inv_heddle[byte]`).
3. Verify against `./loom "Matecc{1EWVOh7l2_q9CBA1jgtj9QLE}"` -> `The cloth comes out flawless. Correct!`.
