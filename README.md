[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm000544-blue)](https://doi.org/10.82901/nemar.nm000544)

# Brain-in-the-Loop Learning for Intelligent Vehicle Decision-Making

Functional near-infrared spectroscopy (fNIRS) from 20 participants of a brain-in-the-loop driving study in a driving
simulator, released by Xiaofei Zhang, Haoyi Zheng, Jun Li, Chaosheng Huang and Hong Wang on figshare
(https://doi.org/10.6084/m9.figshare.27685629, CC BY 4.0). This is a BIDS copy of the fNIRS part of that release.
The dataset name is the title of the source record.

## What the source contains, and what is here

The source release holds oxygenated (O2Hb) and deoxygenated (HHb) haemoglobin concentration values for 8 channels.
It does not hold raw light intensities. For that reason this dataset is typed as a BIDS derivative
(`DatasetType: derivative`); `GeneratedBy` in `dataset_description.json` states the processing as the paper words it.

- `task-rest`: one recording per participant, 20 s (1000 samples), described by the source as resting-state data
  collected before the task. It is a continuous recording.
- `task-driving`: the source does not release continuous driving recordings. For each of 10 driving episodes it
  releases "fNIRS data slices for classification model training": one 5 s window (250 samples) per simulation step.
  Consecutive windows cover almost the same 5 s and are not exact shifted copies of one another, so a continuous
  recording cannot be rebuilt from them and none is rebuilt here. Each run of `task-driving` is ONE window, written
  unchanged, with `RecordingType` "epoched". Runs are separate segments: the time between them is not in the release.
- Of the 105231 windows in the source, 571 are in this copy. A window is kept when it no longer overlaps
  the previously kept window of the same episode, judged by the shift that best aligns consecutive windows
  (the shifts are added up until they reach 250 samples). The first window of each episode is always kept.
  The windows left out remain available at the source record.
- `run-EEKK`: EE is the driving episode (01 to 10), KK counts the kept windows of that episode. `*_events.tsv`
  gives the human risk label the source stores for the window (low_risk = 0, high_risk = 1) and the position of the
  window in the source arrays (`source_episode`, `source_window`, both 0-based).

## What the source does not state

- Wavelengths, optode positions, source-detector layout and the device model are not given in the release, so they
  are not given here. SNIRF needs a source and a detector index for every channel: channel k is written as the
  nominal pair S<k>_D<k>. These indices are labels only. SNIRF also needs a wavelength array and optode position
  arrays: they hold zeros, which stand for "not stated".
- The unit of the concentration values is not stated; `channels.tsv` has `n/a`.
- Sampling rate: 50 Hz, from the source README (250 samples = 5 s; 1000 samples = 20 s).
- According to the associated paper (https://doi.org/10.1109/tits.2025.3641715), the optical data were converted to
  concentration changes by OxySoft with the modified Lambert-Beer law, with a differential pathlength factor
  calculated from the participant's age, and participants' prefrontal activity was recorded.

## Not converted

Simulator observations, rewards, collisions, time stamps of the simulation steps, trained classifier models and the
analysis scripts of the source release are not part of this copy.

## Ethics approval

> This study complies with the Declaration of Helsinki and its later amendments. The content and procedures of this study is approved by the Institutional Review Board of Tsinghua University.

(Quoted from the associated paper, https://doi.org/10.1109/tits.2025.3641715, section "Experiment Subjects".)

## License and citation

CC-BY-4.0. Please cite the source dataset (https://doi.org/10.6084/m9.figshare.27685629) and the associated paper
(https://doi.org/10.1109/tits.2025.3641715).
## SNIRF container notes
- Optode positions are stored as NaN in the SNIRF probe: the conversion kept only positions stored inside the original recording files, and these carried none (earlier versions of these files held zeros, which are not positions). Positions kept elsewhere in the original release (for example probe or layout files) may still be recovered.
- All 591 files open with `mne.io.read_raw_snirf` (MNE-Python 1.13.2) and pass the pysnirf2 validator; the data arrays are identical to the previous version.
