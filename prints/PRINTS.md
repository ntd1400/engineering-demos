# Print-ready STLs

Side-by-side percentile pairs exported from the demos, for a physical print. Each instrument is given at the
**5th-percentile-female** and **95th-percentile-male** hand, so a printed pair shows the size range a single
one-size tool cannot cover.

| File | Instrument | Hand | Key dimension |
|---|---|---|---|
| `laparoscopic-grip_05th-pct_165mm_32.5mm.stl` | laparoscopic grip | 165 mm | 32.5 mm grip dia |
| `laparoscopic-grip_95th-pct_210mm_41.4mm.stl` | laparoscopic grip | 210 mm | 41.4 mm grip dia |
| `ring-handle_05th-pct_165mm_bore22.0mm.stl` | ring instrument | 165 mm | 22.0 mm loop bore |
| `ring-handle_95th-pct_210mm_bore29.0mm.stl` | ring instrument | 210 mm | 29.0 mm loop bore |

You can also export any hand size live from the demos with the **Export STL** button; these four are pre-baked
for convenience. Byte-for-byte identical to the live exports.

## What these are (and are not)

A desktop print in plastic is an **ergonomic form study**: it lets you feel the grip diameter and the loop
size in your hand and photograph the size range. It is **not** a functional surgical instrument. Plastic cannot
be steam-autoclaved or used clinically; the clinical version is laser powder-bed-fusion Ti-6Al-4V ELI, which is
the path described in each demo's design-envelope panel. Label the print as a form/ergonomics mockup.

## Slicer settings

- **Units:** millimetres. Print **1:1**, do not scale.
- **Material:** PLA or PETG (FDM) is fine for grip feel; SLA/resin captures the finger grooves and loop rims
  more crisply.
- **Laparoscopic grip:** print standing on the distal (neck) end, dome up, or lay it on its side with supports.
  FDM ~0.2 mm layers; 15-20% infill is plenty for a handling mockup.
- **Ring instrument:** it is nearly planar, so lay it flat (the loops in the bed plane) for minimal supports;
  add light supports under the jaws and shank crossing. Resin recommended for the thin shanks and loop rims.
- **Titanium reference mass** (for context, not the plastic print): grip ~106-138 g as a 2 mm Ti shell; ring
  instrument ~31-35 g solid Ti. In PLA the prints weigh a fraction of that.

## The portfolio shot

Print the **5th + 95th pair** of one instrument and photograph them side by side. The diameter / loop-size
delta is the entire thesis made physical. Georgia Tech's Flowers Invention Studio and The Hive print for
students at little or no cost.
