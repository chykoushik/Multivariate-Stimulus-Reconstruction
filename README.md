# Multivariate Stimulus Reconstruction

## 1. Project Overview

This project investigates neural speech processing using multivariate stimulus reconstruction (SR). The objective is to reconstruct the speech onset envelope from electroencephalography (EEG) recordings using backward linear modeling and evaluate how accurately the reconstructed envelope corresponds to the original speech stimulus.

The analysis was implemented in MATLAB R2024b using EEGLAB and the Multivariate Temporal Response Function (mTRF) Toolbox.

Unlike univariate stimulus reconstruction, which processes individual EEG channels separately, the multivariate approach uses information from all eight EEG channels simultaneously.

Reconstruction accuracy is quantified using Pearson correlation between the actual and reconstructed speech onset envelopes.

## 2. Repository Structure

| File or folder | Description |
|---|---|
| [preprocessing.mlx](preprocessing.mlx) | EEG filtering, artifact identification, ICA and preprocessing |
| [stimulus_reconstruction.mlx](stimulus_reconstruction.mlx) | Multivariate backward stimulus reconstruction |
| [parameter_analysis.mlx](parameter_analysis.mlx) | Parameter investigations and decoder validation |
| [result_csv](result_csv) | Numerical results in CSV format |
| [result_figs](result_figs) | Figures in MATLAB FIG and PNG formats |

All three MATLAB Live Scripts are divided into executable sections. Each section can be executed sequentially using the Run Section feature in MATLAB.

The original EEG recording and speech stimulus files are not included in this repository.

## 3. Dataset

The analysis was performed using the EEG recording `group-04.mat` and the provided `speech_onset_envelope.mat`.

| Property | Value |
|---|---|
| EEG recording | group-04.mat |
| Participants analyzed | 1 |
| EEG channels | 8 |
| Sampling frequency | 250 Hz |
| Sampling interval | 4 ms |
| Reference | Averaged mastoid |
| Stimulus | Continuous podcast |
| Podcast duration | Approximately 15 minutes |
| EEG frequency range | 1–30 Hz |

The eight EEG channels are Fz, C3, Cz, C4, Pz, PO7, Oz and PO8.

The speech onset envelope was provided separately and had already been resampled to the EEG sampling frequency according to the project instructions.

---

## 4. EEG Preprocessing

**MATLAB Live Script:** [preprocessing.mlx](preprocessing.mlx)

### 4.1 Bandpass Filtering

A Butterworth bandpass filter was applied to the raw EEG using MATLAB's `butter` and `filtfilt` functions.

| Parameter | Value |
|---|---|
| Lower cutoff frequency | 1 Hz |
| Upper cutoff frequency | 30 Hz |
| Butterworth order argument | 4 |
| Filtering method | Zero-phase filtering |
| Additional notch filter | Not applied |

Filtering was performed before extracting the podcast listening period. Zero-phase filtering was used to avoid introducing systematic phase delays between the EEG and speech stimulus.

Power spectral density (PSD) was calculated to examine the frequency content before and after filtering.

**Results:**

| Description | CSV | Figure |
|---|---|---|
| Raw and filtered EEG | — | [PNG](result_figs/raw_vs_filtered_eeg.png) / [FIG](result_figs/raw_vs_filtered_eeg.fig) |
| Power spectral density | [preprocessing_psd.csv](result_csv/preprocessing_psd.csv) | [PNG](result_figs/power_spectral_density.png) / [FIG](result_figs/power_spectral_density.fig) |

### 4.2 Podcast Extraction

The podcast listening period was extracted using the start and end triggers stored in the EEG recording.

| Parameter | Result |
|---|---:|
| Start trigger | 5 |
| End trigger | 1 |
| Start time | 45.704 s |
| End time | 950.692 s |
| First included MATLAB row | 11427 |
| Last included MATLAB row | 237673 |
| EEG samples | 226247 |
| EEG channels | 8 |
| Extracted duration | 904.988 s |

