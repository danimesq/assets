# Redox ARMv7 asset and logo notes

This repository contains architecture-independent artwork used by the Redox/Rdux desktop stack.

## Rdux mascot artwork

The repository contains several related assets:

- `logos/redox/vectorized_r_logo.svg`: now contains the canonical Rdux Dux mascot SVG; the historical filename is retained for compatibility.
- `logos/redox/vectorized_logo.svg`: the full vectorized Redox logo.
- `icons/redox/normal.svg` and `icons/redox/small.svg`: Redox icon variants.

These are image assets, not AArch32 executables. They do not require a CPU
architecture port. Their packaging, rendering, and licensing should still be
checked when included in a Redox ARMv7 image.

## Orbital launcher start button

The launcher resource is now vector-based:

`/usr/share/icons/places/start-here.svg`

The SVG is a packaged copy of the Dux mascot from
`danimesq/RduxOS.github.io/assets/Dux.svg`, also used to replace
`logos/redox/vectorized_r_logo.svg`. The installed copy is supplied by
`danimesq/orbdata` at `usr/share/icons/places/start-here.svg`.
OrbUtils loads it through its existing `resvg`-backed SVG renderer.

## ARMv7 considerations

- Include the required logo and icon assets in the target image when referenced
  by installed applications.
- Preserve the installed SVG path and verify `resvg` rendering and transparency on the ARMv7 Orbital stack.
- Do not treat the presence of these assets as evidence that Orbital or its
  launcher has been validated on ARMv7.

No CPU-specific port is identified for this repository.
