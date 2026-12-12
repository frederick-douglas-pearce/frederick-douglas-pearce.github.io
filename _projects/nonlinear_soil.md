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

This project carried the laboratory method out to the field. A 27-tonne-force vibrator truck shook a natural soil formation near Austin, Texas, at increasing strength, and an array of accelerometers beside it recorded how the soil responded. A homodyne analysis separated the response at each driving frequency from the harmonics the truck adds. The response shifted to lower frequencies as the shaking grew stronger, the same signature earthquake recordings show, and the shift persisted between receivers away from the truck. It came from the soil formation, not only from the contact between the truck and the ground.

I did all of the quantitative analysis, made the figures, and helped with the field work. The study was one of my general exam papers for the PhD qualifying exam at MIT, and was published in the _Journal of Geophysical Research_ as [Johnson et al. (2009)](https://doi.org/10.1029/2008JB005832); the paper's appendix is the one part I didn't do. The same truck was used in an earlier companion experiment at Garner Valley, California, which measured surface-wave velocities instead, published as [Lawrence et al. (2008)](https://doi.org/10.1785/0120070124).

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
        {% include figure.liquid loading="eager" path="assets/img/nonlinear_soil_setup.svg" class="img-fluid rounded z-depth-1" alt="Two panels. Left: S-wave velocity against depth, about 100 m/s at the surface, rising in steps to about 230 m/s and jumping to about 670 m/s in the shale below about 12 m. Right: a cross-section at the same depth scale with the vibrator plate at the surface, four receivers R1 to R4 in a line beside it, and horizontal lines marking the layer boundaries, including the water table; an inset map shows the plate, two source accelerometers on it and the receiver line." caption="The test site, redrawn from the original figure. (a) S-wave velocity with depth, from Kurtulus et al. (2005). (b) Source and receivers at the same scale: the vibrator's 2 × 2 m base plate (black square, with its two accelerometers in red) and receivers R1–R4 at 1.5 m spacing, the first 0.35 m from the plate. Horizontal lines mark the main layer boundaries, at about 2 m, 4.5 m, 7 m (the water table, dashed) and 11 m." %}
    </div>
</div>

**Site.** The Capitol Aggregates test site near Austin, Texas, has 11 m of young, unconsolidated river point-bar sediments, mostly non-plastic silt with some silty sand, over a soft shale. It was chosen because earlier work had already characterized it in detail, including an S-wave velocity profile with four impedance contrasts in the upper 11 m.

**Source.** The vibrator truck was T-Rex, one of the large mobile shakers of the National Science Foundation's Network for Earthquake Engineering Simulation (NEES). It delivers up to about 267 kN (27 metric tons-force) of vertical force through a 2 × 2 m base plate. A function generator controlled its frequency and drive level, and two accelerometers on the plate recorded the force it actually delivered to the ground.

**Receivers.** Four three-component strong-motion accelerometers (Kinemetrics K2, rated beyond 2 g), R1–R4, stood in a north–south line from the source at 1.5 m spacing, the first 0.35 m from the edge of the plate, as close to the plate as possible to catch the largest motions. Each was anchored to a small concrete pad, about 0.35 m across and matched to the soil's density, so the pads followed the ground without changing it.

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

The truck's own output varies with frequency and drive level, so the receiver spectra on their own can't show what the soil is doing. Two kinds of spectral ratio remove the source's imprint. The same kind of ratio is used to detect nonlinearity in earthquake recordings.

Both figures below use the same layout. Each panel's horizontal axis steps through the 11 drive levels, weakest (A1) to strongest (A11), and its vertical axis is the driving frequency. Color is the spectral ratio, so a resonance of the soil shows up as a bright band. A band that slopes downward to the right is a resonance moving to lower frequency as the shaking gets stronger: the soil is softening.

**Receiver / source ratios.** Dividing each receiver's spectrum by the source output spectrum leaves the response of the soil between the plate and that receiver, the field equivalent of the resonance curve of a lab sample. As the drive level rises, the bright bands slope smoothly to lower frequencies at every receiver and on both components.

<div class="row mt-3">
    <div class="col-md-10 mx-auto">
        {% include figure.liquid loading="eager" path="assets/img/nonlinear_soil_receiver_source.png" class="img-fluid rounded z-depth-1" alt="Eight color panels in two rows, vertical components on top and north-south components below, one column per receiver R1 to R4. Each panel plots frequency from 10 to 50 Hz against source amplitude from A1 to A11, colored by spectral ratio from about 0.05 (blue) to 0.2 (red). Bright bands between 30 and 45 Hz slope downward from left to right in every panel, and the response is weak (blue) below about 20 Hz." caption="Receiver / source spectral ratios for the vertical (top) and north–south (bottom) components at receivers R1 to R4, on one shared color scale. Source amplitude increases from left to right. In every panel the bright resonance bands drift to lower frequency as the shaking gets stronger. Below about 20 Hz the truck couples poorly to the ground and the ratios fall off. From Johnson et al. (2009), Figure 7." %}
    </div>
</div>

**Receiver / receiver ratios.** A receiver / source ratio includes the contact between the plate and the ground, where the strains are largest and some of the nonlinearity could be local. Dividing the spectrum of each receiver by that of its neighbor closer to the source cancels everything that happens before the wave reaches the nearer receiver, leaving the response of the soil between the two. These ratios show the same downward shift, with sharper peaks. The nonlinear response is therefore not confined to the area around the plate: it persists in the soil formation across the array.

<div class="row mt-3">
    <div class="col-md-10 mx-auto">
        {% include figure.liquid loading="eager" path="assets/img/nonlinear_soil_receiver_receiver.png" class="img-fluid rounded z-depth-1" alt="Six color panels in two rows, vertical components on top and north-south components below, one column per adjacent receiver pair R2/R1, R3/R2 and R4/R3. Each panel plots frequency from 10 to 50 Hz against source amplitude from A1 to A11, each with its own color scale. Narrow bright bands run nearly flat across the weaker drive levels, then bend sharply downward past about A6; in the north-south R2/R1 panel a band near 37 Hz drops to about 28 Hz." caption="Receiver / receiver spectral ratios for adjacent pairs R2/R1, R3/R2 and R4/R3, vertical (top) and north–south (bottom) components; each panel has its own color scale. The resonance bands hold steady at low drive levels, then drop quickly once the shaking is strong enough, the same pattern lab tests show as a soil's stiffness gives way under growing strain. From Johnson et al. (2009), Figure 8." %}
    </div>
</div>

**How much the soil softened.** The receiver / receiver peaks don't shift steadily. They hold nearly flat at the weaker drive levels, then drop quickly at the stronger ones. Geotechnical engineers see the same shape in the lab when they plot a soil's stiffness against how hard it is strained: the stiffness holds until the strain passes a threshold, then falls away.

The clearest example is the strongest north–south peak in the R2/R1 ratio, which drops from about 37.5 Hz to 28 Hz between the weakest and strongest shaking. To turn that into a change in stiffness, the paper makes a simplifying assumption: the peak is a soil layer ringing like a bell as shear waves bounce back and forth in it. The ringing frequency then depends on the soil's stiffness (its shear modulus, $$\mu$$), and stiffness goes as the square of the frequency, so a 25% drop in frequency means a larger drop in stiffness:

$$
\frac{\mu_{\text{strongest shaking}}}{\mu_{\text{weakest shaking}}} = \left(\frac{28\ \text{Hz}}{37.5\ \text{Hz}}\right)^{2} \approx 0.56
$$

Under the strongest shaking, the soil kept only about 56% of its original stiffness: it lost about 44%. On the vertical component, the most prominent R2/R1 peak moves from about 26 Hz to 21 Hz, which works out to a stiffness loss of about 35%.

Horizontal shaking softened the soil more than vertical shaking did, which earthquake recordings also suggest. Treat these numbers as estimates, not precise measurements. Right next to the truck, the ground motion is a complicated mix of many kinds of waves, and the bell-like picture above simplifies it. Even so, it gives stiffness losses that agree with other measurements.

**Consistent with the lab and with a second site.** Lab tests on soil samples taken from this site show stiffness losses of the same size, about 35–45%, at similar strains (about 2–4 × 10<sup>-4</sup>, or 0.02–0.04%). The Garner Valley experiment, using surface-wave speeds instead of resonances, found the same range of losses at similar estimated strains. This experiment measured it in place, from a single pair of receivers, without taking any soil out of the ground.

**What's still open.** Lab tests show that soil softens less at depth, where the weight of the soil above holds the grains together more tightly. The Garner Valley experiment found its largest changes in the upper 4 m. Working out which depths these measurements sample, and so where in the soil column the softening happened, will take detailed computer modeling of the wavefield near the truck.

<div class="mt-5"></div>

## Implications for Earthquake Ground Motion

- **The field signature matches earthquakes.** The downward shift of resonance frequency with shaking strength is the nonlinear behavior seen in strong-motion recordings at soil sites, such as the 1994 Northridge earthquake, measured here under controlled, repeatable conditions with a known source.
- **A field-scale resonant column test.** Treating the soil next to the truck like a lab sample under resonance gives stiffness losses that agree with lab tests on the same soil, without needing a full model of the near-source wavefield.
- **Nonlinearity beyond the source.** The receiver / receiver ratios separate pervasive soil nonlinearity from effects at the source contact, a separation an active-source experiment needs before its results can be applied to earthquakes.
- **In situ data for testing models.** The measurements come from an open, layered, natural formation at seismic wavelengths, with depth-dependent properties no lab sample has. Site response models now depend on lab-derived curves, simple hysteretic soil models and one-dimensional shear waves, and leave out harmonic generation and nonlinear surface waves. Observations like these are what's needed to test them.
- **Predicting where earthquakes haven't been recorded.** Repeated at sites with known nonlinear earthquake response, and with a source that can shake harder at lower frequencies, the method could lead to inverse methods for extracting nonlinear soil parameters from field measurements, and to predictions of nonlinear response in regions with no strong-motion recordings.

<div class="mt-5"></div>

## Publications

- Johnson, P. A., P. Bodin, J. Gomberg, F. Pearce, Z. Lawrence, and F.-Y. Menq (2009). [Inducing in situ, nonlinear soil response applying an active source](https://doi.org/10.1029/2008JB005832). _Journal of Geophysical Research: Solid Earth_, 114(B5).
- Lawrence, Z., P. Bodin, C. A. Langston, F. Pearce, J. Gomberg, P. A. Johnson, F.-Y. Menq, and T. Brackman (2008). [Induced dynamic nonlinear ground response at Garner Valley, California](https://doi.org/10.1785/0120070124). _Bulletin of the Seismological Society of America_, 98(3), 1412–1428.

More in [publications](/publications/).