The extracted EEG contains approximately 15.08 minutes of podcast listening activity.

**Figure:** [filtered_podcast_eeg.png](result_figs/filtered_podcast_eeg.png) / [MATLAB FIG](result_figs/filtered_podcast_eeg.fig)

### 4.3 EEG Quality Assessment

The filtered EEG was examined using channel correlations, matrix rank, singular values and amplitude measurements.

| Measurement | Result |
|---|---:|
| Number of channels | 8 |
| Numerical matrix rank | 8 |
| Mean interchannel correlation | 0.993566 |
| Maximum absolute amplitude | 3396.277261 |
| Time of maximum amplitude | 372.916 s |
| Recorded artifact intervals | 12 |
| Artifact intervals overlapping podcast | 0 |

Amplitudes are reported in recorded units because physical unit calibration was not independently established.

The extremely high interchannel correlation indicated the presence of a dominant common signal across the EEG channels.

No EEG channels were deleted because the recording contained only eight electrodes, making spatial interpolation potentially unreliable.

**Results:**

| Description | CSV | Figure |
|---|---|---|
| Channel correlation | [eeg_channel_correlation.csv](result_csv/eeg_channel_correlation.csv) | [PNG](result_figs/eeg_channel_correlation.png) / [FIG](result_figs/eeg_channel_correlation.fig) |
| Matrix rank | [eeg_rank.csv](result_csv/eeg_rank.csv) | — |
| Singular values | [eeg_singular_values.csv](result_csv/eeg_singular_values.csv) | — |
| Amplitude peaks | [eeg_amplitude_peaks.csv](result_csv/eeg_amplitude_peaks.csv) | — |
| Artifact intervals | [artifact_intervals.csv](result_csv/artifact_intervals.csv) | — |
| Artifact summary | [artifact_summary.csv](result_csv/artifact_summary.csv) | — |

### 4.4 Independent Component Analysis

Independent Component Analysis (ICA) was performed using the Infomax algorithm implemented in EEGLAB.

ICA decomposes the recorded EEG into statistically independent components, allowing suspected physiological and recording artifacts to be identified.

| Parameter | Result |
|---|---:|
| Input channels | 8 |
| Independent components | 8 |
| Final training step | 59 |
| Final weight change | 5.1 × 10⁻⁷ |
| Convergence tolerance | 1 × 10⁻⁶ |

ICA converged successfully.

**Results:**

| Description | CSV | Figure |
|---|---|---|
| ICA convergence | [ica_training.csv](result_csv/ica_training.csv) | — |
| Component scalp distributions | — | [PNG](result_figs/ica_scalp_topographies.png) / [FIG](result_figs/ica_scalp_topographies.fig) |
| Component time series | — | [PNG](result_figs/ica_time_series.png) / [FIG](result_figs/ica_time_series.fig) |
| Detailed component activity | — | [PNG](result_figs/ica_detailed_time_series.png) / [FIG](result_figs/ica_detailed_time_series.fig) |
| Component frequency spectra | [ica_component_spectra.csv](result_csv/ica_component_spectra.csv) | [PNG](result_figs/ica_component_spectra.png) / [FIG](result_figs/ica_component_spectra.fig) |

### 4.5 Component Classification

ICLabel was used to estimate the origin of each independent component.

| Component | Brain probability | Dominant classification | Decision |
|---|---:|---|---|
| IC1 | 97.59% | Brain | Removed |
| IC2 | 86.63% | Brain | Retained |
| IC3 | 7.81% | Heart | Removed |
| IC4 | 80.22% | Brain | Retained |
| IC5 | 92.22% | Brain | Retained |
| IC6 | 56.13% | Brain | Retained |
| IC7 | 91.54% | Brain | Retained |
| IC8 | 99.20% | Brain | Retained |

