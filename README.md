# Bearing Degradation Early Warning — ECE 5415

A DSP-based comparison of time-domain, frequency-domain and hybrid vibration monitoring using the XJTU-SY accelerated bearing run-to-failure dataset.

## Reproduce the experiments
1. Install Python 3 and run `python -m pip install -r requirements.txt`.
2. Download and extract the [XJTU-SY bearing dataset](https://biaowang.tech/xjtu-sy-bearing-datasets/). The raw data are not included in this repository.
3. Place the three condition directories (`35Hz12kN`, `37.5Hz11kN`, `40Hz10kN`) under `data/XJTU-SY_Bearing_Datasets/`, preserving bearing folders and numbered CSV files.
4. From the repository root run `jupyter notebook`, open `final.ipynb`, restart the kernel and run all cells.
5. Figures and CSV results are generated in `figures/` and `results/`. Delete `results/bearing_features/` before running if you want to recompute cached features from raw data.

## Methods
- 15 bearings, 9,216 recordings, two channels, 25.6 kHz sampling.
- Time domain: RMS and peak amplitude (four features).
- Frequency domain: Hann-windowed periodogram, integrated PSD in five bands per channel (ten features).
- Per-bearing baseline sample mean and standard deviation; average positive Z-scores within each domain; hybrid is the equal-weight mean of the two domain scores.
- Final settings: 20 baseline recordings, threshold 4, three consecutive exceedances; warning time is the confirmation recording.
- Sensitivity grid: baseline 10/15/20/30, threshold 3/4/5, consecutive 3/5; 1,080 evaluations.

## Results
Mean first-warning lead times: time 132.73 min, frequency 254.20 min, hybrid 180.67 min. All 15 bearings were flagged before or by the final recording. The paired Wilcoxon p-value for frequency versus time is 0.0504. On 14 common bearings, mean sustained lead times are 100.00, 131.86 and 105.71 min, respectively; paired p = 0.1065.

## Limitations
Accelerated laboratory data, small bearing population, assumed healthy baseline, no independently annotated degradation onset. Persistence and recovery counts are stability proxies, not verified false-alarm rates. Sustained warning is retrospective. Results do not establish field performance or economic savings.

The notebook includes saved outputs. A fresh execution requires the external dataset. Dependencies below are unpinned because the original package versions have not been verified.
