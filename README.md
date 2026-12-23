# Bounds on the weak-field Hall effect in isotropic two-phase composites

**Dylan Taylor · Version 3 · 23 December 2026 · Preprint**

How strongly can a three-dimensional composite reverse the Hall effect when the amount of each material and the effective conductivity are prescribed? This paper derives a threshold for reversal, the sharp limiting gain and constructions that approach it in connected periodic cells. It also examines how much of the better conductor is needed when conductivity is free.

## Read the paper

- [Main paper](Hall_V3.pdf) — 31 pages. The main theorem is on page 1, the connected-cell proof starts on page 26 and the planar chain theorem is on page 30.
- [Paper with all six supplements](Hall_V3_With_Supplements.pdf) — 138 pages, with bookmarks for the proofs, designs and computational certificates.
- [Full source and verification archive](Hall_V3_Source_and_Checks.zip) — LaTeX sources, individual PDFs, figures, build script, numerical inputs, verification code and reference outputs.

The leading high-contrast result applies to the isotropic problem. The 10.01 lower bound on normalized loss in Supplement C applies specifically to ideal planar laminate chains. The optimal correction for general three-dimensional composites remains open.

## Replication data

The [data guide](Hall_V3_Data_README.txt) describes the variables, integer encodings and checks. The [certificate table](Hall_V3_Certificate_Boxes.csv) contains all 37,733 boxes used in the planar chain comparison. The [replication archive](Hall_V3_Data.tar.gz) includes the data, code, reference outputs and inputs for the printed-table checks.

## Reproduce the calculations

Unpack the full source archive. With CPython 3.12, run the following commands from its parent directory in a fresh virtual environment.

```sh
cd Hall_V3/verification
python3 -m pip install -r requirements.txt
python3 -B printed.py
python3 -B verify.py
```

The complete replay compares 93 program runs with their reference outputs. For the 10.01 certificate alone, use `python3 -B verify.py bound`. See the README files in the archive for the build instructions, environment and limits of the computational checks.

[SHA-256 checksums](SHA256SUMS.txt) cover the six downloadable files above. Each archive also has an internal manifest.

## Citation and terms

Dylan Taylor (2026). *Bounds on the weak-field Hall effect in isotropic two-phase composites*. Version 3, 23 December. [Permanent snapshot of the preprint files](https://github.com/DTaylor2027/weak-field-hall-bounds/tree/fa2d28ef8591a65bb3835c2a83790034a7059255).

The manuscript is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). No separate software license is specified. The author discloses AI assistance on page 31. The [earlier Version 2](https://airr.science/papers/ARR-2026-064D191JWT9D8TS1/versions/v2/) has a separate assessment.
