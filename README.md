# Who is in control? Shared autonomy in upper-limb prostheses (BMEN 519)

A per-decision framework for shared autonomy in myoelectric prostheses, tested in simulation on real EMG from
NinaPro DB3. Decoders are trained per subject on repetitions 1, 3, 4, 6 and tested on held-out repetitions 2 and 5;
simulated grasp trials are built from the held-out EMG windows. Control conditions (Oracle, L0 User-only, L1 Advised,
L2 Shared, L3 Automation-directed, Adaptive v1/v2, Static 50/50 blend, Autonomy-only) are compared on team utility
`Uteam = P_success - 2.5 x P_harm` across injected decoder-error levels, object-cue reliability and harm-penalty settings.

## Repository contents

| Path | What it is |
|---|---|
| `Shared_Autonomy_BMEN519.ipynb` | The whole project in one Google Colab notebook: simulation, the three experiments, every table and figure |
| `Results_V2/` | Main experiment (reliable simulated user, force guard on, Adaptive v2 included) |
| `Results_V2_weakuser/` | Weaker simulated user (P_BIAS = 0.5, P_OVERRIDE = 0.4) |
| `Results_A2_V2/` | Framework as specified (force-safety clamp only for framework policies) |
| `report_outputs/tables/` | Report tables T00-T14 (CSV) |
| `report_outputs/figures/` | Report figures F1-F11 (PNG, 300 dpi) |
| `report_outputs/slide_figures/` | Presentation figures |

## How to reproduce

1. Download NinaPro DB3 (Exercise 2 files, named like `S1_E2_A1.mat`) from the NinaPro website and put them in a
   Google Drive folder. The data are **not** included in this repository.
2. Open `Shared_Autonomy_BMEN519.ipynb` in Google Colab: in Colab choose **File -> Open notebook -> GitHub** and paste
   this repository's address.
3. In **Step 0 - Settings**, set `PROJECT_DIR` and `NINAPRO_DIR` to your Drive folders.
4. **Runtime -> Run all.** Results are written to `PROJECT_DIR/Report Code/` in the same folder layout as this repository.

All randomness is seeded (`SEED = 42`), so a rerun gives the same numbers.

## Requirements

Everything is preinstalled in Google Colab: numpy, scipy, pandas, scikit-learn, matplotlib.
