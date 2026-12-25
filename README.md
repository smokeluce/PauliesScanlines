# Paulie's Scanlines for OpenEmu

Smooth horizontal scanline filters for **OpenEmu 2.0.9.1** (legacy Cg),
developed and tested on Orchard, a ~2008 iMac running OS X El Capitan 10.11.6.

Inspired by RetroArch's *Scanlines Sine Absolute Value* shader.
Original scanline algorithm: **RiskyJumps**.

No blur, no curvature, no phosphor mask — just a lightweight single-pass
sine-wave scanline profile with an adjustable brightness floor.

## Install

Copy the `.cg` files from `Filters/` to:

```
~/Library/Application Support/OpenEmu/Filters/
```

Then pick one in OpenEmu's filter menu.

## Variants

| Filter | Amplitude | Floor | Character |
|---|---|---|---|
| Paulie's Scanlines | 1.25 | 0.18 | The original balance |
| [Soft] | 1.10 | 0.35 | Gentlest, bright dark bands |
| [Classic] | 1.35 | 0.12 | Stronger, CRT-like |
| [Heavy] | 1.65 | 0.05 | Deepest dark bands |
| [RetroArch] | 1.25 | — | Sine Absolute Value edition, no floor clamp |
| [RetroArch Soft] | 1.00 | — | Lightest RetroArch edition |
| [RetroArch Classic] | 1.25 | — | Classic strength, RetroArch edition |
| [RetroArch Heavy] | 1.60 | — | Heaviest RetroArch edition |

Amplitude scales the sine profile before clamping; floor is the minimum
brightness preserved in the dark bands (lower = darker lines).

## Compatibility

- Tested: OpenEmu 2.0.9.1 on OS X 10.11.6 El Capitan (Orchard).
- Format: legacy Cg single-pass filters. Newer OpenEmu versions use
  different shader formats; support there is untested.

## Credits

- Paul Swonger — filter pack, variants, tuning.
- RiskyJumps — original RetroArch scanline algorithm.