Although IC1 was classified as brain activity, further inspection showed that removing this component reduced the original EEG variance by approximately 99.35%. Its correlation with the mean EEG signal was 0.999550.

IC1 was therefore treated as a suspected dominant common artifact. Its origin could not be established conclusively.

IC3 was classified as heart activity with a probability of approximately 79.58% and was removed as a suspected cardiac artifact.

**Results:**

| Description | CSV | Figure |
|---|---|---|
| ICLabel probabilities | [iclabel_probabilities.csv](result_csv/iclabel_probabilities.csv) | [PNG](result_figs/iclabel_probabilities.png) / [FIG](result_figs/iclabel_probabilities.fig) |
| Component variance reduction | [ica_component_variance.csv](result_csv/ica_component_variance.csv) | [PNG](result_figs/ica_component_variance.png) / [FIG](result_figs/ica_component_variance.fig) |
| IC1 correlation with mean EEG | [ic1_mean_correlation.csv](result_csv/ic1_mean_correlation.csv) | — |

### 4.6 Artifact Removal Comparison

Three EEG versions were generated to investigate the effects of component removal.

| Measurement | Original filtered | IC1 removed | IC1 and IC3 removed |
|---|---:|---:|---:|
| Samples | 226247 | 226247 | 226247 |
| Channels | 8 | 8 | 8 |
| Matrix rank | 8 | 7 | 6 |
| Maximum absolute amplitude | 3396.28 | 468.90 | 225.29 |
| Mean channel correlation | 0.99357 | 0.02846 | 0.05695 |
| Remaining variance (%) | 100 | 0.654 | 0.444 |

Removing IC1 and IC3 reduced the maximum absolute EEG amplitude by approximately 93.4%.

However, a substantial proportion of the original signal variance was also removed. Consequently, the effects of component removal on reconstruction accuracy were investigated separately.

**Results:**

| Description | CSV | Figure |
|---|---|---|
| EEG version comparison | [eeg_ica_comparison.csv](result_csv/eeg_ica_comparison.csv) | [PNG](result_figs/eeg_before_after_ic1.png) / [FIG](result_figs/eeg_before_after_ic1.fig) |
| Channel standard deviations | [eeg_channel_sd.csv](result_csv/eeg_channel_sd.csv) | — |
| PSD comparison | [eeg_ica_psd.csv](result_csv/eeg_ica_psd.csv) | [PNG](result_figs/eeg_ica_comparison_psd.png) / [FIG](result_figs/eeg_ica_comparison_psd.fig) |
| Fz comparison, 0–10 s | — | [PNG](result_figs/fz_comparison_0_10s.png) / [FIG](result_figs/fz_comparison_0_10s.fig) |
| Fz comparison, 330–380 s | — | [PNG](result_figs/fz_comparison_330_380s.png) / [FIG](result_figs/fz_comparison_330_380s.fig) |
| Fz comparison, 590–600 s | — | [PNG](result_figs/fz_comparison_590_600s.png) / [FIG](result_figs/fz_comparison_590_600s.fig) |

### 4.7 Mean Centering

The mean amplitude of each EEG channel was subtracted from the corresponding channel signal.

| EEG version | Maximum residual channel mean |
|---|---:|
| Original filtered | 3.8051 × 10⁻¹⁶ |
| IC1 removed | 1.8397 × 10⁻¹⁶ |
| IC1 and IC3 removed | 1.3033 × 10⁻¹⁶ |

All three EEG versions were successfully centered around zero.

The primary dataset used for stimulus reconstruction was the EEG version with IC1 and IC3 removed.

**Results:**

