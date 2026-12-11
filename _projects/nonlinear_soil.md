---
layout: page
title: Nonlinear Soil Response
description: Measuring how soil softens under earthquake-strength shaking, in the field instead of the lab
img: assets/img/nonlinear_soil_setup.svg
og_image: https://frederick-douglas-pearce.github.io/assets/img/nonlinear_soil-og.png
importance: 1
category: research
---

## Overview

Much of the world's population and infrastructure sits on soil, and soil changes what an earthquake does to the ground above it. Soft sediments trap seismic energy near the surface and ring at the resonance frequencies of the soil column, which can amplify shaking well beyond what nearby rock sites record. Under strong shaking the soil itself also changes: it softens, it absorbs more energy, and its resonance moves to lower frequencies. Recordings from large earthquakes, including the [1994 Northridge earthquake](https://doi.org/10.1038/37586), show amplification at soil sites shifting to lower frequencies during the main shock compared with small aftershocks at the same sites.

Engineers who predict that behavior take the soil's nonlinear properties almost entirely from laboratory tests on samples a few centimeters across. A lab sample can't reproduce the natural soil around it: the confining pressure that grows with depth, the layering, the water table, and wavelengths of meters to tens of meters.

This project carried the laboratory method out to the field. In August 2004, a 27-tonne-force vibrator truck shook a natural soil formation near Austin, Texas, at increasing strength, and an array of accelerometers beside it recorded how the soil responded. A homodyne analysis separated the response at each driving frequency from the harmonics the truck adds. The response shifted to lower frequencies as the shaking grew stronger, the same signature earthquake recordings show, and the shift persisted between receivers away from the truck. It came from the soil formation, not only from the contact between the truck and the ground.

