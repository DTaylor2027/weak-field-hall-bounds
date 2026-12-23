Replication data for "Bounds on the weak-field Hall effect in isotropic
two-phase composites"
Dylan Taylor | Manuscript Version 3 | 23 December 2026

PURPOSE

This dataset contains mathematical inputs, computed results and verification
code for weak-field Hall reversal in two-phase composites. It includes finite
laminate designs, exact rational and symbolic calculations, numerical bounds,
stationary-system checks and geometric certificates. All quantities in the
certificate table are dimensionless. These are computational research data.
There are no experimental observations or human subjects.

FILES

Hall_V3_Certificate_Boxes.csv gives all 37,733 closed boxes in Supplement C,
pp. 9-10, as a lossless integer table. The data dictionary is below.

Hall_V3_Data.tar.gz contains a directory called Hall_V3_Data. It includes
this README and the same CSV for offline use. The verification/ directory
preserves the inputs, reference transcripts, checks and checksum inventory
from the Version 3 paper. The source/ directory contains three TeX inputs
used to match printed numerical values to the calculations. The full paper
and its supplements are separate from this dataset.

Main groups in verification/

  S        Rates of approach, finite designs and restricted optima
  M        Material budgets, field tests and large stationary systems
  L        Contrast limits for free fractions and large Hall ratios
  F        Cap margins, figure values and envelope calculations
  D        Finite material bounds and fixed planar chains
  C        Variable planar chains, fields and path estimates
  C/bound  The 10.01 comparison and the sharpness example for 13

See verification/README.md for the 93 program runs and their transcripts.
The bound group is distinct from the earlier 9.89 regression test in C.

DATA DICTIONARY

The CSV uses ASCII, commas and one header line. Each row is a certificate
record. All 17 columns are signed integers. There are no missing values.

  case_id           1, 2 or 3, corresponding to cases I, II and III.
  box_id            One-based row within the case, in original binary order.
  lo1, lo2, lo3     Lower coordinates multiplied by 16,384.
  hi1, hi2, hi3     Upper coordinates multiplied by 16,384.
  mode              Bits for reflections and vector construction.
  u1 through u8     Raw vector parameters in their original order.

The pair (case_id, box_id) is unique. Divide each coordinate by 16,384
to recover the exact endpoint. In case I the coordinates are (b, b0, c).
In case II they are (b, y, c). Case III uses (b, y) and its third pair of
endpoints is zero padding. With R = 41/8, the boxes tile the following
closed regions, with overlaps allowed only on boundaries.

  I     [-R,R] x [0,R] x [-R,R]              35,551 boxes
  II    [3/64,R] x [-1/2,5/32] x [-R,R]       2,169 boxes
  III   [1/4,R] x [5/32,R]                        13 boxes

The mode bits with values 1, 2 and 4 select the successive reflections
in case I. In case II only the second point is eligible, selected by the
bit with value 1. Case III has no reflections. If the bit with value 16
is set, put t = u1 / 2^20 and s = u2. The unit vector
s * (1-t^2, 2*t) / (1+t^2) is transported by these reflections. Otherwise,
divide successive pairs of u values by 2^20 for independent support vectors.
All unused parameters are zero. The unit vector mode covers 4,112 boxes
and the independent mode covers 33,621 boxes.

For a binary reconstruction, group by case_id and sort by box_id. Store the
six unscaled lower and upper coordinates as binary64, then mode and u1 to u8
as signed 32-bit integers, all little-endian (Python struct format <6d9i).
Each record occupies 84 bytes. This conversion has been checked against
all three original files in verification/C/bound/certificate/.

INTERPRETATION

At both 96 and 160 fractional bits the certified score is at least
10.01000016. In the independent mode the squared norm is at least
4.00000023. These bounds, rounded down, satisfy the two tests in
Supplement C. They support the limiting lower bound of 10.01 for ideal
planar chains after the Hall-ratio correction. Application of that bound
requires the analytical reduction in the paper. The result does not assert
a bound of 10.01 at every finite contrast or for every composite geometry.
See verification/C/bound/README.md for the full method and results by case.

REPRODUCTION

Unpack the archive and check it from its top-level directory.

  tar -xzf Hall_V3_Data.tar.gz
  cd Hall_V3_Data
  shasum -a 256 -c SHA256SUMS.txt

On Linux, sha256sum -c SHA256SUMS.txt is an alternative. The reference
environment uses CPython 3.12.16, SymPy 1.14.0 and mpmath 1.3.0. With
Python 3.12 and assertions enabled, the first three checks below use the
standard library only. They check file integrity, selected printed inputs
and the finite geometric certificate, respectively.

  cd verification
  python3.12 -B verify.py inputs
  python3.12 -B printed.py
  python3.12 -B verify.py bound

For all 93 runs, still in verification/, use a separate environment.
Keep any new files outside verification/ to preserve its exact manifest.

  python3.12 -m venv ../hall-env
  . ../hall-env/bin/activate
  python -m pip install -r requirements.txt
  python -B verify.py

The replay compares each program's output with its supplied transcript.
The final success line reports 93 matching program runs. The code does
not require a TeX installation or network access after dependency setup.