| Description | CSV |
|---|---|
| Mean centering summary | [centered_eeg_summary.csv](result_csv/centered_eeg_summary.csv) |
| Original filtered EEG | [centered_eeg_version_1.csv](result_csv/centered_eeg_version_1.csv) |
| EEG without IC1 | [centered_eeg_version_2.csv](result_csv/centered_eeg_version_2.csv) |
| EEG without IC1 and IC3 | [centered_eeg_version_3.csv](result_csv/centered_eeg_version_3.csv) |
| Cleaned EEG correlation | [cleaned_eeg_correlation.csv](result_csv/cleaned_eeg_correlation.csv) |

**Figures:**

- Complete cleaned EEG: [PNG](result_figs/cleaned_podcast_eeg.png) / [FIG](result_figs/cleaned_podcast_eeg.fig)
- First 10 seconds: [PNG](result_figs/cleaned_podcast_first_10s.png) / [FIG](result_figs/cleaned_podcast_first_10s.fig)
- Cleaned channel correlation: [PNG](result_figs/cleaned_eeg_correlation.png) / [FIG](result_figs/cleaned_eeg_correlation.fig)

---

## 5. Multivariate Stimulus Reconstruction

**MATLAB Live Script:** [stimulus_reconstruction.mlx](stimulus_reconstruction.mlx)

### 5.1 EEG and Stimulus Synchronization

The preprocessed EEG and speech onset envelope were aligned by matching their sample lengths.

| Parameter | Result |
|---|---:|
| Original EEG samples | 226247 |
| Original envelope samples | 226159 |
| EEG samples removed | 88 |
| Envelope samples removed | 0 |
| Aligned samples | 226159 |
| Aligned duration | 904.636 s |

The EEG was shortened by 0.352 seconds at the end of the recording.

This alignment assumes that the EEG start trigger corresponds to the beginning of the provided speech onset envelope.

**Results:**

| Description | CSV | Figure |
|---|---|---|
| Synchronization summary | [synchronization_summary.csv](result_csv/synchronization_summary.csv) | [PNG](result_figs/synchronized_eeg_envelope.png) / [FIG](result_figs/synchronized_eeg_envelope.fig) |
| Speech onset envelope | — | [PNG](result_figs/speech_onset_envelope.png) / [FIG](result_figs/speech_onset_envelope.fig) |

### 5.2 Backward Linear Modeling

Multivariate stimulus reconstruction was implemented using ridge regression and the mTRF Toolbox.

The decoder estimates a linear mapping from the EEG activity of all eight channels to the speech onset envelope.

| Model parameter | Value |
|---|---|
| Modeling direction | Backward |
| mTRF direction | -1 |
| Regression method | Ridge regression |
| Input channels | 8 |
| Requested response window | 0–250 ms |
| Effective response window | 0–252 ms |
| Lag samples | 64 |
| Decoder weights | 512 |
| Cross-validation | Leave-one-segment-out |

The response window accounts for the temporal delay between speech stimulation and the corresponding neural response.

Regularization was used to control decoder weight magnitude and reduce overfitting.

### 5.3 Cross-Validation

The synchronized recording was divided into ten equal-duration segments.

During each iteration, nine segments were used for training and one segment was used for testing.

Each segment was used as the test set exactly once.

| Parameter | Value |
|---|---:|
| Number of segments | 10 |
| Samples per segment | 22615 |
| Segment duration | 90.460 s |
| Training duration per fold | 814.140 s |
| Testing duration per fold | 90.460 s |
| Additional partition trimming | 9 samples |
| Valid testing samples per fold | 22552 |
| Total valid testing samples | 225520 |

Nested cross-validation was used to select the regularization parameter using training data only. The held-out test segment was not used for parameter selection.

Samples affected by incomplete lag windows were excluded from accuracy calculations.

### 5.4 Reconstruction Accuracy

Pearson correlation was calculated between the actual and reconstructed speech onset envelopes for each testing segment.

