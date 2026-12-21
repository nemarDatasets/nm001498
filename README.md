[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001498-blue)](https://doi.org/10.82901/nemar.nm001498)

# Dynamic Assessment of Cerebral Hemodynamics in Depressive Patients Under Modified Electroconvulsive Therapy

## Overview

This BIDS dataset contains raw functional Near-Infrared Spectroscopy (fNIRS) recordings converted to BIDS-NIRS (SNIRF) from the public Figshare release (https://doi.org/10.6084/m9.figshare.24633114.v1), associated with Wu, Sun, Liu, and Zhang (2024), *Neuropsychiatric Disease and Treatment* 20:2553-2567 (https://doi.org/10.2147/ndt.s499134, PMC11668920).

- **Authors**: Wu, Qiao (repository creator); Wu, Sun, Liu, and Zhang (associated article)
- **License**: CC-BY-4.0 (see `LICENSE` and `dataset_description.json`)
- **Ethics**: Approved by the Ethics Committee of the Sichuan Mental Health Center; written informed consent was obtained from all participants.

## Study Design, Participants, Sessions, and Tasks

The study compared prefrontal cerebral hemodynamics between one patient with treatment-resistant Major Depressive Disorder (MDD) undergoing five sessions of right unilateral modified electroconvulsive therapy (MECT) and 26 right-handed Mandarin-speaking healthy male controls:

- **Participants (`participants.tsv`, 27 total)**:
  - `sub-01` through `sub-22` (`group = "Join the group"`, 22 healthy controls): healthy control participants included in the published analysis (mean age 26.55 ± 2.44 years).
  - `sub-23` through `sub-26` (`group = "Not in the group"`, 4 healthy controls): healthy control participants excluded from the paper's subsequent analysis due to suboptimal data quality, retained here as released on Figshare.
  - `sub-MDD01` (`group = "MDD"`, 1 patient): one patient with MDD recorded under five MECT sessions.
- **Sessions (6 longitudinal sessions, present only for `sub-MDD01`)**:
  - `ses-Pre`: baseline assessment prior to MECT.
  - `ses-First`, `ses-Second`, `ses-Third`, `ses-Fourth`, `ses-Last`: follow-up assessments conducted 8-24 hours after the 1st, 2nd, 3rd, 4th, and 5th (final) MECT treatments, respectively (with a 1-day rest interval between treatments).
- **Tasks and recording coverage (38 recordings total)**:
  - `task-vft` (32 recordings): Chinese phonological Verbal Fluency Task (VFT). Recorded once for each healthy control (`sub-01` to `sub-26`, 26 recordings, no session level) and in all 6 sessions for `sub-MDD01` (6 recordings).
  - `task-rest` (6 recordings): 5-minute eyes-closed resting-state recording collected exclusively from `sub-MDD01` in each of the 6 sessions (`ses-Pre`, `ses-First`, `ses-Second`, `ses-Third`, `ses-Fourth`, `ses-Last`), immediately preceding the VFT.

## Dataset Summary (Verified from BIDS Files)

- **Participants**: 27 (`sub-01`..`sub-26` and `sub-MDD01`)
- **Sessions**: 6 (`ses-Pre`, `ses-First`, `ses-Second`, `ses-Third`, `ses-Fourth`, `ses-Last` under `sub-MDD01`)
- **Recordings**: 38 SNIRF files (32 `task-vft`, 6 `task-rest`)
- **Modalities / Data Types**: NIRS (fNIRS)
- **File Formats**: SNIRF (`.snirf`)
- **Equipment**: Wuhan Znion Medical Technology BS-3000 53-channel fNIRS system (16 sources, 16 detectors, 690 nm and 830 nm wavelengths, 3 cm source-detector spacing over prefrontal cortex relative to Fpz)
- **Channel Counts**: 106 (53 source-detector channels x 2 wavelengths)
- **Sampling Rate**: 20.0 Hz

## File Organization

- `dataset_description.json`, `participants.tsv`, `participants.json`, `CHANGES`, `LICENSE`, `README.md`
- `task-rest_events.json`, `task-vft_events.json`: root event column descriptions
- `sub-01/`..`sub-26/nirs/`: single-session `task-vft` SNIRF recordings and BIDS sidecars for the 26 healthy controls
- `sub-MDD01/ses-{Pre,First,Second,Third,Fourth,Last}/nirs/`: 6 longitudinal sessions for the MDD patient, each containing `task-rest` and `task-vft` SNIRF recordings and sidecars
- `derivatives/`: NeuralReport QC outputs shipped with this release
