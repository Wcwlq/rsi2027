# Research Manuscripts — Weihan CAO (RSI 2027)

Two research papers written during high school, both submitted to the
S.-T. Yau High School Science Award (2026). Each was carried out
independently; supervision and data support are stated in the papers.

---

## 1. MCL-Net — Localization of PVC Ablation Targets from Multi-Lead ECG

**File:** `MCL-Net_Localization of Ablation Targets....pdf`
**Field:** Computer science / machine learning, applied to clinical electrophysiology
**Competition:** S.-T. Yau High School Science Award (Computer Science), 2026
**Award:** First Prize, National Final; Honorable Mention, Global Final (top ten)

**Question.** Catheter ablation for premature ventricular contractions (PVCs)
depends on knowing where the beat originates, which today requires invasive
intracardiac mapping. Can a standard 12-lead surface ECG predict that target
before the procedure?

**Method.** A multi-task network of 38,300 parameters with three components:
18 handcrafted clinical ECG features, a cross-lead attention module that treats
the twelve leads as nodes of a graph, and two heads sharing one trunk — a
7-class anatomical region classifier and a 3-D coordinate regressor.

**Data.** 273 de-identified 12-lead ECG recordings from a tertiary hospital,
released under an ethics approval applied for by the author.

**Results.** Over ten independent stratified splits (191/59/23, seeds 100–109):
region accuracy 91.74 ± 4.10%, weighted F1 90.78 ± 4.81, mean Euclidean distance
error 0.3074 ± 0.0365 normalized (about 12 mm on the heart). Ablations remove
the attention module (−20 points) and the handcrafted branch (−32 points in the
tuned configuration).

**Note.** The clinical data are not included in this repository, as they are
patient records held under hospital ethics approval.

---

## 2. Explicit Modeling of Three-Body Cooperativity in Cyclic Water Trimer

**File:** `Explicit Modeling of Three Body Cooperativity....pdf`
**Field:** Computational chemistry / machine learning
**Competition:** S.-T. Yau High School Science Award (Chemistry), 2026

**Question.** Most force fields and many machine-learned potentials assume
pairwise additivity, so three-body cooperative effects are absorbed into
effective pair parameters. Can a model represent the three-body term
explicitly, and can it be checked for physical consistency rather than only
for fitting error?

**Method.** HMBb, a benchmark of 3,000 counterpoise-corrected DFT conformers of
the cyclic water trimer, plus EHNN, an equivariant hypergraph network in which
each hydrogen-bonded triple is a hyperedge. Three components carry the physics:
hyperedge encoding of three-body cooperativity, a six-dimensional orientation
encoding of hydrogen-bond directionality, and gated fusion of distance- and
orientation-dependent channels.

**Results.** Five-fold ensemble MAE 0.0134 kcal/mol, R² 0.9672 on the cooperative
energy. Pairwise and distance-only baselines sit near R² ≈ 0.06, and doubling
their parameters does not help. Sensitivity analysis identifies the O–H
alignment angle as the dominant orientation variable.

**Status.** Ongoing — the next stage extends the benchmark to larger clusters
and replaces the handcrafted orientation features with a strictly E(3)-equivariant
architecture.

---

## Tools

Python (PyTorch, NumPy, pandas, scikit-learn), Psi4 for DFT single points,
LaTeX for typesetting. All computation was done on a personal laptop.

## Contact

Weihan CAO — The Experimental High School Attached to Beijing Normal University