| Segment | Pearson correlation | Selected lambda |
|---:|---:|---:|
| 1 | -0.003639 | 1 |
| 2 | -0.006213 | 1e14 |
| 3 | -0.000212 | 0.0001 |
| 4 | 0.008331 | 100 |
| 5 | 0.030155 | 100 |
| 6 | 0.003847 | 100 |
| 7 | 0.005188 | 0.0001 |
| 8 | 0.003877 | 100 |
| 9 | -0.021878 | 1e14 |
| 10 | -0.000458 | 100 |

### 5.5 Overall Reconstruction Performance

| Measurement | Result |
|---|---:|
| Mean Pearson correlation | 0.001899657 |
| Standard deviation | 0.013039119 |
| Median correlation | 0.001817386 |
| Maximum correlation | 0.030155406 |
| Minimum correlation | -0.021878411 |
| Highest-performing segment | 5 |
| Lowest-performing segment | 9 |

The mean reconstruction accuracy was approximately 0.00190, which is substantially below the typical correlation range of 0.05–0.2 mentioned in the project instructions.

The reconstructed envelope exhibited very little linear correspondence with the actual speech onset envelope.

**Numerical results:**

| Description | CSV |
|---|---|
| Individual segment results | [stimulus_reconstruction_results.csv](result_csv/stimulus_reconstruction_results.csv) |
| Overall reconstruction summary | [stimulus_reconstruction_summary.csv](result_csv/stimulus_reconstruction_summary.csv) |
| Actual and reconstructed envelope samples | [reconstructed_envelopes.csv](result_csv/reconstructed_envelopes.csv) |
| Inner cross-validation results | [reconstruction_inner_cv.csv](result_csv/reconstruction_inner_cv.csv) |

**Figures:**

| Description | PNG | MATLAB FIG |
|---|---|---|
| Actual and reconstructed envelope, first 10 seconds | [PNG](result_figs/reconstruction_first_10s.png) | [FIG](result_figs/reconstruction_first_10s.fig) |
| Actual and reconstructed envelope, first segment | [PNG](result_figs/reconstruction_first_segment.png) | [FIG](result_figs/reconstruction_first_segment.fig) |
| Individual segment correlations | [PNG](result_figs/reconstruction_fold_correlations.png) | [FIG](result_figs/reconstruction_fold_correlations.fig) |
| Mean reconstruction accuracy | [PNG](result_figs/reconstruction_mean_accuracy.png) | [FIG](result_figs/reconstruction_mean_accuracy.fig) |
| Selected regularization values | [PNG](result_figs/reconstruction_selected_lambda.png) | [FIG](result_figs/reconstruction_selected_lambda.fig) |

---

## 6. Parameter Analysis

**MATLAB Live Script:** [parameter_analysis.mlx](parameter_analysis.mlx)

The effects of regularization, epoch duration, ICA component removal, EEG frequency range and decoder response windows were investigated.

Additional diagnostic analyses were performed to examine the trigger timing and validate the reconstruction algorithm.

### 6.1 Regularization Analysis

Different fixed regularization values were evaluated to investigate the relationship between ridge regression regularization and stimulus reconstruction accuracy.

| Lambda | Mean Pearson r | Standard deviation |
|---:|---:|---:|
| 1e-6 | 0.005864 | 0.008812 |
| 1e-4 | 0.006068 | 0.008995 |
| 0.01 | 0.006140 | 0.009135 |
| 1 | 0.006347 | 0.009174 |
| 100 | 0.006383 | 0.009165 |
| 10000 | 0.005170 | 0.008804 |
| 1000000 | 0.004519 | 0.013540 |
| 1e14 | 0.006030 | 0.015352 |

The highest observed mean correlation was obtained with lambda = 100.

However, all tested regularization values produced correlations close to zero. Changing regularization did not substantially improve reconstruction accuracy.

These fixed-parameter comparisons are exploratory and do not replace the primary nested cross-validation result.

**Results:**

- Summary: [regularization_results.csv](result_csv/regularization_results.csv)
- Individual folds: [regularization_folds.csv](result_csv/regularization_folds.csv)
- Figure: [PNG](result_figs/regularization_sensitivity.png) / [FIG](result_figs/regularization_sensitivity.fig)

