[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001270-blue)](https://doi.org/10.82901/nemar.nm001270)

# tFUS-EEG-BCI mVEP Speller Dataset for "Transcranial Focused Ultrasound to V5 Enhances Human Visual Motion Brain-Computer Interface by Modulating Feature-Based Attention"

## What this dataset is

BIDS (raw) EEG dataset: tFUS-EEG-BCI mVEP Speller Dataset for "Transcranial Focused Ultrasound to V5 Enhances Human Visual Motion Brain-Computer Interface by Modulating Feature-Based Attention". This deposit contains 25 participant(s); 88 EEG recording(s); task(s): decoupledshamtesting, nonmodulatedtesting, tfusgctesting, tfusgptesting. Source record: https://figshare.com/articles/dataset/tFUS-EEG-BCI_mVEP_Speller_Dataset_for_Transcranial_Focused_Ultrasound_to_V5_Enhances_Human_Visual_Motion_Brain-Computer_Interface_by_Modulating_Feature-Based_Attention_/25583334/1.
This EEG Brain Computer Interface (BCI) dataset was collected as part of the study titled: “Transcranial Focused Ultrasound to V5 Enhances Human Visual Motion Brain-Computer Interface by Modulating Feature-Based Attention”. If you use a part of this dataset in your work, please cite the following publication:J. Kosnoff, K. Yu, C. Liu, and B. He, “Transcranial Focused Ultrasound to V5 Enhances Human Visual Motion Brain-Computer Interface by Modulating Feature-Based Attention.” bioRxiv, p. 2023.09.04.556252, Sep. 5, 2023. doi: 10.1101/2023.09.04.556252.In the shared dataset, the README file includes the essential data structure and event labels for reading the EEG data collected from 25 healthy human subjects in our study. The file "BCI Outcomes" includes the behavior readout associated with specific experiment conditions in this visual motion based BCI task implemented by those human subjects. The associated code and software to read the EEG data can be accessed through GitHub at https://github.com/bfinl/tFUS-mVEPBCI-Analysis. This work was supported by NIH grants R01NS124564 (PI: B.H.), R01AT009263 (PI: B.H.), U18EB029354 (PI: B.H.), T32EB029365 (J.K.), RF1NS131069 (PI: B.H.), R01NS096761 (PI: B.H.), R01NS127849 (PI: B.H.), and National Science Foundation Graduate Research Fellowship Program grant DGE2140739 (J.K.).

This BIDS dataset contains 88 recordings (88 BrainVision) from 25 subject labels, 8.2 h of data in total (measured from the file headers).


## Citation and contact

Joshua Kosnoff, Kai Yu, Bin He. "tFUS-EEG-BCI mVEP Speller Dataset for "Transcranial Focused Ultrasound to V5 Enhances Human Visual Motion Brain-Computer Interface by Modulating Feature-Based Attention"". https://figshare.com/articles/dataset/tFUS-EEG-BCI_mVEP_Speller_Dataset_for_Transcranial_Focused_Ultrasound_to_V5_Enhances_Human_Visual_Motion_Brain-Computer_Interface_by_Modulating_Feature-Based_Attention_/25583334/1. This deposit packages that release into BIDS format.

## Source
Upstream record: tFUS-EEG-BCI mVEP Speller Dataset for "Transcranial Focused Ultrasound to V5 Enhances Human Visual Motion Brain-Computer Interface by Modulating Feature-Based Attention", https://doi.org/10.6084/m9.figshare.25583334.v1 (version 1, CC-BY-4.0), retrieved 2026-12-05.
Associated publication: https://doi.org/10.1038/s41467-024-48576-8

## What was converted
- Every EEG/physiological recording in BrainVision format found in the upstream record, one BIDS recording per upstream file. Subject, session, task and run labels come from the upstream file and folder names.
- BrainVision files (header, marker and data file) are copied apart from file renaming and the references between the three files (anonymisation edits, if any were made, are listed below); the markers are also listed in `events.tsv`.

- Anonymisation edit in BrainVision marker files: the acquisition date/time field of the `New Segment` marker is set to `19000101000000000000` in 88 of the 88 .vmrk files (the NEMAR identifier sanitiser replaces the recording date); marker positions, types and descriptions are unchanged.

## What was left out
86 upstream recording file(s) whose path marks them as test, pilot, demo, dummy, practice or training recordings (not participants) were not converted.
Files of the upstream record that are not recordings are not part of this deposit: 1 .rtf file(s); 1 .csv file(s); everything in the 25 upstream archive(s) other than the recording files. See the upstream record above for those files. No per-subject demographics were added: `participants.tsv` lists the subject labels only.

In 178 BrainVision header/marker file(s) the upstream record names a data or marker file that is not in the deposit (the files carry a different name); the text reference was pointed at the file of the same name stem. No signal byte was changed.

## Conversion

Packaged as BIDS EEG (`DatasetType`: `raw`) with BIDS sidecars with original recordings packaged into BIDS. Sidecar sampling frequency: 1000.0 Hz.

## Licence and ethics status (2026-12-05)

- Licence recorded for this deposit: CC-BY-4.0 (matching the open licence stated by the source record).
- Ethics approvals recorded in dataset_description.json: It was reviewed and approved by the Advarra Institutional Review Board (protocol number: STUDY2017_00000426).

## At a glance

- 25 participant(s); 88 EEG recording(s); task(s): decoupledshamtesting, nonmodulatedtesting, tfusgctesting, tfusgptesting; device (sidecar): Brain Products; sampling 1000.0 Hz (raw recordings packaged into BIDS; details in Conversion above).

## Licence basis

The Figshare API record states no licence; the licence of this deposit (CC-BY-4.0) is taken from the DataCite rights of the record's DOI 10.6084/m9.figshare.25583334.v1.
