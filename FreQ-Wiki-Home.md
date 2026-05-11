# ![FreQ](https://github.com/hansenjn/FreQ/blob/master/FreQ%20Logo%20Small.png?raw=true) Wiki

Welcome to the FreQ wiki!

This wiki was introduced in 2026 to provide insight, instructions, and examples on using FreQ for your own research data. The wiki is focused on the FreQ ImageJ plugin and it's intricacies. If you have questions about the general workflow, acquiring images, etc., you might find the protocol useful that we published FreQ in. Please cite this protocol, if you use FreQ:

> Jeong I, Hansen JN, Wachten D, Jurisch-Yaksi N. Measurement of ciliary beating and fluid flow in the zebrafish adult telencephalon. STAR Protoc. 2022 Jul 15;3(3):101542. doi: [10.1016/j.xpro.2022.101542](https://doi.org/10.1016/j.xpro.2022.101542)

## Table of Contents
1. [Introduction & Methodology](#introduction)
2. [Installation Guide](#installation)
3. [Before FreQ Analysis](): [Optional] Drift-Correction
4. [FreQ Analysis Pipeline](): How FreQ works step by step and how to set FreQ analysis parameters.
5. [Step-by-Step Tutorial](): To be developed ... coming soon ...
6. [Understanding Outputs](): To be developed ... coming soon ...
7. [Troubleshooting](): To be developed ... coming soon ...
8. [Advanced Topics](): To be developed ... coming soon ...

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


## 4 FreQ Analysis Pipeline (and how to set parameters)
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
Output of Results & Visualizations
</p>

#### Stage 1: Pixel-by-Pixel FFT

For every pixel in your image, FreQ:
* Extracts the intensity values across all time points
* Apply FFT to convert time series into a power spectrum, showing which frequencies are present and how prominent they are.

#### Stage 2: Power Spectrum Smoothing
Raw power spectra can be noisy. And from noisy power spectra, it is hard to accurately detect the "highest" peak. Most commonly for biological images there is a slight frequency variation, which results in frequency peaks not being as sharp but a bit blurred. Smoothing the power spectrum with a sliding window helps to find the most representative frequency peak. The sliding window method works as follows: The power for each frequency in the power spectrum is recalculated by averaging the power at the position and the power at the neighboring positions, resulting in smoothing.

_**Parameter in FreQ**_: 
`Sliding window to smooth power spectrum (Hz)`

* A Larger window = smoother spectrum, but less precise peak detection
* Set to 0.0 to disable smoothing
* Recommended starting value: 5 Hz for ciliary beating

#### Stage 3: Background Detection and Removal (Optional)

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

#### Stage 4: Peak Detection & Frequency Extraction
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

#### Stage 5: Signal region detection and filtering (optionalignal Region Extraction (Optional)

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

***

Wiki to be continued