### 6.2 Epoching Analysis

The recording was divided into different numbers of equal-duration segments to investigate the effects of epoching.

| Segments | Test duration (s) | Training duration (s) | Mean r | SD |
|---:|---:|---:|---:|---:|
| 5 | 180.924 | 723.696 | 0.004218 | 0.012487 |
| 10 | 90.460 | 814.140 | 0.001900 | 0.013039 |
| 15 | 60.308 | 844.312 | 0.003391 | 0.015942 |
| 20 | 45.228 | 859.332 | -0.000249 | 0.016508 |

Five segments produced the highest observed mean correlation. Twenty segments produced the lowest mean correlation and the highest variability.

The results did not demonstrate a consistent relationship between the number of segments and reconstruction accuracy.

Changing the number of segments also changes the amount of training data available during each iteration.

**Results:**

| Description | CSV |
|---|---|
| Epoching summary | [epoching_results.csv](result_csv/epoching_results.csv) |
| Five segments | [epoching_5_folds.csv](result_csv/epoching_5_folds.csv) |
| Ten segments | [epoching_10_folds.csv](result_csv/epoching_10_folds.csv) |
| Fifteen segments | [epoching_15_folds.csv](result_csv/epoching_15_folds.csv) |
| Twenty segments | [epoching_20_folds.csv](result_csv/epoching_20_folds.csv) |

**Figures:**

- Reconstruction accuracy versus segment count: [PNG](result_figs/epoching_segment_count.png) / [FIG](result_figs/epoching_segment_count.fig)
- Reconstruction accuracy versus segment duration: [PNG](result_figs/epoching_segment_duration.png) / [FIG](result_figs/epoching_segment_duration.fig)

### 6.3 ICA Sensitivity Analysis

Stimulus reconstruction was performed using all three EEG versions to investigate the effects of artifact component removal.

| EEG version | Mean Pearson r | SD | Median r |
|---|---:|---:|---:|
| Original filtered | 0.003472 | 0.007077 | 0.005236 |
| IC1 removed | 0.006069 | 0.011728 | 0.005344 |
| IC1 and IC3 removed | 0.001900 | 0.013039 | 0.001817 |

Removing IC1 increased the observed mean reconstruction accuracy relative to the original filtered EEG.

However, additionally removing IC3 decreased the reconstruction accuracy.

These results indicate that more aggressive component removal does not necessarily improve stimulus reconstruction. Whether useful neural information was removed cannot be established conclusively from this comparison.

**Results:**

- Summary: [ica_sensitivity_summary.csv](result_csv/ica_sensitivity_summary.csv)
- Individual segment results: [ica_sensitivity_results.csv](result_csv/ica_sensitivity_results.csv)
- Mean accuracy comparison: [PNG](result_figs/ica_sensitivity_mean.png) / [FIG](result_figs/ica_sensitivity_mean.fig)
- Individual segment comparison: [PNG](result_figs/ica_sensitivity_segments.png) / [FIG](result_figs/ica_sensitivity_segments.fig)

### 6.4 EEG Frequency Band Analysis

Four EEG frequency ranges were investigated to determine whether restricting the EEG frequency content improved reconstruction accuracy.

The same ICA removal projection was applied across the tested frequency ranges.

| Frequency range | Mean Pearson r | SD |
|---|---:|---:|
| 1–4 Hz | 0.002412 | 0.015366 |
| 1–8 Hz | -0.004742 | 0.010898 |
| 1–15 Hz | 0.002822 | 0.009848 |
| 1–30 Hz | 0.001900 | 0.013039 |

The 1–15 Hz frequency range produced the highest observed mean correlation.

However, restricting the frequency range did not substantially improve reconstruction accuracy.

**Results:**

