# Dynamic Assessment of Cerebral Hemodynamics in Depressive Patients Under Modified Electroconvulsive Therapy

## Overview

This BIDS dataset contains raw functional Near-Infrared Spectroscopy (fNIRS) recordings converted to BIDS-NIRS (SNIRF) from the public Figshare release (https://doi.org/10.6084/m9.figshare.24633114.v1), associated with Wu, Sun, Liu, and Zhang (2024), *Neuropsychiatric Disease and Treatment* 20:2553-2567 (https://doi.org/10.2147/ndt.s499134, PMC11668920).

- **Authors**: Wu, Qiao (repository creator); Wu, Sun, Liu, and Zhang (associated article)
- **License**: CC-BY-4.0 (see  and )
- **Ethics**: Approved by the Ethics Committee of the Sichuan Mental Health Center; written informed consent was obtained from all participants.

## Study Design, Participants, Sessions, and Tasks

The study compared prefrontal cerebral hemodynamics between 1 male patient with treatment-resistant Major Depressive Disorder (MDD) undergoing five sessions of right unilateral modified electroconvulsive therapy (MECT) and 26 age- and sex-matched right-handed Mandarin-speaking healthy male controls:

- **Participants (, 27 total)**:
  -  through  (, 22 healthy controls): healthy control participants included in the published analysis (mean age 26.55 ± 2.44 years).
  -  through  (, 4 healthy controls): healthy control participants excluded from the paper's subsequent analysis due to suboptimal data quality, retained here as released on Figshare.
  -  (, 1 patient): the 24-year-old male MDD patient who underwent five MECT sessions.
- **Sessions (6 longitudinal sessions, present only for )**:
  - : baseline assessment prior to MECT.
  - , , , , : follow-up assessments conducted 8-24 hours after the 1st, 2nd, 3rd, 4th, and 5th (final) MECT treatments, respectively (with a 1-day rest interval between treatments).
- **Tasks and recording coverage (38 recordings total)**:
  -  (32 recordings): Chinese phonological Verbal Fluency Task (VFT). Recorded once for each healthy control ( to , 26 recordings, no session level) and in all 6 sessions for  (6 recordings).
  -  (6 recordings): 5-minute eyes-closed resting-state recording collected exclusively from  in each of the 6 sessions (, , , , , ), immediately preceding the VFT.

## Dataset Summary (Verified from BIDS Files)

- **Participants**: 27 (.. and )
- **Sessions**: 6 (, , , , ,  under )
- **Recordings**: 38 SNIRF files (32 , 6 )
- **Modalities / Data Types**: NIRS (fNIRS)
- **File Formats**: SNIRF ()
- **Equipment**: Wuhan Znion Medical Technology BS-3000 53-channel fNIRS system (16 sources, 16 detectors, 690 nm and 830 nm wavelengths, 3 cm source-detector spacing over prefrontal cortex relative to Fpz)
- **Channel Counts**: 106 (53 source-detector channels x 2 wavelengths)
- **Sampling Rate**: 20.0 Hz

## File Organization

- , , , , , 
- , : root event column descriptions
- ..: single-session  SNIRF recordings and BIDS sidecars for the 26 healthy controls
- : 6 longitudinal sessions for the MDD patient, each containing  and  SNIRF recordings and sidecars
- : NeuralReport QC outputs shipped with this release
