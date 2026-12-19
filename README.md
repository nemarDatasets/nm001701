[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001701-blue)](https://doi.org/10.82901/nemar.nm001701)

# Modality-specific predictive templates in pre-stimulus EEG activity

## What this dataset is

BIDS (raw) EEG dataset: Modality-specific predictive templates in pre-stimulus EEG activity (**calibration-only subset**). This deposit contains 41 participant(s); 205 EEG recording(s); task(s): `calib` (5 calibration runs, `run-0` through `run-4`, per participant; 21.2 h of data in total, measured from the file headers). Source record: https://zenodo.org/records/19595833 (`10.5281/zenodo.19595833`).

**Scope of this release:** This release is a **calibration-only subset** of Zenodo record `10.5281/zenodo.19595833`. It includes only the calibration-phase (`calib`) BrainVision EEG recordings and excludes the main experimental phase (`test`, 174 upstream BrainVision recordings).

Upstream archive description (Zenodo `10.5281/zenodo.19595833`): raw EEG recordings collected during a perceptual decision-making task involving anticipatory cues for auditory and visual stimuli (BrainVision format: `.eeg`, `.vhdr`, `.vmrk`; 1000 Hz sampling rate; 32 channels, standard 10–20 layout; reference FCz). In the upstream Zenodo archive, each participant's folder contains two phases—`calibXXXX` (calibration phase) and `testXXXX` (main experimental phase). Only the `calib` phase recordings are converted in this deposit; the `test` phase recordings remain available from the upstream Zenodo record.


## Citation and contact

Hoxha, Isabelle, Chevallier, Sylvain, Delorme, Arnaud, Amorim, Michel-Ange. "Modality-specific predictive templates in pre-stimulus EEG activity". https://zenodo.org/records/19595833. This deposit is a signal-identical BIDS conversion of the calibration-phase subset of that release.

## Source
Upstream record: Modality-specific predictive templates in pre-stimulus EEG activity, https://doi.org/10.5281/zenodo.19595833 (CC-BY-4.0), retrieved 2026-12-06.
Associated publication: https://doi.org/10.1016/j.neuropsychologia.2026.109486
Participant count: the upstream record's description states no participant count (its other files or its paper may); the 41 subject labels come from the upstream file and folder names, and no mapping of labels to participants was added or inferred.

## What was converted
- Only the calibration-phase (`calib`) BrainVision EEG recordings from the upstream Zenodo record (`10.5281/zenodo.19595833`): 205 recordings across 41 subject labels (5 `task-calib` runs, `run-0` through `run-4`, per participant), one BIDS recording per upstream calibration file. Subject, task, and run labels come from the upstream file and folder names.
- BrainVision files (header, marker and data file) are copied apart from file renaming and the references between the three files; the markers are also listed in `events.tsv`.

## What was left out
- Main experimental phase (`test`) recordings: 174 upstream BrainVision recording files from the main experimental phase (labelled `test` in `10.5281/zenodo.19595833`) were not converted and are excluded from this calibration-only release. Users needing the main experimental phase should obtain those files from the upstream Zenodo record (https://doi.org/10.5281/zenodo.19595833).
- Non-recording files of the upstream record are not part of this deposit: everything in the 1 upstream archive other than the converted calibration recording files. See the upstream record above for those files. No per-subject demographics were added: `participants.tsv` lists the subject labels only.

## Conversion

Packaged as BIDS EEG (`DatasetType`: `raw`) with BIDS sidecars without altering the underlying signal values. Sidecar sampling frequency: 1000.0 Hz.

## Licence and ethics status (2026-12-06)

- Licence recorded for this deposit: CC-BY-4.0 (matching the open licence stated by the source record).
- Ethics approvals recorded in dataset_description.json: The experiment was approved by the Comité d'Ethique de la Recherche Paris-Saclay, under the application number 321. (elsevier_xml:10.1016/j.neuropsychologia.2026.109486).

## At a glance

- 41 participant(s); 205 EEG recording(s) (calibration-only subset; main experimental `test` phase excluded); task(s): calib (runs 0–4 per participant); device (sidecar): Brain Products; sampling 1000.0 Hz (conversion is signal-identical; details in Conversion above).

## Calibration Inventory

The pinned Zenodo archive contains 42 source folders (210 calibration headers across suffixes `0000`–`0004`). This BIDS conversion includes 205 calibration-phase recordings across 41 participant labels; 1 source folder was omitted during conversion.