- Summary: [diagnostic_band_summary.csv](result_csv/diagnostic_band_summary.csv)
- Individual fold results: [diagnostic_frequency_bands.csv](result_csv/diagnostic_frequency_bands.csv)
- Baseline consistency check: [diagnostic_baseline_difference.csv](result_csv/diagnostic_baseline_difference.csv)
- Figure: [PNG](result_figs/diagnostic_frequency_bands.png) / [FIG](result_figs/diagnostic_frequency_bands.fig)

### 6.5 Decoder Response Window Analysis

Different temporal response windows were investigated to determine whether the duration of the EEG response used by the decoder affected reconstruction performance.

| Requested window | Effective window | Valid samples per fold | Mean r | SD |
|---|---|---:|---:|---:|
| 0–100 ms | 0–100 ms | 22590 | 0.004411 | 0.014588 |
| 0–250 ms | 0–252 ms | 22552 | 0.001900 | 0.013039 |
| 0–400 ms | 0–400 ms | 22515 | 0.003883 | 0.006959 |
| 0–500 ms | 0–500 ms | 22490 | -0.003687 | 0.009366 |

The 0–100 ms response window produced the highest observed mean reconstruction accuracy.

Increasing the response window did not consistently improve reconstruction performance.

**Results:**

- Summary: [diagnostic_lag_summary.csv](result_csv/diagnostic_lag_summary.csv)
- Individual fold results: [diagnostic_lag_windows.csv](result_csv/diagnostic_lag_windows.csv)
- Figure: [PNG](result_figs/diagnostic_lag_windows.png) / [FIG](result_figs/diagnostic_lag_windows.fig)

### 6.6 Trigger Timing Verification

The stored trigger information was examined to investigate potential synchronization errors.

| Parameter | Podcast start | Podcast end |
|---|---:|---:|
| Event | EIN | AUS |
| Trigger code | 5 | 1 |
| Raw sample index | 11426 | 237673 |
| MATLAB event row | 11427 | 237674 |
| Stored filtered index | 11477 | 237724 |
| Recording time (s) | 45.704 | 950.692 |

The stored filtered EEG indices differed from the raw indices by 51 samples, corresponding to 204 ms at a sampling frequency of 250 Hz.

The raw indices were used because filtering was performed directly on the raw EEG recording.

The trigger extraction was consistent with the raw recording. However, the actual latency between audio playback and EEG acquisition could not be independently verified.

**Result:** [diagnostic_trigger_timing.csv](result_csv/diagnostic_trigger_timing.csv)

### 6.7 Synthetic Decoder Validation

A synthetic dataset with a known stimulus-response relationship was generated to validate the reconstruction algorithm.

A response delay of 120 ms was introduced into the synthetic data.

| Measurement | Result |
|---|---:|
| Introduced response delay | 120 ms |
| Detected backward model lag | -120 ms |
| Mean Pearson correlation | 0.998707407 |
| Minimum Pearson correlation | 0.998516190 |

The decoder successfully recovered the known temporal relationship and reconstructed the synthetic stimulus with high accuracy.

This supports the correctness of the core reconstruction implementation under controlled conditions, although it does not establish that the experimental EEG and speech stimulus were perfectly synchronized.

**Results:**

- Validation summary: [diagnostic_known_delay.csv](result_csv/diagnostic_known_delay.csv)
- Individual fold results: [diagnostic_known_delay_folds.csv](result_csv/diagnostic_known_delay_folds.csv)

---

## 7. Overall Results

| Investigation | Highest observed condition | Mean Pearson r |
|---|---|---:|
| Primary reconstruction | 10 segments, IC1 and IC3 removed | 0.001900 |
| Regularization | Lambda = 100 | 0.006383 |
| Epoching | 5 segments | 0.004218 |
| ICA sensitivity | IC1 removed | 0.006069 |
| Frequency range | 1–15 Hz | 0.002822 |
| Response window | 0–100 ms | 0.004411 |
| Synthetic validation | Known 120 ms response delay | 0.998707 |

