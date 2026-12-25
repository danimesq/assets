# Redox ARMv7 asset and logo notes

This repository contains architecture-independent Redox artwork, including
the Redox logo and the standalone R-with-orbitals mark.

## The Redox R artwork

The repository contains several related assets:

- `logos/redox/vectorized_r_logo.svg`: the vector R-with-orbitals artwork.
- `logos/redox/vectorized_logo.svg`: the full vectorized Redox logo.
- `icons/redox/normal.svg` and `icons/redox/small.svg`: Redox icon variants.

These are image assets, not AArch32 executables. They do not require a CPU
architecture port. Their packaging, rendering, and licensing should still be
checked when included in a Redox ARMv7 image.

## Orbital launcher start button

The current OrbUtils launcher source loads its start-button image from:

`/usr/share/icons/places/start-here.png`

That installed path is supplied by the desktop resource set in
`danimesq/orbdata`, not directly by this repository's `logos/redox` files.
The source image in `orbdata/usr/share/icons/places/start-here.png` should be
compared with the vectorized R artwork before claiming that it is a direct
conversion or identical variant.

## ARMv7 considerations

- Include the required logo and icon assets in the target image when referenced
  by installed applications.
- Preserve the intended file paths and image formats.
- Verify SVG/PNG rendering and transparency on the ARMv7 Orbital stack.
- Do not treat the presence of these assets as evidence that Orbital or its
  launcher has been validated on ARMv7.

No CPU-specific port is identified for this repository.
