[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001040-blue)](https://doi.org/10.82901/nemar.nm001040)

# longCOVID-fNIRS-dataset (Morales-Cervantes et al., 2025)

## What this dataset is

Functional near-infrared spectroscopy (fNIRS) hemoglobin concentration recordings from 37 participants — 28 healthy controls (`sub-CTL001` through `sub-CTL028`) and 9 post-COVID-19 / long-COVID participants (`sub-LC001` through `sub-LC009`) — released on Zenodo (`doi:10.5281/zenodo.16429865`) with Morales-Cervantes et al. (2025, *Machine Learning and Knowledge Extraction* 7(4):129, doi:10.3390/make7040129).

Each participant has 2 short continuous recordings (`run-01`, `run-02`; 27.01-27.04 s each) storing 66 channels (22 oxygenated hemoglobin `HbO` [`NIRSCWHBO`], 22 deoxygenated hemoglobin `HbR` [`NIRSCWHBR`], and 22 total hemoglobin `HbT` channels [`S*_D* hbt`, typed as `MISC` in `*_channels.tsv` because BIDS-NIRS standard channel types cover `NIRSCWHBO` and `NIRSCWHBR` only]; 10 sources, 8 detectors) together with condition markers (`cond_2`, `cond_3`) in `*_events.tsv`.

## Source and license

- Source record: https://zenodo.org/records/16429865 (`doi:10.5281/zenodo.16429865`)
- License on the source record: CC-BY-4.0 (Creative Commons Attribution 4.0 International)
- Primary publication: Morales-Cervantes A, Herrera V, Zamora-Mendoza BN, Flores-Ramírez R, López-Cano AA, Guevara E. *Exploring New Horizons: fNIRS and Machine Learning in Understanding PostCOVID-19.* Machine Learning and Knowledge Extraction (2025), 7(4):129, https://doi.org/10.3390/make7040129

## Contents

- Participants: 37 (28 controls `sub-CTL*`, 9 long-COVID `sub-LC*`; `participants.tsv` lists `participant_id`).
- Recordings: 74 SNIRF recordings (`nirs/`, 2 runs per participant, `task-nirs`), totaling 0.556 h (27.01-27.04 s per recording).
- Sampling rates: 25.0 Hz, 50.0 Hz, and 76.92 Hz (76.9231 Hz) across recordings (preserved as stored in the source files).
- Channels and optodes: 66 channels per recording across all 74 recordings — 22 `HbO` (`NIRSCWHBO`, `S*_D* hbo`), 22 `HbR` (`NIRSCWHBR`, `S*_D* hbr`), and 22 total hemoglobin `HbT` (`MISC`, `S*_D* hbt`) channels, all in molar units (`M`); 10 sources `S1`-`S10`, 8 detectors `D1`-`D8`; `wavelength_nominal` = `n/a`.
- Events: 74 `*_events.tsv` files with stimulus/condition markers (`cond_2`, `cond_3`).

## Directory layout

```
.
├── README
├── CHANGES
├── LICENSE
├── dataset_description.json
├── participants.tsv
├── derivatives/
│   └── neuralreport/          # NeuralReport QC (README.md, summary.json, report.html, dataset_description.json)
├── sub-CTL001/ ... sub-CTL028/   # 28 healthy controls
├── sub-LC001/ ... sub-LC009/     # 9 long-COVID participants
│   └── nirs/
│       ├── sub-<ID>_coordsystem.json
│       ├── sub-<ID>_optodes.tsv
│       ├── sub-<ID>_task-nirs_run-01_nirs.snirf
│       ├── sub-<ID>_task-nirs_run-01_nirs.json
│       ├── sub-<ID>_task-nirs_run-01_channels.tsv
│       ├── sub-<ID>_task-nirs_run-01_events.tsv
│       ├── sub-<ID>_task-nirs_run-01_events.json
│       └── (the same five run-02 files)
```

Each `sub-<ID>/nirs/` folder holds two runs (`run-01`, `run-02`), so there are 74 `.snirf` recordings in total.

## Conversion

The fNIRS recordings from Zenodo record 16429865 (`doi:10.5281/zenodo.16429865`) were converted into BIDS-NIRS SNIRF format (`sub-*/nirs/`) without additional filtering, resampling, or modifying the source hemoglobin/auxiliary arrays. Condition triggers from the source files were exported to `*_events.tsv`.

## Known limitations

- Signal representation: the source Zenodo release provides preprocessed hemoglobin concentration time series (22 `HbO` [`NIRSCWHBO`], 22 `HbR` [`NIRSCWHBR`], and 22 `HbT` total hemoglobin channels stored as `S*_D* hbt` with BIDS type `MISC`) rather than raw optical intensities (`wavelengths=[]`); `DatasetType` is kept as `raw` for BIDS-NIRS compatibility with the original deposit.
- Optode coordinates in `*_optodes.tsv` are `n/a` (`NIRSCoordinateSystem`: `Other`, `NIRSCoordinateUnits`: `n/a`) because the source files do not store 3-D optode positions.
- Acquisition device manufacturer/model metadata and per-participant demographics are not stored in the BIDS sidecars or `participants.tsv` (cohort details are in doi:10.3390/make7040129).

## Ethics

> The study was conducted in accordance with the Declaration of Helsinki, and approved by the State Research Ethics Committee in Health of San Luis Potosí, Mexico (protocol code SLP/08-2020 and date of approval: 4 July 2022).

Source: `morales-cervantes/longCOVID-fNIRS-dataset` repository README and Morales-Cervantes et al. (2025), *Machine Learning and Knowledge Extraction* 7(4):129, https://doi.org/10.3390/make7040129.

## Citation and contact

Antony Morales-Cervantes, Victor Herrera, Blanca Noemí Zamora-Mendoza, Rogelio Flores-Ramírez, Aaron A. López-Cano, Edgar Guevara. "longCOVID-fNIRS-dataset". Zenodo, https://zenodo.org/records/16429865 (`doi:10.5281/zenodo.16429865`), and *Machine Learning and Knowledge Extraction* (2025), https://doi.org/10.3390/make7040129.

## At a glance

- 37 participant(s) (28 controls, 9 long-COVID); 74 SNIRF recording(s); 66 channels per recording (22 `HbO` [`NIRSCWHBO`], 22 `HbR` [`NIRSCWHBR`], and 22 `HbT` total hemoglobin [`MISC`, `hbt`]; 10 sources, 8 detectors) at 25.0 Hz, 50.0 Hz, and 76.92 Hz (76.9231 Hz); 0.556 h total; task: nirs (see Conversion above for how the files were produced).

## Licence and ethics status

- Licence recorded for this deposit: CC-BY-4.0 (matching the open licence stated by the source record).
- Ethics approvals recorded in dataset_description.json: The study was conducted in accordance with the Declaration of Helsinki, and approved by the State Research Ethics Committee in Health of San Luis Potosí, Mexico (protocol code SLP/08-2020 and date of approval: 4 July 2022).
