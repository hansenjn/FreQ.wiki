# ![FreQ](https://github.com/hansenjn/FreQ/blob/master/FreQ%20Logo%20Small.png?raw=true) Wiki

Welcome to the FreQ wiki!

This wiki was introduced in 2026 to provide insight, instructions, and examples on using FreQ for your own research data. The wiki is focused on the FreQ ImageJ plugin and it's intricacies. If you have questions about the general workflow, acquiring images, etc., you might find the protocol useful that we published FreQ in. Please cite this protocol, if you use FreQ:

> Jeong I, Hansen JN, Wachten D, Jurisch-Yaksi N. Measurement of ciliary beating and fluid flow in the zebrafish adult telencephalon. STAR Protoc. 2022 Jul 15;3(3):101542. doi: [10.1016/j.xpro.2022.101542](https://doi.org/10.1016/j.xpro.2022.101542)

## Table of Contents
1. [Introduction & Methodology](https://github.com/hansenjn/FreQ/wiki#1-introduction--methodology)
2. [Installation Guide](https://github.com/hansenjn/FreQ/wiki#2-installation-guide)
3. [Before FreQ Analysis](https://github.com/hansenjn/FreQ/wiki#3-before-freq-analysis-optional-drift-correction): [Optional] Drift-Correction
4. [FreQ Analysis Pipeline](https://github.com/hansenjn/FreQ/wiki#4-freq-analysis-pipeline-and-how-to-set-parameters): How FreQ works step by step and how to set FreQ analysis parameters.
5. [Output Parameters](https://github.com/hansenjn/FreQ/wiki#5-output-parameters): What output parameters you get and what they mean.
6. [Advanced Plugin Use](https://github.com/hansenjn/FreQ/wiki#6-advanced-plugin-use)
7. Important [DISCLAIMER](https://github.com/hansenjn/FreQ/wiki#7-DISCLAIMER) for this wiki.

## 1. Introduction & Methodology
### What is FreQ?

FreQ is an ImageJ plugin designed to analyze pixel intensity oscillations in time-lapse 2D images. It was originally developed to characterize **ciliary beating in multi-ciliated cells** from bright-field, phase-contrast, or fluorescence microscopy images, but can be applied to characterize any observation related to periodic intensity changes.

### Example Applications
In the past, we have used this plugin to characterize:
- Ciliary beating in air-liquid interface (ALI) cultures of multi-ciliated lung epithelial cells (e.g., human or mouse) (brightfield or phase-contrast images)
- Ciliary beating in the zebrafish olfactory pit (fluorescently labeled cilia or brightfield or phase-contrast images)
- Ciliary beating in the zebrafish brain (fluorescently labeled cilia or brightfield or phase-contrast images)
- Human bronchial organoids with motile cilia

### Underlying analysis principle: Fast Fourier Transformation

FreQ uses Fast Fourier Transform (FFT) to convert intensity changes over time into frequency components. FFT is a mathematical operation to analyze the components of a signal oscillation. Here's how it works:

**Basic Concept**:
- For each pixel in your image, FreQ generates a track of intensity change (y axis) across all time points (x axis).
- These intensity changes are transformed from the "time domain" to the "frequency domain". 
- The "freuency domain" contains a power spectrum (x axis: frequencies, y axis: amplitudes), revealing which frequencies (oscillations per second) are most dominant in that pixel's intensity time profile as most pronounced peaks.

This means: Instead of expressing the intensity change as a factor of time ("time domain"), we express the intensity change as a linear combination of frequency and amplitude. The following animation visualizes how a complex signal (red trace = _f_, as we might get it as a pixel intensity time profile) can be decomposed into a additive combination of sinus or cosinus frequencies (blue) and represented in a frequency spectra (blue, _f^_, shown at the end of the animation). 

<p align="center">
   <img width="300" height="240" alt="Fourier transform between time and frequency domains" src="https://github.com/user-attachments/assets/bf46037b-de98-44a8-9fee-34a823526a64" />
   <br>
   Animation by Lucas V. Barbosa, Public Domain, <a href="https://commons.wikimedia.org/w/index.php?curid=24830373">Link to original file</a>.
</p>


**FFT Strengths:**
* ✅ Automatically detects periodic behavior
* ✅ Quantifies frequency (e.g., ciliary beat frequency)
* ✅ Can detect multiple overlapping frequencies simultaneously
* ✅ Can detect main frequency even when a lot of noise is present

**FFT Limitations to Consider**
* ❌ Requires regular, periodic oscillations (irregular beating might not be detect > the frequency peak will become flatter and wider)
* ❌ Static or non-beating regions will still give a spectrum and a peak (but FreQ can filter them out later)
* ❌ Requires stable sample position since drift shifts the cilia across pixels, making FFT imprecise (but we can correct drift before FreQ analysis, instructions below)

For more details on understanding the full analysis pipeline, see section 3 below.

## 2. Installation Guide
If you use FIJI and have an internet connection, you can install FreQ through FIJI's update manager (option A below). Otherwise, if you use ImageJ, which does not have the update manager, and/or have no internet connection, you can download the plugin file and install it manually (option B below).

### (A) Installing FreQ via the Update Manager

- Go to the menu entry `Help > Update` in your FIJI. 
<p align="center">
   <img src="https://user-images.githubusercontent.com/27991883/205484552-b4161f8d-e4e6-4513-8d20-a5f5f3791cf6.png" width=400>
</p>

- A dialog pops up that loads update site information - wait for it to complete.
<p align="center">
   <img src="https://user-images.githubusercontent.com/27991883/205484622-704c0546-ae06-4858-8b0d-89be969f5770.png" width=300>
</p>

- When it completed it will automatically close and open the following dialog (note that if you haven't updated your FIJI for a long time here may be a lot of updates listed - this is no problem you can just update everything along with installing FreQ so just continue with the following descriptions).

<p align="center">
   <img src="https://user-images.githubusercontent.com/27991883/205484704-8786306c-7ce0-41d0-8967-167a7c461cbc.png" width=500>
</p>

- Press OK in the "Your ImageJ is up to date"-message (if the message is displayed)

- Click "Manage Update Sites". This will open another dialog, in which you need to check the FreQ update site (you find it by scrolling down). Afterwards, press "Close".

<p align="center">
   <img src="https://user-images.githubusercontent.com/27991883/205503857-49af2074-c168-49fb-bfd1-a1df40e5d20d.png" width=600>
</p>

- Now, in the original update dialog you will see new modules added for installation. Click "apply changes".

<p align="center">
   <img src="https://user-images.githubusercontent.com/27991883/205503885-5ad61c78-bc9a-4939-b2b0-7b76e3f7f410.png" width=400>
</p>

- The installation process may take some time, depending on the download speed. The installation process terminates with the following dialog:
<p align="center">
   <img src="https://user-images.githubusercontent.com/27991883/205484904-7c6cc745-28d9-449e-8c8d-8bae4bb064c7.png" width=400>
</p>

- Close FIJI and restart FIJI. 

- You can now verify that FreQ is installed: Verify that the menu entry `Plugins > JNH > FreQ` is available.

<p align="center">
   <img src="https://user-images.githubusercontent.com/27991883/205504065-7c6a17ee-4586-43d4-8ebf-b227d268f2fc.png" width=450>
</p>


### (B) Installing FreQ to a pure ImageJ / installing FreQ manually
Use these installation instructions if ...
- you use a pure ImageJ, which does not include the update manager
- you cannot access the internet from your FIJI/ImageJ distribution
- you do not want to use the update manager

Perform the installation as follows:
- Download the FreQ plugins (only the .jar files are needed) from the latest release at the [release page](https://github.com/hansenjn/FreQ/releases).

<p align="center">
   <img src="https://user-images.githubusercontent.com/27991883/205504139-b05bc773-e2dc-4179-bc84-4730337e2667.PNG" width=500>
</p>

- Launch ImageJ and install the plugins by drag and drop into the ImageJ window (red marked region in the screenshot below) 
<p align="center">
   <img src="https://user-images.githubusercontent.com/27991883/201358020-c3685947-b5d8-4127-88ec-ce9b4ddf0e56.png" width=500>
</p>

- Confirm the installations by pressing save in the upcoming dialog(s).
<p align="center">
   <img src="https://user-images.githubusercontent.com/27991883/205504205-30fb80b0-cae0-4988-8fac-a87b3ae2210f.png" width=500>
</p>

- Next, ImageJ requires to be restarted (close it and start it again)

- You can now verify that FreQ is installed: Verify that the menu entry Plugins > JNH > FreQ is available.

<p align="center">
   <img src="https://user-images.githubusercontent.com/27991883/205504065-7c6a17ee-4586-43d4-8ebf-b227d268f2fc.png" width=450>
</p>

## 3. Before FreQ Analysis: [Optional] Drift-Correction

If you see substantial x,y drift of your sample, this would falsify your frequency estimates since pixels do not match to the same tissue/sample position across all time points. In this case, you should apply pre-processing with an image registration tool, in which you align the images of subsequent time frames.

To correct small drifts, we suggest using an ImageJ plugin called ‘‘MultiStackReg’’ by Brad Busse prior to CBF analysis. The MultiStackReg plugin is an adaptation of another ImageJ plugin called ‘‘TurboReg’’ (http://bigwww.epfl.ch/thevenaz/turboreg/, Thevenaz et al., 1998), which also needs to be installed. 

### Installing MultiStackReg

The easiest way to install this plugin is as follows through the update manager:

- Go to the menu entry `Help > Update` in your FIJI. 
<p align="center">
   <img src="https://user-images.githubusercontent.com/27991883/205484552-b4161f8d-e4e6-4513-8d20-a5f5f3791cf6.png" width=400>
</p>

- A dialog pops up that loads update site information - wait for it to complete.
<p align="center">
   <img src="https://user-images.githubusercontent.com/27991883/205484622-704c0546-ae06-4858-8b0d-89be969f5770.png" width=300>
</p>

- When it completed it will automatically close and open the following dialog (note that if you haven't updated your FIJI for a long time here may be a lot of updates listed - this is no problem you can just update everything along with installing FreQ so just continue with the following descriptions).

<p align="center">
   <img src="https://user-images.githubusercontent.com/27991883/205484704-8786306c-7ce0-41d0-8967-167a7c461cbc.png" width=500>
</p>

- Press OK in the "Your ImageJ is up to date"-message (if the message is displayed)

- Click "Manage Update Sites". This will open another dialog, in which you need to check the Multi-Stack-Reg update site (you find it by scrolling down). Afterwards, press "Apply & Close".

<p align="center">
   <img src="https://github.com/user-attachments/assets/f74e7003-ddb4-4450-82a1-eb1eda13259e" width=600>
</p>

- Now, in the original update dialog you will see new modules added for installation. Click "Apply Changes".
<p align="center">
   <img src="https://github.com/user-attachments/assets/100fd4ef-cbc9-41ab-b421-51b61632972b" width=400>
</p>

- The installation process may take some time, depending on the download speed. The installation process terminates with the following dialog:
<p align="center">
   <img src="https://user-images.githubusercontent.com/27991883/205484904-7c6cc745-28d9-449e-8c8d-8bae4bb064c7.png" width=400>
</p>

- Restart FIJI/ImageJ

### Using MultiStackReg to correct drift

- Open your image sequence as a time-lapse stack.

- Go to menu entry `Plugins > Registration > MultiStackReg`

- By default, your stack will be selected as Image 1 and the option "Align". What you need to choose is how the stack should be aligned. The plugin offers four options: Translation, Rigid Body, Scaled Rotation, Affine. Each option aligns your images in a different way.

<p align="center">
   <img width="307" height="388" alt="image" src="https://github.com/user-attachments/assets/480d6d25-ae41-4f13-86f8-3f35ba77e3c1" />
</p>

- You need to select the most suitable option (below is a detailed explanation on which option is best). Then proceed with clicking "OK". Don't move anything with your mouse and just wait. You will see how MultiStackReg aligns your image and during that process you should not touch FIJI or the image window. You will see the stack bar on the bottom moving from left to right. When MultiStackReg is done, it will not move any more. Wait for this to happen.

- Validate your image (see below) and save it: `File > Save As ... > Tif ...`

- Then you can proceed to FreQ analysis.

### Choosing the Right Transformation Method in MultiStackReg

MultiStackReg offers four transformation methods, each correcting different types of movement, and here we explain what they do and what they do not do.

_1. Translation_

* What it corrects: Pure X and Y shifts (sliding movement)
* What it does NOT correct: Rotation, scaling, or tilting
* Use when: Your sample only drifts sideways/up-down
* Preserves: All distances and angles in the image
* Recommended for: Most ciliary beating analyses (simplest, no image distortion)
* Visual example:
```
Frame 1:  [Sample]
Frame 2:    [Sample]  ← shifted right
Frame 3:      [Sample]  ← shifted right again
After correction: All frames aligned
```

_2. Rigid Body_

* What it corrects: Translation (X,Y shifts) + Rotation
* What it does NOT correct: Scaling or tilting
* Use when: Your sample drifts AND rotates slightly
* Preserves: All distances (but angles may change)
* Example: Sample rotates a few degrees during acquisition
* Visual example:
```
Frame 1:  [Sample]
Frame 2:     [Sample]  ← shifted + rotated 5°
After correction: Aligned and de-rotated
```

3. Scaled Rotation

* What it corrects: Translation + Rotation + Uniform scaling
* Does NOT correct: Non-uniform stretching (affine shear)
* Use when: Sample appears to zoom in/out slightly (Note: this does typically not happen in microscopy unless your sample starts tilting during acquisition)
* Preserves: Shapes (but sizes may change)
* ⚠️ Caution: Changes pixel distances - use carefully for quantitative analysis where distance and scales matter
* Visual example:
```
Frame 1:  [Sample]
Frame 2:  [Sample]  ← slightly larger + rotated
After correction: Rescaled to match original size
```

_4. Affine_

* What it corrects: Translation + Rotation + Scaling + Shearing (tilting)
* Most flexible transformation
* Use when: Sample has complex distortions (e.g., perspective changes, stretching; Note: This does typically not happen in microscopy unless your sample starts tilting during acquisition))
* Preserves: Parallel lines (but angles and distances may change)
* ⚠️ Warning: Can significantly distort the image - use only if necessary
* Visual example:
```
Frame 1:  [Sample]
Frame 2:  [Sample]  ← shifted + rotated + stretched diagonally
After correction: De-warped to match original geometry
```

_**Recommendation for FreQ Analysis:**_

Start with Translation - it's the safest option because:
* ✅ No image distortion
* ✅ Preserves accurate pixel-to-pixel relationships
* ✅ Maintains quantitative accuracy
* ✅ Sufficient for most stable microscopy setups

Only use other methods if:
* Translation alone doesn't eliminate drift
* You observe rotation or scaling in your videos
* You accept that distance measurements may be affected

Important Notes:
* ⚠️ After registration, always visually verify:
   * Pick 2-3 recognizable features in your image
   * Move through the time-lapse frame-by-frame by dragging the window bar on bottom
   * Confirm these features stay at the same pixel position
   * Check that features don't change shape or rotate (unless using Rigid Body/Affine)

* ⚠️ Z-drift cannot be corrected by MultiStackReg:
   * If features go in/out of focus, registration won't help
   * Consider discarding these recordings

* ⚠️ Save your registered stack before running FreQ: FreQ cannot analyze unsaved modified images.


## 4. FreQ Analysis Pipeline (and how to set parameters)
FreQ processes your data through several stages, which we explain in more detail below.

<p align = center>
Time-lapse Image<br>
       ↓<br>
[1] Pixel-by-pixel FFT<br>
       ↓<br>
[2] Power spectrum generation<br>
       ↓<br>
[3] Background subtraction (optional)<br>
       ↓<br>
[4] Peak detection & frequency extraction<br>
       ↓<br>
[5] Signal region detection and filtering (optional)<br>
       ↓<br>
[6] Combining results into output parameters and visualizations
</p>

#### Step 1: Pixel-by-Pixel FFT

For every pixel in your image, FreQ:
* Extracts the intensity values across all time points
* Apply FFT to convert time series into a power spectrum, showing which frequencies are present and how prominent they are.

#### Step 2: Power Spectrum Smoothing
Raw power spectra can be noisy. And from noisy power spectra, it is hard to accurately detect the "highest" peak. Most commonly for biological images there is a slight frequency variation, which results in frequency peaks not being as sharp but a bit blurred. Smoothing the power spectrum with a sliding window helps to find the most representative frequency peak. The sliding window method works as follows: The power for each frequency in the power spectrum is recalculated by averaging the power at the position and the power at the neighboring positions, resulting in smoothing.

_**Parameter in FreQ**_: 
`Sliding window to smooth power spectrum (Hz)`

* A Larger window = smoother spectrum, but less precise peak detection
* Set to 0.0 to disable smoothing
* Recommended starting value: 5 Hz for ciliary beating

#### Step 3: Background Detection and Removal (Optional)

_Why remove background?_
* Non-beating regions still show low-level spectral noise
* This noise can obscure and disturb real signal detection (especially if you will later focus on the whole image beat frequency and not focus on individual patches)
* Background removal improves signal-to-noise ratio: If FreQ knows what the background pixels are, it can subtract a baseline frequency spectrum from the signal region and better detect the dominant frequency. Often there is some inherent high-frequency noise just from the camera overlaying the real signals. This method will allow avoid that this is detected as dominant frequency.

_How it works:_
* FreQ identifies the X% of pixels with lowest overall spectral power
* Calculates mean + SD of their spectra
* Defines threshold: background = mean + (fold × SD)
* Subtracts this threshold from all spectra
* Anything below zero is set to zero

_**Parameter in FreQ**_: 

`Percent of lowest-power pixels`:
* Determines the % of pixels in the image that will be used for background estimation
* Default: 20%
* Increase if you have large non-beating regions
* Decrease if most of your image shows beating
* ⚠️ Caution: If your entire field of view shows ciliary beating, disable this feature entirely or use a percentage value that corresponds to the percentage of your image that is not covered by cilia in all images in your data set.

`Fold SD used to calculate power threshold`:
* Determines how to estimate the background based on the variation in background pixels
   * 1.5 SD → False Discovery Rate ~4.4%
   * 2.0 SD → FDR ~1.7%
   * 2.5 SD → FDR ~0.5%
   * 3.0 SD → FDR ~0.1%
* Higher values = more conservative = fewer false positives but risk of not detecting the positives.

#### Step 4: Peak Detection & Frequency Extraction
FreQ identifies the two highest peaks in each pixel's spectrum (primary and secondary frequencies). However, to avoid that too low or too high frequencies are detected, the user can limit the acceptable range.

_Why limit the frequency range?_
* Low-frequency limits:
  * Uncorrected drift could appear as very low frequency oscillations (1-3 Hz)
  * FFT naturally shows high amplitudes at very low frequencies, depending on the duration of your recording
  * Short recordings cannot reliably detect slow oscillations
  * A recording should complete at least a few cycles of the lowest frequency you want to detect
  * Example: If you have 200 frames of recording at 200 frames / second of recording frequency, you would see only one completed cycle of a 1 Hz oscillation.
* High-frequency limits:
  * Nyquist theorem dictates that you cannot detect frequencies > (recording frame rate / 2): You can imagine this as if you need to see each oscillation at least ones as high and low intensity of your pixel. This is however really the limit, you should aim at rather recording each oscillation several times (e.g., 4 times would mean: frequencies > (recording frame rate / 2))
  * Electrical noise often appears at 50/60/100 Hz, which is why we want to exclude these frequencies
  * High frequencies are most likely biologically implausible for cilia (typical range: 5-50 Hz)

_**Parameters in FreQ**_:

`Min accepted frequency (Hz)`:
* Recommended: 5-10 Hz for ciliary beating
* How to decide: Max of biological minimum or 2/recording_duration

`Max accepted frequency (Hz)`:
* Recommended: (Frame rate / 2) × 0.8 (safety margin)
** For 100 fps: use ~40 Hz
** For 200 fps: use ~80 Hz
* Humans/Mice: Cilia typically don't beat faster than about 40 Hz so even with super high frames/sec recordings, you don't need to go higher and may get cleaner results by working with a lower max accepted frequency (e.g., 80/90 Hz or maybe even just 50 Hz).

#### Step 5: Signal region detection and filtering (Optional)

This filtering aims to identify which pixels show real periodic activity vs. noise. 

Since beating cilia typically strike over several adjacent pixels during their periodic movement, signal from cilia will appear in patches of similar main beating frequency. By contrast, detection noise will appear as noise with varying intensity in adjacent pixels. Since FreQ now has a value for the main beating frequency from each pixel (from Stage 4), FreQ can now discern signal and noise using a Local Standard Deviation Filter, as follows:
* The filter examines 3×3 pixel neighborhoods
* Calculates SD of frequencies in that region
* If SD < threshold → likely coherent beating → mark as signal
* If SD > threshold → likely noise/non-beating → exclude

**_FreQ Parameters_**:

`Extract signal regions using local SD filter` (checkbox): Enable to filter out noisy/non-beating regions

`Local SD filter - SD threshold`: Maximum allowed standard deviation in local region to be considered signal.
* Default: 3.0 Hz
* Lower values = stricter filtering (fewer pixels accepted)
* Higher values = more permissive (more pixels accepted)

`Local SD filter - Increase range`
* If checked: uses 3×3 kernel + 4 additional diagonal neighboring pixels (13 total)
* If unchecked: uses only 3×3 kernel (9 pixels)
* Larger range = more stable estimation

#### Step 6: Combining results into output parameters and visualizations

FreQ automatically generates a number of output files, such as maps that visualize frequency patches in the images and their frequencies. At the end, FreQ also generates summary statistics like the mean main frequency in the image. You can further refine such summary statistics to a region of interest that you can select right after starting FreQ by drawing on the image. To do so you need to check the box `Report results for ROI set by user` in the main settings. In turn, FreQ will also summarize statistics only for the pixels within the ROI.

To get a comprehensive overview on output parameters, please see chapter X.

## 5. Output Parameters

FreQ generates multiple output files for each analyzed image, all saved in the same directory as your input file. 

Below is a complete list of outputs with descriptions and further down, the Summary statistics output parameters are described in more detail.

### Complete Output File List

Before we dive into the exact output files, here is a list of file-naming conventions for your reference:

Suffixes:
- `_c` = **Corrected** (after background removal and signal filtering)
- `_w` = **Whole image** results
- `_r` = **ROI** results (only appears if ROI analysis was enabled, see explanation above under Chapter 5 > Step 6)

Abbreviations:
- `f1` = Primary (1st highest) frequency
- `f2` = Secondary (2nd highest) frequency  
- `f1p` = Power at primary frequency
- `f2p` = Power at secondary frequency
- `psw` = Power spectrum, whole image
- `psr` = Power spectrum, ROI
- `bg` = Background

File formats:
- `.png` = Images/plots for visualization
- `.txt` = Tab-delimited text files (import to Excel/MATLAB/Python)
- `.tif` = Binary masks (can be opened in ImageJ)
- `.roi` = ImageJ ROI format

Now let's go through the files by groups.

#### Main Results Files (Txt files with values)

| File Name | Format | Description |
|-----------|--------|-------------|
| `<InputFileName>_Cil.txt` | Text | Main comprehensive results file with all parameters, statistics, and data tables |
| `<InputFileName>_Cil_1w.txt` | Text | Single-row summary of whole-image results (for easy spreadsheet import) |
| `<InputFileName>_Cil_1r.txt` | Text | Single-row summary of ROI results (only generated if ROI analysis enabled) |

The `<InputFileName>_Cil.txt` file is organized into the following sections:
1. **Header Information**: Saving date and Starting date (allowing you to see how long processing took, if relevant), Image name.
2. **Analysis Parameters**: A list of the FreQ settings parameters that you selected and what values you selected.
3. **Results (for entire image)**: Summary statistics for entire image (see below on detailed output parameters)
4. **Assembled Power Spectrum (APS) in entire image** The assembled power spectrum for the entire image. 
   - This is the **mean** (average) of all pixel power spectrums across all signal pixels
   - For each frequency bin, the power values from all signal pixels are averaged
   - This represents the overall frequency signature of your sample: If you have multiple patches in your image with different frequencies you will see multiple frequencies as peaks in your APS. The more heterogeneous beating frequencies are in the image the wider of a peak you will see.

5. **Result (for selected ROI)**: If ROI analysis was enabled, you get summary statistics for the pixels in the ROI only here.
6. **Assembled power spectrum (APS) in Roi** If ROI analysis was enabled, you get the APS for pixels in the ROI only here.
7. **Background Power Spectrum**: If background removal was enabled, you could derive here what was determined as a Background Spectrum.
8. **Footer**: Details the plugin version, generation data, a link to this github repository, and limitations.

#### Frequency Maps

For the Primary Frequency, you find the following maps:

| File Name | Format | Description |
|-----------|--------|-------------|
| `<InputFileName>_Cil_f1.png` | Image | Color-coded map of primary frequency (raw, before filtering) |
| `<InputFileName>_Cil_f1.txt` | Text | Numerical data table of primary frequencies (raw) = the map as exact values |
| `<InputFileName>_Cil_f1_c.png` | Image | Color-coded map of primary frequency (corrected, after background removal & signal filtering) |
| `<InputFileName>_Cil_f1_c.txt` | Text | Numerical data table of primary frequencies (corrected) = the map as exact values |

Analogously, we provide the same for the Secondary Frequency.

| File Name | Format | Description |
|-----------|--------|-------------|
| `<InputFileName>_Cil_f2.png` | Image | Color-coded map of secondary frequency (raw) |
| `<InputFileName>_Cil_f2.txt` | Text | Numerical data table of secondary frequencies (raw) |
| `<InputFileName>_Cil_f2_c.png` | Image | Color-coded map of secondary frequency (corrected) |
| `<InputFileName>_Cil_f2_c.txt` | Text | Numerical data table of secondary frequencies (corrected) |

For Primary and Secondary Frequency, you can also see the power of the primary/secondary frequency peaks as color-coded maps:

| File Name | Format | Description |
|-----------|--------|-------------|
| `<InputFileName>_Cil_f1p.png` | Image | Color-coded map of power at primary frequency (raw) |
| `<InputFileName>_Cil_f1p.txt` | Text | Numerical data table of the map showing power at primary frequency (raw) |
| `<InputFileName>_Cil_f1p_c.png` | Image | Color-coded map of power at primary frequency (corrected) |
| `<InputFileName>_Cil_f1p_c.txt` | Text | Numerical data table of the map showing power at primary frequency (corrected) |
| `<InputFileName>_Cil_f2p.png` | Image | Color-coded map of power at secondary frequency (raw) |
| `<InputFileName>_Cil_f2p.txt` | Text | Numerical data table of power at secondary frequency (raw) |
| `<InputFileName>_Cil_f2p_c.png` | Image | Color-coded map of power at secondary frequency (corrected) |
| `<InputFileName>_Cil_f2p_c.txt` | Text | Numerical data table of power at secondary frequency (corrected) |


#### Signal Detection Maps
Binary mask images: white = signal, black = excluded.

| File Name | Format | Description |
|-----------|--------|-------------|
| `<InputFileName>_Cil_signal.tif` | Image | Binary image showing signal regions (before background removal, based on power threshold only); See Chapter 4, Step 3. |
| `<InputFileName>_Cil_signal_c.tif` | Image | Binary image showing final signal regions (after additional signal-region filter step); See Chapter 4, Step 5. |

#### Frequency Distribution Histograms

| File Name | Format | Description |
|-----------|--------|-------------|
| `<InputFileName>_Cil_f1_hist.png` | Image | Histogram plot of primary frequency distribution across pixels (whole image) |
| `<InputFileName>_Cil_f1_hist.txt` | Text | Numerical data underpinning frequency histogram (whole image) |
| `<InputFileName>_Cil_f1_hist_r.png` | Image | Histogram plot of primary frequency distribution across pixels (ROI only, if ROI analysis enabled) |
| `<InputFileName>_Cil_f1_hist_r.txt` | Text | Numerical data underpinning frequency histogram (ROI only, if ROI analysis enabled) |

Example Frequency Histogram Outputs:

<table>
  <tr>
    <td colspan="2" align="center">
      <b>Example 1: Clean, Homogeneous Sample</b>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <b>Whole Image - Frequency Histogram</b><br>
      <code>_Cil_f1_hist.png</code><br><br>
      <img width="400" alt="Frequency histogram for whole image" src="https://github.com/user-attachments/assets/2e317acf-af28-48f3-bd95-871b9a525578" /><br>
      <i>Distribution of primary frequencies across all signal pixels in the entire image. The red vertical line indicates the median frequency.</i>
    </td>
    <td width="50%" align="center">
      <b>ROI - Frequency Histogram</b><br>
      <code>_Cil_f1_hist_r.png</code><br><br>
      <img width="400" alt="Frequency histogram for ROI" src="https://github.com/user-attachments/assets/09bab5bb-9503-4c79-8713-aa8c10e01a47" /><br>
      <i>Distribution of primary frequencies for pixels within the user-defined ROI only. Shows similar distribution to whole image, indicating ROI is representative.</i>
    </td>
  </tr>
  <tr>
    <td colspan="2" align="center">
      <br><b>Example 2: Less clean sample with some high-frequency artifacts and harmonics present<br>(But still usable if focusing on primary frequency determination)</b>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <b>Whole Image - Frequency Histogram</b><br>
      <code>_Cil_f1_hist.png</code><br><br>
      <img width="400" alt="Frequency histogram with minor artefacts" src="https://github.com/user-attachments/assets/e24b8bc0-f4f9-403c-999c-cc2959d35f60" /><br>
      <i>Main peak is wide, at ~22 Hz (2865 pixels)<br>⚠️ Secondary peaks at 42 Hz, 57 Hz, 67 Hz (though 42 and 67 are close to harmonics of 22)<br>⚠️ Small low-frequency tail (12 Hz: 329 pixels)</i>
    </td>
    <td width="50%" align="center">
      <b>ROI - Frequency Histogram</b><br>
      <code>_Cil_f1_hist_r.png</code><br><br>
      <img width="400" alt="ROI histogram with minor artefacts" src="https://github.com/user-attachments/assets/89a84d6e-7073-40ba-b931-2d5ea0320c13" /><br>
      <i>Main peak at ~22 Hz (1029 pixels)<br>Clear secondary peak at 42 Hz (157 pixels) and tertiary peak at 67 Hz<br>⚠️ Smaller peak at 47 Hz (can be harmonics)</i>
    </td>
  </tr>
</table>

Interpreting Frequency Histograms:
- Shape of distribution:
    - _Confined narrow peak (Example 1)_: Homogeneous beating across the sample
    - _Single broad peak_: Some frequency variability but one dominant population
    - _Multiple peaks (Example 2)_: Distinct subpopulations with different beating frequencies.
      - If multiple (~2×, ~3×, ...) main frequency (e.g., main = 22 Hz, secondary = 42-47 Hz, tertiary = 66 Hz; Example 2): Likely **harmonics** from non-sinusoidal beating, Common when cilia have distinct power and recovery strokes
      - If at unrelated frequencies (e.g., 57 Hz when main = 22 Hz): May indicate noise detected as signal or heterogeneity if multiple of a secondary frequency that is not harmonic to primary frequency; check frequency maps if true heterogeneity.
    - _Flat/uniform_: No clear dominant frequency - problematic, check data quality

- Key features to observe:
    - _Median line (red)_: Most robust measure of central tendency (20.8 Hz in whole image example)
    - _Spread_: Wider distribution indicates more heterogeneous beating
    - _Symmetry_: Skewed distribution suggests outliers (faster or slower subpopulations)
    - _Bin size_: Set in FreQ parameters (Output settings: `Bin size`, default 5 Hz bins like in above examples) - affects visualization smoothness

- Comparing whole image vs ROI:
   - Large differences could suggest spatial heterogeneity or biased ROI selection
   - In Example 1, both histograms show similar shape and median but you can see that the roi histogram is a bit more confined, which is  because we encircled a clear frequency patch. This indicates the ROI is representative of the overall sample. 
   - In Example 2, the ROI histogram's major peak is more confined. The difference between whole image and ROI (where we encircled a few frequency patches) indicates that the frequency patches in the whole image might show variable frequencies - more heterogeneity than in Example 1. We should explore the frequency map.


- Quality checks:
   - ✓ Clear peak well within frequency limits (5-90 Hz range in this example)
   - ✓ Relatively narrow distribution suggests good signal quality
   - ⚠️ Peaks at the minimum or maximum frequency limits suggest filtering may be affecting results
   - ⚠️ Very broad distribution (SD >10 Hz) warrants inspection of frequency maps for artifacts or whether this is true heterogeneity
   - Quality conclusions for above examples:
      - Example 1: Clean detection of a primary beat frequency across the image and field of view.
      - Example 2: Detection of a primary beat ferquency is clean but the histogram also reveals some noise. Potentially, adjusting the noise filtering settings can help detect this more cleanly. But most higher frequencies come from higher harmonics and, given that we clearly detect the primary frequency, the analysis result is good enough as is, if we are focusing on primary beat frequency.

#### Power Spectrum Plots

| File Name | Format | Description |
|-----------|--------|-------------|
| `<InputFileName>_Cil_psw.png` | Image | Assembled power spectrum for whole image (raw) |
| `<InputFileName>_Cil_psw_c.png` | Image | Assembled power spectrum for whole image (corrected, with primary/secondary peaks marked) |
| `<InputFileName>_Cil_psr.png` | Image | Assembled power spectrum for ROI (raw, only if ROI analysis enabled) |
| `<InputFileName>_Cil_psr_c.png` | Image | Assembled power spectrum for ROI (corrected, with primary/secondary peaks marked, only if ROI analysis enabled) |
| `<InputFileName>_Cil_bg_avg.png` | Image | Plot of average background power spectrum (only if background removal enabled) |
| `<InputFileName>_Cil_bg_sd.png` | Image | Plot of standard deviation of background power spectrum (only if background removal enabled) |


Key Features to Observe:

- In Power Spectrum Plots (_psw, _psr):
   - X-axis: Frequency in Hz
   - Y-axis: Power in decibels (dB)
   - Peak detection: Vertical lines mark detected primary and secondary frequencies
   - Legend: Shows colors to distinguish between corrected APS and peak markers
   - Comparison: Raw vs. corrected shows effect of background removal
- In Background Plots (_bg_avg, _bg_sd):
   - Purpose: Shows what FreQ considers "noise"
   - Average plot: Baseline spectral noise level
   - SD plot: Variability in noise; higher SD = less consistent background. In the second example below, you can see that the higher frequency (considered secondary frequency) has a high SD, which is likely because it reflects more often second harmonics in pixels which happens, when multiple cilia strike across the same point after each other.
   - Usage: Threshold = avg + (fold × SD) - pixels above this are considered signal
- Quality Checks:
   - ✓ Clear, sharp peaks indicate regular, synchronized beating
   - ✓ Background should be relatively flat and low (but you can see here in our example there is a lot of background oscillations, which is not uncommon)
   - ⚠️ Multiple peaks may indicate subpopulations or higher harmonics from a non-sinusoidal oscillation (which is pretty common, especially if you have a power and recovery stroke beating)
   - ⚠️ High background peaks at specific frequencies suggests electrical devices that make oscillations on your microscope table (check 50/60/100 Hz)

Example Power Spectrum Outputs:

_Comparing clean vs. complex spectra to help interpret your results:_

<table>
  <tr>
    <td width="50%" align="center">
      <b>✓ Example 1: Clean Sample</b><br>
      <i>Ideal spectral characteristics</i>
    </td>
    <td width="50%" align="center">
      <b>⚠️ Example 2: Complex Sample</b><br>
      <i>Harmonics and elevated background</i>
    </td>
  </tr>
  <tr>
    <td colspan="2" align="center">
      <b>Whole Image - Raw Power Spectrum</b> <code>_Cil_psw.png</code>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img width="400" alt="Raw power spectrum - clean example" src="https://github.com/user-attachments/assets/901213f6-9fbc-4c13-aee6-2f718eaec876" /><br>
      <i>✓ Lower background noise<br>✓ Clear dominant peak<br>✓ Minimal high-frequency content</i>
    </td>
    <td width="50%" align="center">
      <img width="400" alt="Raw power spectrum - complex example" src="https://github.com/user-attachments/assets/2749b1f1-089a-4a5c-8dab-2a5633aca00e" /><br>
      <i>⚠️ Elevated background across frequencies<br>⚠️ Multiple visible high-frequency peaks<br>⚠️ Less distinct primary peak</i>
    </td>
  </tr>
  <tr>
    <td colspan="2" align="center">
      <b>Whole Image - Corrected Power Spectrum</b> <code>_Cil_psw_c.png</code>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img width="400" alt="Corrected power spectrum - clean example" src="https://github.com/user-attachments/assets/4d13367c-02cc-496f-b6cf-6945d62bc9ed" /><br>
      <i>✓ Defined primary peak (indicating some frequency variability across image as being a wide peak)<br>✓ Minimal competing peaks (but a small second harmonics peak)<br>✓ Clean baseline after correction</i>
    </td>
    <td width="50%" align="center">
      <img width="400" alt="Corrected power spectrum - complex example" src="https://github.com/user-attachments/assets/eb187ac3-984c-4c4b-b962-83ac395dcb8a" /><br>
      <i>Primary at 22.1 Hz and clear harmonic at 44.2 Hz (2× primary)<br>After correction all but the primary peak disappeared indicating that the rest was probably noise (or this could happen if you have too stringent filtering settings - but you can validate what was excluded from the frequency map, comparing to what you see in the video).</i>
    </td>
  </tr>
  <tr>
    <td colspan="2" align="center">
      <b>ROI - Raw Power Spectrum</b> <code>_Cil_psr.png</code>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img width="400" alt="ROI raw power spectrum - clean example" src="https://github.com/user-attachments/assets/8ca24a43-b166-49ca-8552-0446ceb9a82b" /><br>
      <i>✓ Clean spectrum similar to whole image<br>✓ Lower background</i>
    </td>
    <td width="50%" align="center">
      <img width="400" alt="ROI raw power spectrum - complex example" src="https://github.com/user-attachments/assets/f44f97ee-4c29-48ec-9b87-92fdb597e263" /><br>
      <i>⚠️ Similar complexity to whole image<br>⚠️ High background throughout spectrum<br><small>(Note: ROI set to signal-rich region)</small></i>
    </td>
  </tr>
  <tr>
    <td colspan="2" align="center">
      <b>ROI - Corrected Power Spectrum</b> <code>_Cil_psr_c.png</code>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img width="400" alt="ROI corrected power spectrum - clean example" src="https://github.com/user-attachments/assets/ff82fb1c-ab9f-4f2a-898c-8b9bf0583bca" /><br>
      <i>✓ Defined primary peak<br>✓ Minimal harmonic content<br>✓ Straightforward interpretation</i>
    </td>
    <td width="50%" align="center">
      <img width="400" alt="ROI corrected power spectrum - complex example" src="https://github.com/user-attachments/assets/7af8f8d4-60e4-47be-a627-9aa804cb8c35" /><br>
      <i>⚠️ Primary at 23.4 Hz, potentially harmonic at 44.2 Hz<br>⚠️ Multiple frequency components<br>⚠️ Heterogeneous or strong harmonics</i>
    </td>
  </tr>
  <tr>
    <td colspan="2" align="center">
      <b>Background - Average Power</b> <code>_Cil_bg_avg.png</code>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img width="400" alt="Background average - clean example" src="https://github.com/user-attachments/assets/7243b1f7-7a88-419a-ad68-d70071d8bc6f" /><br>
      <i>✓ Low, flat baseline<br>✓ Good signal-to-noise ratio</i>
    </td>
    <td width="50%" align="center">
      <img width="400" alt="Background average - complex example" src="https://github.com/user-attachments/assets/9cfc7369-432a-4ae1-a979-93a9b1744f67" /><br>
      <i>⚠️ Elevated baseline noise<br><small>(This can come from complex oscillations overlaying whole sample, such as from imaging system noise and/or from oscillations in out of focus planes)</small></i>
    </td>
  </tr>
  <tr>
    <td colspan="2" align="center">
      <b>Background - Standard Deviation</b> <code>_Cil_bg_sd.png</code>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img width="400" alt="Background SD - clean example" src="https://github.com/user-attachments/assets/bf79400b-d101-4fa1-a53c-c8fd6ca227cd" /><br>
      <i>✓ Lower SD overall</i>
    </td>
    <td width="50%" align="center">
      <img width="400" alt="Background SD - complex example" src="https://github.com/user-attachments/assets/18fde00c-6d2a-4724-b616-8c8c09684509" /><br>
      <i>⚠️ High SD at harmonic frequencies (~44 Hz)<br>indicating variable harmonic content in background (can be from out of focus beating that overlays - especially in a sample that is very 3D)</i>
    </td>
  </tr>
</table>

Comparing the Two Examples:

| Feature | ✓ Example 1: Clean | ⚠️ Example 2: Complex |
|---------|--------------------|-----------------------|
| **Primary peak** | Well-defined but wide, indicating different frequencies throughout image but around the same main frequency (standard for an image featuring many multiciliated cells that are not perfectly synchronized | Sharp peak but less distinct, competing nearby peaks |
| **Background level** | Low, flat baseline | Elevated, noisy baseline across all frequencies |
| **High-frequency content** | Minimal | Multiple peaks/harmonics (44 Hz = 2× primary) |
| **Spectral clarity** | Clear and straightforward | Requires more careful validation/interpretation |
| **Data quality** | Ideal for analysis ✓ | Still analyzable since primary frequency is detected but caution when looking into additional parameters |
| **Notes** | Beating frequency throughout sample has slight variability given a wide peak | Strong harmonics that we see may stem from overlapping cilia, off-focus content, angling of sample, sample being 3D and complex |


#### ROI Definition

| File Name | Format | Description |
|-----------|--------|-------------|
| `<InputFileName>_Cil_roi` | ROI | Saved ROI coordinates (only if ROI analysis enabled) - can be reopened in ImageJ by drag and drop into ImageJ. |


### Quick Reference: Which Files Should I Look At?

**For routine analysis:**
- ✓ `_Cil.txt` - Main results
- ✓ `_f1_c.png` - Frequency map (corrected) shows patches of beating frequency that likely each represent a single cell or few cells adjacent wiht same beating frequency.
- ✓ `_f1_hist.png` - Frequency distribution across your image in a histogram. If you see a high frequencies here that might mean you detect noisy pixels or your upper accepted limit (unless you could expect those high frequencies)
- ✓ `_psw_c.png` - Assembled power spectrum showing you ideally a peak that represents best what your average frequency in this cell population is (which is most often what you want to know).
- ✓ `_signal_c.tif` - Quality control mask to see whether signal detection works - Does the mask match the regions you identify as beating if 
you look at the video?

**Summarizing results from many images?**
If you used ROIs, copy the content from the `<InputFileName>_Cil_1r.txt` row by row into a spread sheet. Thereby you assemble a nice table of parameters. You can get the header for the table from the `<InputFileName>_Cil.txt` file, where the same table has a header. Or you can simply copy the following header to the top of your table:

```
image name	average freq (Hz)	median freq (Hz)	SD of freq (Hz)	min freq (Hz)	max freq (Hz)	lower freq in APS (Hz)	power of lower freq. in APS (dB)	higher freq in APS (Hz)	power of higher freq. in APS (dB)	COM of APS	primary freq in APS (Hz)	power of prim. freq. in APS (dB)	corrected power of prim. freq. in APS (dB)	secondary freq in APS (Hz)	power of sec. freq. in APS (dB)	corrected power of sec. freq. in APS (dB)	corr. sharpness of prim. freq. in APS (dB)	corr. sharpness of sec. freq. in APS (dB)
```

If you did not use the ROI analysis, you can do the same with the `<InputFileName>_Cil_1w.txt` files.

Even if you used the ROI analysis, you could consider looking into the `<InputFileName>_Cil_1w.txt` files as they might show how your ROI refinement (potentially biased by what you find important) differs from considering the whole image.

### Summary Statistics = Output Parameters explained

You find the following output parameters in the results files  `<InputFileName>_Cil.txt`, `<InputFileName>_Cil_1w.txt`, `<InputFileName>_Cil_1r.txt` and in the following sections we provide deep insights into how they are calculated and what they might mean:

* average freq (Hz)
* median freq (Hz)
* SD of freq (Hz)
* min freq (Hz)
* max freq (Hz)
* lower freq in APS (Hz)
* power of lower freq. in APS (dB)
* higher freq in APS (Hz)
* power of higher freq. in APS (dB)
* COM of APS
* primary freq in APS (Hz)
* power of prim. freq. in APS (dB)
* corrected power of prim. freq. in APS (dB)
* secondary freq in APS (Hz)
* power of sec. freq. in APS (dB)
* corrected power of sec. freq. in APS (dB)
* corr. sharpness of prim. freq. in APS (dB)
* corr. sharpness of sec. freq. in APS (dB)

Before we move on, we need to explain a key concept of "higher harmonics", which often appear as artefacts.

#### Understanding Harmonics in Ciliary Beat Analysis

**What are harmonics?**

Harmonics are mathematical artifacts that appear in Fourier analysis when a signal oscillates very regularly but not with a perfect sinusoidal oscillation shape. If cilia beat at a fundamental frequency *f* (e.g., 20 Hz), harmonics appear at integer multiples: 2*f* (40 Hz), 3*f* (60 Hz), etc. to refine the sinus into a different beating shape. These are not separate biological frequencies but rather mathematical representations of the non-sinusoidal shape of the beating pattern.

**Why do harmonics appear in ciliary beating?**

Cilia don't move in a perfect sine wave - they have distinct **power strokes** (fast, effective beat) and **recovery strokes** (slower return). This asymmetric, repetitive pattern creates a complex waveform. When FreQ performs FFT analysis, it decomposes this complex pattern reflected in pixel intensities into multiple sine waves: the fundamental frequency (the actual beat rate) plus harmonics (mathematical components needed to reconstruct the asymmetric waveform shape).

**In microscopy images:**
A beating cilium may change pixel intensity twice per beat cycle - once during the power stroke when it passes through the focal plane in one direction, and again during recovery when it returns. This "double flash" per cycle can create apparent oscillations at 2× the true beat frequency = the first harmonic frequency. Additionally, the sharp, non-sinusoidal transitions between power and recovery strokes naturally generate harmonic frequencies in the FFT spectrum, even though the cilium completes only one beat cycle per fundamental period.

It's important to consider that the fact that we look at pixels and not cilia itself can introduce additional harmonics due to the positioning of the pixel relative to the cilium. If a pixel is at a position where the cilium is early in the whole beating cycle of the cilium the time between forward and recovery stroke is likely longer than recovery and forward stroke, and thus automatically, higher harmonics underly the pixel oscillation to represent this kind of signal shape.

Also if you look at multi-ciliated cells, you can see higher harmonics due to multiple cilia passing by the pixel.

**How to identify harmonics:**

Harmonics appear at **exact integer multiples** of the primary frequency (2×, 3×, 4× the fundamental). They typically have **lower power** than the fundamental frequency and **very low or negative corrected power** after background subtraction. If your secondary frequency is approximately double your primary frequency (e.g., primary = 22 Hz, secondary = 44 Hz), it is almost certainly a harmonic and should **not** be reported as a separate biological frequency.

**Key takeaway:** Harmonics are normal mathematical features of FFT analysis, not separate biological signals. Only report a secondary frequency if it's NOT an integer multiple of the primary AND has substantial positive corrected power.

#### Pixel-Level Frequency Statistics

| Parameter | Calculation | When to Use | Advantage | Caution | Interpretation |
|-----------|-------------|-------------|-----------|---------|----------------|
| **average freq (Hz)** | Arithmetic mean of primary frequencies from all signal pixels:<br>`Σ(freq_i) / N` | General reporting of central tendency; comparing overall frequency between conditions | Simple, familiar metric; uses all data points | Sensitive to outliers; skewed by extreme values | If >> median: positive skew (few high outliers)<br>If << median: negative skew (few low outliers) |
| **median freq (Hz)** | Middle value of sorted primary frequencies from all signal pixels | **Recommended for reporting**; when outliers are suspected; non-normal distributions | Robust to outliers; represents "typical" frequency better | Doesn't include extreme values | The frequency that 50% of pixels beat faster/slower than<br>**Preferred over average for most applications** |
| **SD of freq (Hz)** | Standard deviation of primary frequencies:<br>`sqrt(Σ(freq_i - mean)² / (N-1))` | Measure of sample heterogeneity; comparing variability between conditions; essential for understanding data spread | Quantifies biological or technical variability; can indicate data quality | High SD may reflect biology OR technical issues | Coarse guidance: <3 Hz: homogeneous/synchronized<br>3-5 Hz: normal variability<br>5-10 Hz: moderate heterogeneity<br>>10 Hz: high heterogeneity (check for artifacts) |
| **min freq (Hz)** | Lowest primary frequency among all signal pixels (within accepted range) | Identifying slow-beating outliers; quality control | Shows lower bound of detected activity | Often represents outlier or edge pixel; may be artifact | Should be ≥ min accepted frequency parameter<br>If exactly at limit: filtering may have affected results or the methods to filter out noise could require fine tuning (but might not be better finetunable) |
| **max freq (Hz)** | Highest primary frequency among all signal pixels (within accepted range) | Identifying fast-beating outliers; quality control | Shows upper bound of detected activity | Often represents outlier, noise, or artifact | Should be ≤ max accepted frequency parameter<br>Should be < (frame_rate/2) due to Nyquist<br>If suspiciously high: verify it's not noise, eventually adjust max accepted frequency to be low and discard noise. |

---

#### Assembled Power Spectrum (APS) Metrics

**Note:** APS is the **average** of power spectra from all signal pixels, representing the overall frequency signature.

General Note on Power parameters: The power in the frequency spectrum is NOT directly related to a ciliary beating power. It is just a mathematical mixed measure of how clear/pronounced/regular the signal of oscillation is. Not recommended for biological conclusions!

| Parameter | Calculation | When to Use | Advantage | Caution | Interpretation |
|-----------|-------------|-------------|-----------|---------|----------------|
| **lower freq in APS (Hz)** | Smaller of the two highest peaks in the APS | When two distinct peaks exist; bimodal distributions | Identifies both modes in bimodal data | NOT necessarily the "primary" (highest power) frequency; naming can be confusing | If ≈ primary freq: main peak is at lower frequency<br>Compare power to determine biological relevance |
| **power of lower freq. in APS (dB)** | Raw power at lower freq position before background correction:<br>`10 × log10(power)` | Initial signal assessment; comparing to background | Shows total signal including background | Includes background noise; not comparable across different imaging conditions | Higher values (less negative) = stronger signal<br>Compare to background to assess quality |
| **higher freq in APS (Hz)** | Larger of the two highest peaks in the APS | When two distinct peaks exist | Identifies potential second population or harmonic | May be harmonic artifact if ≈2× or 3× primary freq | If ≈ 2×lower: harmonic (artifact)<br>If unrelated: possible second population<br>Check corrected power to verify significance |
| **power of higher freq. in APS (dB)** | Raw power at higher freq position before background correction | Assessing strength of second peak | Shows whether second peak is substantial | Includes background; harmonic peaks usually have lower power | If much lower than primary: likely not significant<br>Compare to primary to assess relative importance |
| **COM of APS** | Weighted average of spectrum:<br>`Σ(freq_i × power_i) / Σ(power_i)`<br>(0 to Nyquist freq) | Broad or multimodal spectra; complementary to peak detection | Captures overall spectral distribution; useful for diffuse peaks | Sensitive to high-frequency noise/tail; can be misleading with spectral tail | COM ≈ primary: narrow, well-defined peak<br>COM > primary: broad spectrum or high-freq tail<br>Large difference can suggest heterogeneous beating but can also stem from a beating with lots of higher harmonics;<br>check APS to see whether the tail is noisy or has higher harmonic frequencies |
| **primary freq in APS (Hz)** | Frequency with **highest power** in APS (within accepted range) | **Main result to report**; dominant frequency of sample | Represents most powerful/common frequency; averaged across all pixels reduces noise | Assumes unimodal distribution; may miss secondary populations | **THE most important frequency metric**<br>Usually = lower freq, but not always<br>Represents dominant beating frequency |
| **power of prim. freq. in APS (dB)** | Raw power at primary freq before background correction | Signal strength assessment; comparing between samples | Total signal strength | Includes background contribution; not ideal for cross-sample comparison | Higher = stronger signal<br>Compare to background for SNR<br>Use corrected power for better comparisons.<br>Note: lower power can also come from less regular beating. |
| **corrected power of prim. freq. in APS (dB)** | Background-subtracted power:<br>`10 × log10(raw_power - background)`<br>where background = `avg + fold×SD` | **Recommended for reporting**; comparing signal strength between samples/conditions | Removes baseline noise; more comparable across samples/sessions | Only available if background removal enabled; can be negative | **Signal above noise level**<br>Positive: signal > noise<br>Negative: signal < noise (weak/absent)<br>Higher = stronger true signal |
| **secondary freq in APS (Hz)** | Frequency with **second-highest power** in APS (within range) | Identifying second frequency population; checking for harmonics | May reveal biologically relevant subpopulation | Often a harmonic artifact; check relationship to primary | If ≈ 2×primary: harmonic (don't report)<br>If ≈ 3×primary: 2nd harmonic<br>If unrelated AND corrected power positive: true second population |
| **power of sec. freq. in APS (dB)** | Raw power at secondary freq before background correction | Initial assessment of second peak | Shows total power at second peak | Includes background; may overestimate significance | Compare to primary power<br>If much lower: likely not significant<br>Check corrected power for true assessment |
| **corrected power of sec. freq. in APS (dB)** | Background-subtracted power at secondary freq | **Critical for determining if secondary peak is real** | Reveals if peak is above noise | Can be negative (below noise) | **Negative: NOT a real signal**<br>Positive but low: weak secondary population<br>Similar to primary: strong bimodal distribution, but can still be just from higher harmonics. |
| **corr. sharpness of prim. freq. in APS (dB)** | Average absolute difference between primary peak and adjacent frequencies (in corrected spectrum):<br>`10 × log10(avg(│diff│))` | Assessing synchronization; comparing sample quality; identifying variable beating | Quantifies peak definition; indicates coordination of beating | Only available if background removal enabled; sensitive to frequency resolution | Very advanced parameter for people who know what they do. |
| **corr. sharpness of sec. freq. in APS (dB)** | Same as primary sharpness, but for secondary peak | Assessing whether secondary peak is well-defined | Helps distinguish real peaks from noise/artifacts | Only available if background removal enabled; sensitive to frequency resolution | Very advanced parameter for people who know what they do. |

### Metrics to Generally Avoid Overinterpreting

| Metric | Why Avoid | When It Might Be OK |
|--------|-----------|---------------------|
| `average freq` | Less robust than median; skewed by outliers | If you verify normal distribution |
| `min/max freq` | Extreme outliers; not representative | Only for quality control |
| `lower/higher freq` | Ambiguous naming; confusing; mostly for QC to see whether primary peak is also the lower frequency | Use primary/secondary instead |
| Raw powers (non-corrected) | Include background noise; not comparable | Internal calculations only |
| `secondary freq` with negative corrected power | Below noise level; artifact | Never report if corrected power < 0; requires considerations of harmonics |
| `COM` as primary result | Very little intuitive; sensitive to noise; convolution of many factors (harmonics, noise, actual higher heterogeneity) that are difficult to disentangle | can be a flag for one of the convoluted factors, but requires individual interpretation of video and power spectra by human to really see what is going on. |

---

### Example: Reading Your Results

From your example file:

| Metric | Value | Interpretation |
|--------|-------|----------------|
| median freq | 20.8 Hz | Typical ciliary beat frequency in this sample |
| average freq | 24.5 Hz | Mean is higher → some fast-beating outliers present |
| SD of freq | 11.3 Hz | High variability - heterogeneous sample or artifacts |
| primary freq in APS | 22.1 Hz | Dominant frequency when averaged across all pixels |
| corrected power | 2.75 dB | Moderate signal above noise |
| secondary freq | 44.2 Hz | Exactly 2× primary → **harmonic artifact** |
| corrected power (sec) | -1.03 dB | **Negative = below noise → DON'T REPORT** |
| sharpness (prim) | -6.06 dB | Broad peak → some frequency variation |

**Conclusion:** Report median (20.8 Hz) or primary (22.1 Hz) as main frequency, note high variability if relevant (SD=11.3 Hz), you can also visualize the high variability by showing the primary frequency map, and do NOT report secondary frequency as it's a harmonic artifact below noise level.

## 6. Advanced Plugin Use

FreQ can generate additional advanced outputs when you check **`Output complex maps (phase, com, ...)`** in the settings dialog. These outputs include:

- **Center of Mass (COM) frequency maps** - Mapping whether there are higher frequencies in the power spectrum (if you compare to primary/secondary frequency maps)
- **Phase maps** - Spatial phase relationships at primary/secondary frequencies
- **Fixed-frequency phase maps** - Phase measured at a single reference frequency across all pixels

⚠️ **CAUTION: These outputs require advanced interpretation and knowledge, and have significant limitations.**

### Should you use advanced outputs?

**You probably DON'T need them if:**
- ✓ You want to measure ciliary beat frequency (use standard outputs)
- ✓ You want to compare frequency between conditions
- ✓ You want to assess frequency heterogeneity

**You MIGHT find them interesting if:**
- You want to visualize beating directions
- You want to visualize metachronal wave patterns
- You're investigating ciliary coordination mechanisms
- You have theoretical/biophysical questions about synchronization
- **AND** you understand Fourier analysis and phase concepts

### ⚠️ Critical Limitations

1. **Phase analysis is frequency-dependent**: Only meaningful when comparing oscillations at the same frequency
2. **Phase ≠ biological coordination**: Phase patterns don't directly quantify synchronization
3. **2D imaging of 3D motion**: Important information is lost in projection
4. **Phase is not a validated "coordination score"**: They cannot reliably quantify "good" vs "poor" coordination
5. **Center of mass does not report beating heterogeneity**: The center of mass can give hints on whether there are substantial higher frequency peaks or a lot of noisy frequencies in the image by comparing to the primary/secondary frequency maps. The center of mass is determined by many factors (higher harmonics, noise, sample and beating angle, whole sample movement, etc.) and thus not a clear indicator.

### For Detailed Information

**If you need to use advanced outputs, please read our comprehensive guide:**

👉 **[Advanced Phase Analysis Guide]()** [Soon available here]

This detailed guide covers:
- What each advanced output file contains
- How phase maps are calculated
- Critical interpretation guidelines
- Why comparing coordination between samples is challenging
- Alternative approaches for quantifying coordination (e.g.,coherence analysis - not yet implemented in FreQ)

### File Reference
When advanced output is enabled, these additional files are generated:

| File Pattern | Description |
|--------------|-------------|
| `_com.png/txt` | Center of mass frequency maps |
| `_ph1.png/txt` | Phase at each pixel's primary frequency |
| `_ph2.png/txt` | Phase at each pixel's secondary frequency |
| `_ph_freq1_w.png/txt` | Phase at whole-image primary frequency (fixed reference) |
| `_ph_freq2_w.png/txt` | Phase at whole-image secondary frequency |
| `_ph_freq1_r.png/txt` | Phase at ROI primary frequency (if ROI enabled) |
| `_ph_freq2_r.png/txt` | Phase at ROI secondary frequency (if ROI enabled) |

**Important Notes:** 
- Only `_ph_freq` maps (fixed frequency) allow meaningful spatial phase comparisons across long distances but are limited to cases where the frequency is identical across the image.
- The `_ph1` and `_ph2` maps (phase of primary or secondary frequency) can only be informative to visualize the beating direction WITHIN a clearly identified frequency patch of same frequency (visible in `<InputFileName>_Cil_f1.png` or `<InputFileName>_Cil_f1.png maps`, respectively).

- **`_ph_freq` maps** (fixed frequency): Allow meaningful spatial phase comparisons across the entire image, but are only informative when most of the (or, ideally, the entire) image beats at the same frequency (verify by checking the frequency maps `_f1_c.png`).
- **`_ph1` and `_ph2` maps** (phase at each pixel's own primary/secondary frequency): Can visualize beating direction patterns WITHIN individual frequency patches (identifiable from `_f1_c.png` or `_f2_c.png`), but phase comparisons BETWEEN different frequency patches are not meaningful and the frequency patch needs to have the same frequency throughout the patch.

**For researchers interested in ciliary coordination:**
We strongly recommend considering **coherence analysis** that we described in:
> Ringers C, Bialonski S, et al. (2023). Novel analytical tools reveal that local synchronization of cilia coincides with tissue-scale metachronal waves. eLife. https://doi.org/10.7554/eLife.77701

This approach is more robust for quantifying coordination than phase maps alone. Coherence analysis is unfortunately not yet implemented in FreQ, but I would love to implement it when I get to it.

**Note:** Coherence analysis is not yet implemented in FreQ, but we plan to add it in a future release. If you need this functionality urgently, you may find the methods section in Ringers et al. (2023) with MatLab Scripts useful for implementation guidance.

### Example Use Case

**Visualizing beating direction in a frequency-homogeneous patch:**

1. Open `_f1_c.png` to identify regions with uniform frequency (e.g., 20 ± 2 Hz)
2. Open `_ph1_c.png` to visualize phase patterns within that region
3. Look for gradual color gradients → indicates wave propagation direction

❌ **Do not** compare phase colors between regions with different frequencies in `_f1_c.png`.

❌ **Don't do this:** 
"Sample A shows more organized phase patterns than Sample B, therefore Sample A has better coordination"

***

## 7. DISCLAIMER

**Important Notice:**

This wiki is provided as a resource to help users understand and apply the FreQ plugin effectively. While we have made every effort to ensure the accuracy and completeness of this documentation, we cannot guarantee that it is error-free or suitable for all experimental conditions.

**Please note:**
- This documentation is provided "as is" without warranty of any kind, either expressed or implied
- Users are responsible for validating that FreQ and its parameters are appropriate for their specific experimental setup and biological system
- We strongly recommend users to critically evaluate their results, perform appropriate quality controls, and validate findings using complementary methods when possible
- The interpretation of results requires careful consideration of the biological context and experimental conditions
- Parameter recommendations provided here are starting points based on our experience but may need optimization for your specific application

**For scientific publications:**
- Please cite the FreQ protocol paper (see Introduction section) when using FreQ in your research
- Document all parameter settings used in your analysis in your methods section
- Consider sharing your analysis parameters and representative data to ensure reproducibility

**Questions and Support:**
While we strive to provide helpful guidance, we cannot guarantee immediate responses to all support requests.

For questions or issues:
- First consult this wiki thoroughly
- Check the [GitHub Issues page](https://github.com/hansenjn/FreQ/issues) to see if your question has been addressed
- For new issues, submit as new [GitHub Issue](https://github.com/hansenjn/FreQ/issues)
- For new questions, you may contact jan.hansen [AT] uni-bonn.de

**License:**
The FreQ plugin is distributed under the GNU General Public License v3.0. See the [LICENSE](https://github.com/hansenjn/FreQ/blob/master/LICENSE) file in the repository for full details.

---

*Last updated: May 11, 2026*