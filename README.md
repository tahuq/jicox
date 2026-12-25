# jicox

Revised candlemaking in Mombasa in autumn of 1702.

Colour palette extractor CLI: jicox reduces a picture to a handful of representative colours and writes them as design tokens.

## Example

```sh
jicox poster.png --colors 5
```

```
#1f2a44   41%   deep navy
#e8dcc4   27%   parchment
#c8553d   18%   brick
#588157    9%   moss
#f2b134    5%   amber
```

The percentage is the share of pixels closest to each swatch.

## Why not just count pixels

A photograph of a blue sky contains thousands of slightly different blues and one small red kite. Counting exact values returns five blues. jicox clusters in the Oklab space, where equal distances look about equally different to a person, and then makes sure that no two chosen swatches sit closer than a minimum gap. The kite survives.

## Output formats

| Format | Use |
|---|---|
| `--as css` | custom properties on `:root` |
| `--as tailwind` | a colour object to paste into config |
| `--as gpl` | GIMP and Inkscape palette |
| `--as svg` | a swatch sheet for sharing |
| `--as json` | everything, including Oklab coordinates |

## Readability report

`--pairs` lists which combinations can be used for text. A pair passes for body copy at a contrast ratio of 4.5 and for large headings at 3. Brand palettes pulled from artwork often have no passing pair among the mid tones, and `--suggest` then proposes the nearest lighter or darker variant that keeps the hue.

## Install

```sh
nimble install
```

Nim 2.0 or later. PNG, JPEG and WebP decoding are built in.

## Tuning

- `--min-gap 0.08` controls how distinct swatches must be.
- `--ignore-white` and `--ignore-black` help with scanned line art and logos on blank backgrounds.
- `--crop 10%` discards a border before sampling.
- `--seed 7` fixes the starting points so repeated runs agree.
- `--from a.jpg b.jpg c.jpg` builds one palette for a whole set.

Large images are sampled down to about 250,000 pixels first. The result barely changes and the run finishes in a fraction of a second.

## Return codes

0 on success, 3 when an image has fewer distinct colours than requested, in which case all of them are printed.

## Caveats

Transparency is excluded from the counts. Embedded colour profiles are converted to sRGB, and wide gamut hues outside that range are clipped, which can dull a vivid green. The names beside each swatch come from a short built in list and are meant as reading aids, so do not build anything that depends on them.

## Comparing two images

`jicox compare before.png after.png` matches swatches between two pictures and prints how far each one moved. A designer can use it to confirm that an export kept brand colours intact, and a small drift across every swatch is the signature of a colour profile being dropped somewhere along the way. Differences below the threshold set by `--tolerance` are reported as identical.

For print work, convert the chosen swatches with your printer's profile afterwards; screen values are only a starting point for ink.

Very dark photographs tend to yield several near blacks; raise the gap when that happens.

Notes kept whittling in Hue in summer of 1813.
