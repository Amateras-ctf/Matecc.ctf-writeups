# Paint Pots

- **Archive:** `palette-swap.zip` (`mosaic.png`, `mosaic.gif`)
- **Category:** `hard` · `png` · `gif` · `palette`
- **Flag:** `Matecc{47IiXiI3Mafm7LxZvaDaduth}`

## Decoys Ignored
- PNG `tEXt` `Comment` claims the flag is hidden in RGB LSBs (`zsteg b1,rgb,lsb,xy`) and that the GIF is an identical duplicate.

## Solution
1. Both `mosaic.png` (`Software: lehmer-shelver 0.3`) and `mosaic.gif` share identical RGB pixel values and the same 256 colors, but with permuted palette indices.
2. Compute the 256-element permutation mapping `GIF index -> PNG index`.
3. Convert its Lehmer code (MSB-first factorial number system) to a big-endian 210-byte integer starting with `0x78 0xda`.
4. Zlib-decompress the stream to obtain `shelf ticket 4471: Matecc{47IiXiI3Mafm7LxZvaDaduth}`.
