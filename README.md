[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001162-blue)](https://doi.org/10.82901/nemar.nm001162)

# Crossing hands behind your back reduces recall of manual action sentences and alters brain dynamics

## What this dataset is

BIDS (raw) EEG dataset: Crossing hands behind your back reduces recall of manual action sentences and alters brain dynamics. This deposit contains 26 participant(s); 26 EEG recording(s); task(s): actionsentencerecall. Source record: https://zenodo.org/records/4458608.
The experiment involved a 2 Verb (manual, attentional) x 2 Hand posture (front, behind) within-participant design. Half of the participants were assigned randomly to one of the two sets of 120 experimental sentences. The sentences were divided into 12 experimental blocks of 11 sentences each: 5 manual and 5 attentional sentences as experimental materials, and 1 filler sentence that was added at the beginning of each block to discard recall primacy effects and excluded from the analysis. An additional block of 5 sentences was used as practice. Each experimental block consisted of: a) learning phase, including the 10 experimental sentences in random order, plus the initial filler sentence, b) one-minute distractive task, c) recall phase. For more information about the data, please refer to the Corresponding Author

This BIDS dataset contains 26 recordings from 26 subject labels, 25.4 h of data in total (measured from the file headers).


## Citation and contact

Enrique García-Marco. "Crossing hands behind your back reduces recall of manual action sentences and alters brain dynamics". https://zenodo.org/records/4458608. This deposit is a BIDS conversion of that release (recordings rewritten as BrainVision float32; see What was converted).

## Source
Upstream record: Crossing hands behind your back reduces recall of manual action sentences and alters brain dynamics, https://doi.org/10.5281/zenodo.4458608 (CC-BY-4.0), retrieved 2026-12-05.
Associated publication: https://doi.org/10.1016/j.cortex.2021.03.016
Participant count: the upstream record's description states no participant count; the associated paper (https://doi.org/10.1016/j.cortex.2021.03.016) reports that thirty students took part and twenty-six were analysed, which equals the 26 recording files; the 26 subject labels come from the upstream file names (Subject (N).cnt), and no mapping of labels to people beyond that was added or inferred.

## What was converted
- Every recording file of the type above found in the upstream record, one BIDS recording per upstream file. Subject, session and run labels come from the upstream file and folder names; the task label comes from the upstream record (see the bullet on the task label below).
- The 26 upstream recording files (Neuroscan CNT) were read with `mne.io.read_raw_cnt` and rewritten as BrainVision files (`.vhdr/.vmrk/.eeg`, IEEE float32) with MNE-Python and mne-bids. Sampling rate, channel names and units come from the source files (calibrated µV stored in the CNT header); sampling rate(s) in this release: 500 Hz. Read back from the BrainVision files, the first and the last 30 000 samples of every recording agree with the source to float32 precision (largest relative difference 5.8e-08).
- No filtering, resampling, re-referencing or channel removal was applied here. Channels typed other than EEG (from their names): HEO (EOG), VEO (EOG); all other channels are typed EEG.
- Recording dates and subject fields were removed from the headers. Electrode coordinates that the file readers derive from default layouts are not included.
- 6240 event markers stored in the source files are written to `events.tsv` and the `.vmrk` files.
- The file names carry no task name; the task label `actionsentencerecall` was taken from the upstream record title ("... reduces recall of manual action sentences ..."), because the file names and the record text name no task.

## What was left out
Everything in the upstream record that is not one of the recording files above (see the record for its file list). See the upstream record above for those files. No per-subject demographics were added: `participants.tsv` lists the subject labels only.

## Conversion

Packaged as BIDS EEG (`DatasetType`: `raw`) with BIDS sidecars; signal values were carried over to float32 as described in What was converted. Sidecar sampling frequency: 500.0 Hz.

## Licence and ethics status (2026-12-05)

- Licence recorded for this deposit: CC-BY-4.0 (matching the open licence stated by the source record).
- Ethics approvals recorded in dataset_description.json: The Research Ethics Committee of the University of La Laguna approved this study, and the experiment was conducted according to the principles expressed in the Declaration of Helsinki. (https://doi.org/10.1016/j.cortex.2021.03.016).

## At a glance

- 26 participant(s); 26 EEG recording(s); task(s): actionsentencerecall; device (sidecar): Neuroscan; sampling 500.0 Hz (values carried over to float32; details in What was converted).