I did all of the quantitative analysis, made every figure, wrote the write-up, and helped with the field work. The study was one of my general exam papers for the PhD qualifying exam at MIT, and it is written up in full as Appendix D of my [MIT PhD thesis](https://dspace.mit.edu/handle/1721.1/97259). It was published in the _Journal of Geophysical Research_ as [Johnson et al. (2009)](https://doi.org/10.1029/2008JB005832). The same truck was used that month in a companion experiment at Garner Valley, California, which measured surface-wave velocities instead, published as [Lawrence et al. (2008)](https://doi.org/10.1785/0120070124).

<div class="mt-5"></div>

## Why Soil Nonlinearity Matters During Earthquakes

| Effect                  | What happens in the soil                                                                                                                | Consequence for ground motion                                                                          |
| ----------------------- | --------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------ |
| **Resonance**           | Strong impedance contrasts (the soil-rock interface, the water table) trap seismic waves in the soil column                             | Shaking is amplified at one or more resonance frequencies of the site                                  |
| **Softening**           | Above a strain of about 10<sup>-6</sup>, the soil's microstructure begins to soften; its stiffness (modulus) drops as the shaking grows | Waves slow down and the site's resonance frequencies move lower                                        |
| **Damping**             | The soil's quality factor (Q) drops with amplitude, so each cycle loses more energy                                                     | Amplification drops, most at high frequencies                                                          |
| **Pressure dependence** | Softening is strongest where confining pressure is low, near the surface, and depends on grain size and water content                   | The nonlinear response varies with depth, so a single lab sample can't represent the whole soil column |

Site response models, the tools engineers use to predict shaking at a soil site, take modulus and damping curves measured in the lab and usually assume shear waves traveling straight up through flat layers. They don't model harmonic generation or nonlinear surface waves. The obstacle to better models has been a shortage of quantitative measurements of nonlinear soil response under natural conditions, at seismic wavelengths. This experiment was designed to produce them.

<div class="mt-5"></div>

## The Experiment

<div class="row mt-3">
    <div class="col-md-10 mx-auto">
        {% include figure.liquid loading="eager" path="assets/img/nonlinear_soil_setup.svg" class="img-fluid rounded z-depth-1" alt="Two panels. Left: S-wave velocity against depth, about 120 m/s at the surface, rising in steps to about 215 m/s by 7 m and jumping to about 670 m/s below 11 m. Right: a cross-section at the same depth scale with the vibrator plate at the surface, four receivers R1 to R4 in a line beside it, and horizontal lines marking layer boundaries at 2, 4.5, 7 (the water table) and 11 m; an inset map shows the plate, two source accelerometers on it and the receiver line." caption="The test site, redrawn from the thesis figure. (a) S-wave velocity with depth, modified from Kurtulus et al. (2005). (b) Source and receivers at the same scale: the vibrator's 2 × 2 m base plate (black square, with its two accelerometers in red) and receivers R1–R4 at 1.5 m spacing. Horizontal lines mark impedance contrasts at 2 m, 4.5 m, 7 m (the water table, dashed) and 11 m." %}
    </div>
</div>

**Site.** The Capitol Aggregates test site near Austin, Texas, has 11 m of young, unconsolidated river point-bar sediments, mostly non-plastic silt with some silty sand, over a soft shale. It was chosen because earlier work had already characterized it in detail, including an S-wave velocity profile with four impedance contrasts in the upper 11 m.

**Source.** The vibrator truck was T-Rex, one of the large mobile shakers of the National Science Foundation's Network for Earthquake Engineering Simulation (NEES). It delivers up to about 267 kN (27 metric tons-force) of vertical force through a 2 × 2 m base plate. A function generator controlled its frequency and drive level, and two accelerometers on the plate recorded the force it actually delivered to the ground.

**Receivers.** Four three-component strong-motion accelerometers (Kinemetrics K2, rated beyond 2 g), R1–R4, stood in a north–south line from the source at 1.5 m spacing, as close to the plate as possible to catch the largest motions. Each was anchored to a small concrete pad, about 0.35 m across and matched to the soil's density, so the pads followed the ground without changing it.

**Source protocol.** The shaking sequence borrows a laboratory technique, Nonlinear Resonance Ultrasound Spectroscopy (NRUS), which detects nonlinearity in a sample by tracking how its resonances move as the drive level rises:

| Parameter       | Value                                                                                     |
| --------------- | ----------------------------------------------------------------------------------------- |
| Frequency sweep | 201 discrete frequencies, stepping down from 50 Hz to 10 Hz in 0.2 Hz steps               |
| Dwell           | 40 cycles at each frequency, so the wavefield reaches a steady state before the next step |
| Drive levels    | 11 input voltages, from 0.2 V to 2.2 V in 0.2 V steps, a full sweep at each level         |
| Recording       | Source input, source output, and three components of every receiver, sampled at 200 Hz    |

Each of the 11 sweeps is the field-scale equivalent of one resonance scan of a lab sample. Comparing the sweeps with each other shows how the soil's response changes as the shaking grows. At the highest drive level the receivers recorded accelerations of up to about 7 m/s², roughly 0.7 g.

<div class="mt-5"></div>

## Separating the Signal: Homodyne Analysis

A vibrator truck isn't a clean source. When it shakes at one frequency it also shakes the ground at two, three and four times that frequency, especially near its low-frequency limit where it couples to the ground less efficiently. A simple band-pass filter can't remove those harmonics: every driving frequency at or below 25 Hz has at least one harmonic that falls inside the 10–50 Hz sweep band.

The fix is a homodyne analysis, the same idea as a lock-in amplifier in a physics lab. A short window (0.8 s) slides along each recording. At every window position, the recording is projected onto a cosine and a sine at each of the 201 driving frequencies, $$f_m$$, after the basis pair is made orthonormal. The amplitude at that frequency is

$$
\mathrm{RMS}_{m,w} = \sqrt{\frac{2}{J}\left[(\mathbf{x}_w \cdot \mathbf{I}_m)^2 + (\mathbf{x}_w \cdot \mathbf{Q}_m)^2\right]}
$$

where $$\mathbf{x}_w$$ is the windowed recording, $$J$$ its number of samples, and $$\mathbf{I}_m$$ and $$\mathbf{Q}_m$$ the cosine and sine basis vectors.

<div class="row mt-3">
    <div class="col-12">
        {% include figure.liquid loading="eager" path="assets/img/nonlinear_soil_homodyne.png" class="img-fluid rounded z-depth-1" alt="Three time-frequency panels, frequency 10 to 50 Hz against window time 0 to 300 seconds, on a blue-to-red scale. The left panel shows a single bright curve falling from 50 Hz to 10 Hz. The center and right panels show the same curve plus three fainter curves above it, the second, third and fourth harmonics." caption="Homodyne output at the lowest drive level for the source input (left), the source output (center) and the vertical component of receiver R2 (right). Each panel shows amplitude by window time and frequency, normalized from 0 (blue) to 1 (red). The function generator follows the sweep exactly; the truck's output and the ground motion add three fainter curves at 2, 3 and 4 times the driving frequency. Tracking only the driving frequency's curve leaves those harmonics out." %}
    </div>
</div>

Reading the amplitude off the driving frequency's curve once it settles gives one steady-state amplitude spectrum for each drive level: 11 spectra for the source and for every receiver component, each clean of the truck's harmonics.

<div class="mt-5"></div>

## Results

The truck's own output varies with frequency and drive level, so the receiver spectra on their own can't show what the soil is doing. Two kinds of amplitude ratio remove the source's imprint. The same kind of ratio is used to detect nonlinearity in earthquake recordings.

**Receiver / source ratios.** Dividing each receiver's spectrum by the source output spectrum leaves the response of the soil between the plate and that receiver, the field equivalent of the resonance curve of a lab sample. As the drive level rises, the peaks shift steadily to lower frequencies: the largest, between 40 and 50 Hz at the lowest drive level, move down by as much as 35%.

<div class="row mt-3">
    <div class="col-12">
        {% include figure.liquid loading="eager" path="assets/img/nonlinear_soil_peak_shift.png" class="img-fluid rounded z-depth-1" alt="Four line plots, one per receiver, of amplitude ratio against frequency from 10 to 50 Hz, each with a black, a blue and a red curve. In every panel the black curve peaks between about 40 and 45 Hz and the red curve peaks lower, between about 27 and 35 Hz, with the separation largest at the farthest receivers." caption="Receiver / source amplitude ratios, vertical component, for receivers R1 to R4 (left to right) at the lowest (black), middle (blue) and highest (red) drive levels. As the shaking gets stronger the soil softens and the peak response moves to lower frequencies, the same shift recorded at soil sites during large earthquakes." %}
    </div>
</div>

**Receiver / receiver ratios.** A receiver / source ratio includes the contact between the plate and the ground, where the strains are largest and some of the nonlinearity could be local. Dividing the spectrum of each receiver by that of its neighbor closer to the source cancels everything that happens before the wave reaches the nearer receiver. These ratios show the same downward peak shift as the drive level rises. The nonlinear response is therefore not confined to the area around the plate: it persists in the soil formation across the array.

**Depth dependence.** The receiver / receiver ratios change most at high frequencies and much less below 20 Hz. Surface waves at higher frequencies sample shallower soil, so the strongest softening is near the surface, where confining pressure is lowest. Laboratory tests predict this, and the Garner Valley experiment found it independently by inverting surface-wave velocities, which placed the largest changes in the upper 4 m.

<div class="mt-5"></div>

## Implications for Earthquake Ground Motion

- **The field signature matches earthquakes.** The downward shift of peak frequency with shaking strength is the same nonlinear behavior seen in strong-motion recordings at soil sites, measured here under controlled, repeatable conditions with a known source.
- **In situ data for testing models.** The measurements come from an open, layered, natural formation at seismic wavelengths, with depth-dependent properties no lab sample has. They are the observations needed to test site response models that now depend on lab-derived curves and one-dimensional shear-wave assumptions.
- **Nonlinearity beyond the source.** The receiver / receiver ratios separate pervasive soil nonlinearity from effects at the source contact, a separation an active-source experiment needs before its results can be applied to earthquakes.
- **Toward inverse methods.** Repeating the method at a site with known nonlinear earthquake response, with a lower-frequency source closer to the frequencies where soil sites resonate during earthquakes, could lead to methods for extracting nonlinear soil parameters directly from field measurements.

<div class="mt-5"></div>

## Publications

- Johnson, P. A., P. Bodin, J. Gomberg, F. Pearce, Z. Lawrence, and F.-Y. Menq (2009). [Inducing in situ, nonlinear soil response applying an active source](https://doi.org/10.1029/2008JB005832). _Journal of Geophysical Research: Solid Earth_, 114(B5).
- Lawrence, Z., P. Bodin, C. A. Langston, F. Pearce, J. Gomberg, P. A. Johnson, F.-Y. Menq, and T. Brackman (2008). [Induced dynamic nonlinear ground response at Garner Valley, California](https://doi.org/10.1785/0120070124). _Bulletin of the Seismological Society of America_, 98(3), 1412–1428.
- Pearce, F. D. (2015). [Seismic imaging of the western Hellenic subduction zone](https://dspace.mit.edu/handle/1721.1/97259). PhD thesis, Massachusetts Institute of Technology. Appendix D: _In Situ, Nonlinear Soil Response Applying an Active Source_.

More in [publications](/publications/).
