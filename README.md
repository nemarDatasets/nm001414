[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001414-blue)](https://doi.org/10.82901/nemar.nm001414)

# Adults EEG Data (Salvia et al., 2026)

Adult EEG from the Cool and Hot Stroop study, acquired with a 256-channel EGI HydroCel net plus vertex reference (257 recorded EEG channels). The upstream Harvard Dataverse deposit is titled `"Adults EEG Data"` (`doi:10.7910/DVN/QU4WSD`, version `1.0`, `CC0-1.0`); because that title is short, the dataset name adds the author and year of the deposit. The companion paper is Salvia et al., 2026 (`doi:10.1016/j.ijpsycho.2026.113500`).

## Overview

Raw continuous 257-channel high-density scalp electroencephalography (`EEG`, 256-channel EGI HydroCel Geodesic Sensor Net `E1-E256` plus vertex reference `E257/Cz` at `1000.0 Hz`) from **29 typically developing young adults aged 18-21 years (mean 19.41 +/- 0.91 years, 16 female, 13 male)** across `0` session folders (`58` continuous recordings across `task-coolstroop` and `task-hotstroop`, totaling **`16.86` header-measured hours**), converted from EGI NetStation Simple Binary (`*.raw`) to IEEE float32 BIDS-EEG BrainVision (`*.vhdr`, `*.vmrk`, `*.eeg`, `DatasetType = "raw"`) from Harvard Dataverse deposit `"Adults EEG Data"` (`doi:10.7910/DVN/QU4WSD`, version `1.0`, `CC0-1.0`; Salvia et al., 2026, *International Journal of Psychophysiology*, `doi:10.1016/j.ijpsycho.2026.113500`).

## Experimental Design and Recording Details

- **Cohort and Companion Deposits**: Part of the three-cohort developmental inhibitory control ERP study deposited on Harvard Dataverse under `CC0-1.0`: Children aged 9-12 years (`doi:10.7910/DVN/VKSJIM`, 19 participants), Adolescents aged 13-15 years (`doi:10.7910/DVN/7RNARB`, 26 participants), and Young Adults aged 18-21 years (`doi:10.7910/DVN/QU4WSD`, 29 participants). All `29` participants in `doi:10.7910/DVN/QU4WSD` are right-handed native/fluent French speakers with normal or corrected-to-normal vision.
- **Tasks (`task-coolstroop` and `task-hotstroop`)**: In `task-coolstroop`, participants reported the ink color (red, yellow, green, blue) of congruent or incongruent color words while ignoring word meaning. In `task-hotstroop`, participants judged the emotional expression of faces while ignoring congruent or incongruent emotion words displayed beneath each face.
- **Hardware and Conversion**: Recorded continuously at `1000.0 Hz` via an Electrical Geodesics Inc. (`EGI`) `256-channel HydroCel Geodesic Sensor Net` and `Net Amps 300 1.0.1` DC amplifier with common vertex reference (`Cz`, channel `E257`, impedances `< 100 kOhm`, `50.0 Hz` mains, no software filters). Converted to BrainVision format via MNE-Python (`mne.io.read_raw_egi` -> `mne.export.export_raw`), stripping embedded NetStation acquisition dates for de-identification while decoding all digital trigger channels (`CoCV`, `CoIV`, `CoCF`, `CoIF`, `HoCV`, `HoIV`, `HoCF`, `HoIF`, `stm+`, `resp`, `fix+`, `fcv+`, `bgin`) into `*_events.tsv` (2,336 to 2,352 events per recording, documented in `events.json`).

## What Was Included and Omitted

- **Included**: All `58` raw EGI `.raw` recordings across all `29` upstream participants in `doi:10.7910/DVN/QU4WSD` (`v1.0`). Behavioral summary files shared on the companion OSF project are external to this EEG deposit.

## Ethics and Source Attribution

- **Upstream Dataset Citation**: Salvia, Emilie (2026). *Adults EEG Data* (version `1.0`). Harvard Dataverse. https://doi.org/10.7910/DVN/QU4WSD (`CC0-1.0`).
- **Companion Publication**: Salvia, E., Vidal, J., Aïte, A., Goubrievsky, A., Auvray, L., & Borst, G. (2026). The development of cool and hot inhibitory control from late childhood to young adulthood: An ERP study. *International Journal of Psychophysiology*, 113500. https://doi.org/10.1016/j.ijpsycho.2026.113500
- **Ethics**: "The study received approval from the Ethics Committee of the Paris Cité University (IRB#2018–64) and complied with the Declaration of Helsinki." (quoted from Salvia et al., 2026, `doi:10.1016/j.ijpsycho.2026.113500`). The paper covers three age cohorts; this deposit contains only the young adult cohort.

## Derivatives

- `derivatives/neuralreport/`: Automated quality-control summary (`report.html` self-contained inline SVG, `summary.json`, `dataset_description.json`, `README.md`; 0 external image assets) generated for the 58 EEG recordings.

## File Layout

- `sub-306/`..`sub-336/` excluding `sub-308` and `sub-320` (29 participants, `0` sessions): per-participant `eeg/` directories containing BrainVision recordings (`*_task-{coolstroop,hotstroop}_run-01_eeg.{vhdr,vmrk,eeg}`), `*_task-{coolstroop,hotstroop}_run-01_eeg.json`, `*_task-{coolstroop,hotstroop}_run-01_channels.tsv`, and `*_task-{coolstroop,hotstroop}_run-01_events.tsv` (58 recordings total, all `257` `EEG` channels at `1000.0 Hz`, `0` `*_scans.tsv` files). Note: `age` and `sex` are `n/a` in `participants.tsv` because the upstream Dataverse deposit provides only cohort-level summary statistics (mean 19.41 +/- 0.91 years, 16 female, 13 male in Salvia et al., 2026) and omits `sub-308` and `sub-320`.
- Root metadata: `dataset_description.json`, `participants.tsv`, `participants.json`, `events.json`, `CHANGES`, `LICENSE`, and `README.md`.
- `derivatives/neuralreport/`: automated quality-control summary (`report.html`, `summary.json`, `dataset_description.json`, `README.md`).
