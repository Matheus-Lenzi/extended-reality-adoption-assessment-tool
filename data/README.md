# Evaluation data

The developer form pre-fills its capability answers from these measurements, so a developer
adjusts a published figure instead of inventing one.

| File | Holds |
| --- | --- |
| `devices.csv` | 222 rows: 6 headsets scored against the hardware criteria |
| `platforms.csv` | 136 rows: 17 XR platforms scored against the ISO/IEC 25010 characteristics |
| `devices.example.csv`, `platforms.example.csv` | short stand-ins, so the tool runs with your own measurements |

The test suite reads only the `.example` files, so a clone scores the same on any machine.

## Where the numbers come from

Both files are extracted from a vendor-independent evaluation carried out as a master's thesis at
TH Rosenheim, using an extended application of ISO/IEC 25010. Scores are assessed on published
specifications, not on measurements taken for this tool. The full thesis is in `thesis.pdf`.

`platforms.csv` carries two columns that point back into it: `thesisTable` is the table the row
was read from, and `confidenceTier` is the evidence tier the thesis assigned to that platform.

```bibtex
@mastersthesis{haidar2026xr,
  author  = {Haidar, Faikar Zakky},
  title   = {In Depth Analysis and Evaluation of Extended Reality Technologies
             in Engineering Contexts: Applications, Hardware, and Market Trends},
  school  = {Technische Hochschule Rosenheim},
  type    = {Master's Thesis},
  address = {Rosenheim, Germany},
  year    = {2026},
  month   = jun
}
```

## Rights

The thesis and these measurements are Faikar Zakky Haidar's work and remain with him. The MIT
licence on this repository covers the code, not this folder. Cite the thesis above if you use the
scores.