The parameter investigations were conducted separately. The highest-performing conditions cannot be assumed to produce improved reconstruction when combined.

All experimental EEG reconstruction correlations remained close to zero.

## 8. Discussion

The preprocessing analysis revealed an unusually strong common signal across the eight EEG channels. ICA component removal substantially reduced EEG amplitudes and interchannel correlations.

However, artifact removal did not consistently improve stimulus reconstruction. Removing IC1 alone produced a higher observed reconstruction accuracy than removing both IC1 and IC3.

Regularization and epoching influenced the reconstruction results, but the differences were small. Restricting the EEG frequency range and changing the decoder response window also failed to produce substantial improvements.

The synthetic validation demonstrated that the implemented decoder could recover a known stimulus-response relationship and correctly identify the introduced response delay.

The low experimental reconstruction accuracy may be associated with recording contamination, uncertain stimulus synchronization, limited recoverable speech-related information or a combination of these factors.

## 9. Limitations

- Only one participant was analyzed.
- The EEG recording contained a dominant common signal.
- The origin of IC1 could not be conclusively established.
- Exact audio-to-EEG synchronization could not be independently verified.
- Filtering and ICA were performed before cross-validation.
- Parameter comparisons were exploratory.
- No permutation analysis or statistical significance testing was performed.
- The original EEG and stimulus datasets are not included in the repository.

## 10. Conclusion

Multivariate stimulus reconstruction was implemented using backward ridge regression and the mTRF Toolbox. The speech onset envelope was reconstructed using information from all eight EEG channels and evaluated through leave-one-segment-out cross-validation.

The primary analysis produced a mean Pearson correlation of 0.001899657.

The effects of regularization, epoching, ICA component removal, EEG frequency range and decoder response windows were investigated. None of the tested conditions produced a substantial improvement in experimental reconstruction accuracy.

Synthetic validation produced a mean correlation of 0.998707407, supporting the correctness of the core decoder implementation.

The results indicate that very little speech onset envelope information could be recovered from this particular EEG recording under the investigated conditions. This does not establish the absence of neural speech tracking.

## 11. Software Requirements

- MATLAB R2024b
- MATLAB Signal Processing Toolbox
- EEGLAB
- ICLabel
- clean_rawdata
- firfilt
- Viewprops
- mTRF Toolbox

The original EEG and speech onset envelope files are required to reproduce the complete analysis.

Execute the MATLAB Live Scripts in the following order:

1. `preprocessing.mlx`
2. `stimulus_reconstruction.mlx`
3. `parameter_analysis.mlx`

## 12. References

1. Crosse, M. J., Di Liberto, G. M., Bednar, A., & Lalor, E. C. (2016). The Multivariate Temporal Response Function (mTRF) Toolbox: A MATLAB Toolbox for Relating Neural Signals to Continuous Stimuli. *Frontiers in Human Neuroscience*, 10, 604. https://doi.org/10.3389/fnhum.2016.00604

2. Crosse, M. J., et al. (2021). Linear Modeling of Neurophysiological Responses to Speech and Other Continuous Stimuli: Methodological Considerations for Applied Research. *Frontiers in Neuroscience*, 15, 705621. https://doi.org/10.3389/fnins.2021.705621

3. Delorme, A., & Makeig, S. (2004). EEGLAB: An open source toolbox for analysis of single-trial EEG dynamics including independent component analysis. *Journal of Neuroscience Methods*, 134(1), 9–21. https://doi.org/10.1016/j.jneumeth.2003.10.009

4. Pion-Tonachini, L., Kreutz-Delgado, K., & Makeig, S. (2019). ICLabel: An automated electroencephalographic independent component classifier, dataset, and website. *NeuroImage*, 198, 181–197. https://doi.org/10.1016/j.neuroimage.2019.05.026
