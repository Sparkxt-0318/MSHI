# biosensor_samples

This folder holds sample recordings from a laboratory soil biosensor study.
Each subfolder is one sample. It has the raw instrument exports (`.txt`) and
a `metadata.json` file.

The samples come from two runs:

- **Phase I (June 2025)** is published: S. Park, World Journal of Sensors
  Network Research, 2(4), 1-27 (2025),
  https://doi.org/10.63620/MKWJSNR.2025.1042. It covers untreated and
  autoclaved soil.
- **Phase II (December 2025)** is not published. It has one cell each for
  untreated, autoclaved and NaCl-amended soil.

The December 2025 traces belong to a manuscript in preparation. Please contact the author before reusing them.

## What the folder names mean

| Name | Soil treatment |
|---|---|
| `healthy` | Untreated soil |
| `unhealthy` | Autoclaved soil |
| `saline` | NaCl-amended soil: 10 mL of 0.1 M NaCl (0.5844 g in 100 mL of water) |

In each name, `p1` means Phase I and `p2` means Phase II.

## Samples

| Folder | Treatment | Date | Instrument | Techniques | Published | Status |
|---|---|---|---|---|---|---|
| `healthy_p1_trial4` | untreated | 2025-06-18 | CHI660E | CA, CV | Yes | Published |
| `healthy_p1_trial5` | untreated | 2025-06-19 | CHI660E | CA, CV | Yes | Published |
| `healthy_p2_trial7` | untreated | 2025-12-30 | CHI660E | CA, CV, OCP | No | Manuscript in preparation |
| `saline_p2_trial1` | NaCl-amended | 2025-12-24 | CHI660E | CA | No | Manuscript in preparation |
| `unhealthy_p1_trial7` | autoclaved | 2025-06-27 | CHI612E | CA, CV | Yes | Published |
| `unhealthy_p2_trial4` | autoclaved | 2025-12-31 | CHI612E | CA, CV, OCP | No | Excluded from the analysis (accidental run) |

Dates and instruments come from the header of each `ca.txt` file. Other
techniques for the same sample may have been recorded on a later day.

CA is chronoamperometry (`ca.txt`). CV is cyclic voltammetry (`cv.txt`).
OCP is open circuit potential (`ocp.txt`).

## Reference electrodes

The two workstations (CHI660E and CHI612E) used different reference
electrodes. Potentials recorded on one cannot be compared directly with
potentials recorded on the other.

## Classifier scores

The `mshi_score` values in `metadata.json` come from an exploratory
classifier trained on a small number of traces. It has not been tested on
independent soils. It scored NaCl-amended soil at 0.88 to 0.89, close to
untreated soil, so it does not detect salinity.
