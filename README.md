[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001516-blue)](https://doi.org/10.82901/nemar.nm001516)

# Frontal Cortex Activation During Golf Putting Under Psychological Pressure: fNIRS Dataset

This is a derivative dataset. It holds processed, epoched frontal-cortex fNIRS signals (Oxy-Hb and Deoxy-Hb) from 17 participants who putted golf balls in a practice session and in a competition session with prize money. There are 170 recordings in SNIRF format, 2.1266 hours in total, with 112 channels each (56 measurement channels x 2 hemoglobin types) sampled at 10 Hz.

The archive `Golf_Putting_Experiment.zip` contains 17 data arrays and 17 matching MATLAB header files. All 17 pairs contributed to this conversion. The source release has no continuous or optical (raw) recordings, so all signals here are processed. They are in the `sub-*/nirs/` folders at the top level.

## Source

- Record: https://zenodo.org/records/17499032 (version 1, DOI 10.5281/zenodo.17499032), licence CC-BY-4.0
- Creators: Ryosuke Hiyama, Norito Nakata, Ren Inoue, Takahiro Manai, Tatsuo Hirata, Hiroki Sato
- Paper: Hiyama et al. (2026), An Exploratory Study of Prefrontal Cortex Activation Related to Golf Putting Performance Under Psychological Pressure: A Functional Near-infrared Spectroscopy Approach, bioRxiv preprint, https://doi.org/10.64898/2026.07.13.737385

Please cite both the record and the paper.

## Layout

- `sub-*/nirs/`: the processed recordings, one `nirs/` folder per subject. The root `dataset_description.json` declares the dataset a derivative (`DatasetType` "derivative").
- `derivatives/neuralreport/`: automated signal quality report on the same 170 recordings.

## Processing done by the original authors

The signals were processed in POTATo 3.8.51 before release:

1. Optical signals converted to hemoglobin signals with the modified Beer-Lambert law.
2. Third-order Butterworth band-pass filter, 0.01-0.1 Hz.
3. Separation of superficial and deep signals for channels 1–34 (Funane et al. 2014). The converted signals are the Oxy-Hb and Deoxy-Hb arrays, not the separate deep and shallow estimates.
4. Segmentation into nominal 45 s epochs, starting 2 s before the focus period.
5. Subtraction of the 2 s pre-focus baseline.

Acquisition and deposited sampling rates are both 10 Hz. The 170 SNIRF files contain 76,557 time points in total. Individual epochs range from 429 to 462 samples (42.9–46.2 s). In 23 fifth trials the conversion omitted 3 to 23 trailing samples that were NaN across all retained channels. All retained values match the source arrays. The measurement date and time fields contain fixed privacy placeholders.

## Participants

The paper reports twenty male right-handed students (mean age 21.3 +/- 1.3 years) inexperienced in golf. POTATo preprocessing failed for three participants. The archive contains data for the remaining 17, consistent with the exclusions in the first MATLAB script. The participant table lists only `participant_id`.

## Tasks, runs and events

- `task-puttingpractice`: practice session. `task-puttingcompetition`: competition session.
- Each session has 5 putting trials. `run-1` to `run-5` is the trial number, and each run is one separate epoch. The time between epochs is not in the release.
- Each run has one event, `focus`: the focus period devoted to putting. It starts 2.0 s into the epoch. The protocol specifies 10 s. In 169 trials the interval between the two source markers ranges from 9.4 to 11.1 s. One practice trial has three markers, so its duration is `n/a`.

## Recordings

- Device: NeU WOT-HS, wavelengths 730 and 850 nm. The authors used the 10–20 system with channel 18 at the center.
- Channels 1-34 have a source-detector distance of 30 mm; channels 35-56 are short-distance channels (21.2 mm).
- Values are in mM.mm (concentration x path length).
- The released matrices lack physical optode coordinates and pairing information. The 56 source and 56 detector indices in the SNIRF files represent channel labels, not counts of independent physical optodes. Coordinates are unavailable.
- These short-distance channels are zero in every sample, as released: sub-04 channels 39, 40, 43, 44; sub-17 channels 37, 38, 45, 46; sub-20 channels 51, 52.

## Not converted

These parts of the source release stay available from the Zenodo record:

- Total-Hb (the sum of Oxy-Hb and Deoxy-Hb).
- The separated deep and shallow components of channels 1-34.
- The putting error table (one XLSX file) and four MATLAB analysis scripts.

## Ethics

Hiyama et al. report the following in the preprint cited above.

> The Ethics Committee of Shibaura Institute of Technology approved the study protocol (Application No. 19-008, Toyosu Academic Affairs Division Document No. 19128), and all participants provided written informed consent prior to their participation.

## Signal quality

During full-dataset QC, 200 flat/zero channels across 30 recordings (`sub-04`, `sub-17`, and `sub-20`, `task-puttingcompetition` and `task-puttingpractice` runs 1-5) were marked `status="bad"` with `status_description="Flat/zero signal detected during full-dataset QC"` in their corresponding `*_channels.tsv` files.

A later measurement of all 170 recordings found channel records that are not zero but nearly without signal: their standard deviation is below 2% of the median of the nonzero channels in the same recording. Twelve of them are now also marked `bad`: `S17_D17` (hbo and hbr) in `sub-08`, `task-puttingpractice` runs 1 and 2, and `S46_D46` (hbo and hbr) in `sub-16`, `task-puttingcompetition` runs 2 to 5. One more meets the same limit and is still marked `good`: `S46_D46` hbo in `sub-08`, `task-puttingcompetition` run 4.
