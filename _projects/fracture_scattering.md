---
layout: page
title: Seismic Fracture Detection
description: Using the seismic energy that rock fractures scatter to tell how far apart they are
img: assets/img/fracture_scattering_model.svg
og_image: https://frederick-douglas-pearce.github.io/assets/img/fracture_scattering-og.png
importance: 3
category: research
---

## Overview

Most rock deep underground is cut by fractures, and where the stress pushing down on the rock is greater than the stress squeezing it from the sides, those fractures tend to stand vertically, in parallel sets. They are often primary pathways for anything moving through the rock: oil, gas, water, hot fluid, injected carbon dioxide, or a contaminant. How far apart the fractures are, and so how densely they cut the rock, influences how easily fluid flows, which can change from one part of a reservoir to the next.

Seismic surveys are the main way to see the structure of the rock at reservoir depth without drilling it. One standard method for finding fractures in seismic data assumes the fractures are packed much closer together than the length of the seismic waves. A wave then can't "see" individual fractures; it travels through an averaged rock that is slower in one direction than another, and that directional difference (anisotropy) is what gets measured. However, fracture zones can be spaced tens of meters apart, about the length of the waves themselves. Waves scatter off fractures spaced like that, and the averaging assumption breaks down.

This project investigated whether that scattered energy, usually treated as noise, could be turned into a measurement of fracture spacing. Computer simulations sent seismic waves through a model reservoir cut by evenly spaced vertical fractures, from 10 m to 100 m apart, and I looked for features of the recorded waves that changed in step with the spacing. Once the fractures were more than about a quarter of a wavelength apart, the total wave motion recorded at the receivers rose to nearly three times that of the same model without fractures, most of it from scattered waves, and the velocity measurement the standard methods rely on became erratic. Two features of the scattered waves tracked the spacing instead, and one recovered the exact spacing of fractures 50 m and 100 m apart.

This was my master's thesis at MIT's Earth Resources Laboratory, supervised by Daniel Burns. Joongmoo Byun ran the simulations the thesis uses, with a finite-difference code from Lawrence Berkeley National Laboratory. I analyzed the synthetic seismograms, developed the scattering measurements, made the figures and wrote the thesis. The work also appeared as an [Earth Resources Laboratory annual report](http://hdl.handle.net/1721.1/67867) and fed into a [2004 EAGE conference paper](https://doi.org/10.3997/2214-4609-pdb.3.c043) led by Mark Willis.

<div class="mt-5"></div>

## Why Fracture Spacing Matters

How much fractures matter depends on the rock. In a porous, permeable rock such as a clean sandstone, fluid flows through the pores themselves; fractures still help, but the fluid doesn't depend on them. In tight rock, where the pores are too small or too poorly connected to let fluid through, the fractures carry nearly all of the flow: where they are dense, fluid moves easily, and where they are sparse, it barely moves at all. This project focused on tight rock, such as many carbonates. The same question comes up wherever fluid has to move through tight, fractured rock:

| Application                    | Why fracture density matters                                                                                                                         |
| ------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Oil and gas**                | Densely fractured zones can produce far more than the rock around them, so mapping them guides where wells go and which direction they're drilled in |
| **Geothermal energy**          | Heat is drawn out by circulating water through fractures in hot rock; their spacing sets how much rock surface the water touches                     |
| **Carbon dioxide storage**     | Fractures can raise how fast CO₂ can be injected, and fractures that cut through the overlying seal can be paths for it to leak back out             |
| **Groundwater and pollutants** | In fractured rock, contaminants follow the fractures, so their spacing and direction shape where a plume spreads and how fast                        |
| **Waste repositories**         | Sites for long-term storage of hazardous or radioactive waste are judged partly on how well connected the surrounding fracture network is            |

In each case a map of where the fractures are densest is a key input to the models engineers use to predict how fluid will flow. Wells measure fractures directly but only where they are drilled; seismic data cover the whole volume in between.

<div class="mt-5"></div>

## The Model

<div class="row mt-3">
    <div class="col-md-10 mx-auto">
        {% include figure.liquid loading="eager" path="assets/img/fracture_scattering_model.svg" class="img-fluid rounded z-depth-1" alt="A 3-D block 2150 m on each side and 1350 m deep. A thin shaded reservoir layer between 1000 and 1100 m depth is cut by evenly spaced vertical fractures, 50 m apart. A red source sits at 600 m depth; a blue line of receivers runs from it across the fractures and an orange line runs along them. Labels give the rock properties: P-wave velocity 3000 m/s, S-wave velocity 1765 m/s and density 2.2 g/cm³ above and below the reservoir; 4000 m/s, 2353 m/s and 2.3 g/cm³ in it." caption="The model, redrawn from the thesis, in the case with fractures 50 m apart. A 100 m thick reservoir layer sits between two layers of the same unfractured rock. The source fires at 600 m depth, and two lines of receivers record the waves: one across the fractures, one along them. Each line reaches 800 m from the source, with receivers 20 m apart, shown here in part." %}
    </div>
</div>

**Reservoir.** Three flat layers: a 100 m thick reservoir at 1000 m depth, with the same unfractured rock above and below it. Seismic waves travel faster in the reservoir rock than in the rock around it, so its top and base both reflect.

**Fractures.** Vertical fractures cross the full thickness of the reservoir, all parallel and evenly spaced. Each is a single column of grid points with the elastic behavior of a thin, compliant crack, following an approach widely used for modeling fractures this way. Six models were run: no fractures, and fractures 100, 50, 35, 25 and 10 m apart (1, 2, 2.86, 4 and 10 fractures per 100 m).

**Source and receivers.** The source sends out a pulse centered on 40 Hz, a typical frequency for a seismic survey. In the reservoir rock that gives a P-wave (compressional wave) about 100 m long and an S-wave (shear wave) about 60 m long. Fracture spacings from 10 m to 100 m therefore span the range from much shorter than a wavelength to about one wavelength. The source and receivers sit inside the top layer, away from the ground surface, so that reflections off the surface don't complicate the recordings. The analysis uses the vertical component of ground motion, the one a standard seismic survey records.

**Simulation.** The finite-difference code solves the elastic wave equation in 3-D on a grid with 5 m spacing, stepping forward every half millisecond. It captures every wave type and every conversion between them, including the waves each fracture scatters, which methods that average over the fractures leave out.

<div class="mt-5"></div>

## What the Fractures Do to the Waves

Each panel below is a shot record: one seismic trace per receiver, the recording of how the ground moved at that receiver over time, drawn as a wiggly line. Distance from the source increases to the right and time increases downward. A wave that reaches the receivers shows up as an event, a pulse that lines up from trace to trace. With no fractures (top left) there are only two clear events in the first half second, the reflections off the top and base of the reservoir.

<div class="row mt-3">
    <div class="col-md-10 mx-auto">
        {% include figure.liquid loading="eager" path="assets/img/fracture_scattering_seismograms.png" class="img-fluid rounded z-depth-1" alt="Six black-and-white shot records in three rows of two, each plotting travel time from 0.3 to 0.8 s against offset from 0 to 800 m. With no fractures and with fractures every 10 m (fracture density 0.1 per m), two clean curved reflections cross the panel and little else. With fractures 100, 50 and 35 m apart (0.01, 0.02 and 0.0286 per m) the second reflection breaks up and the panels below it fill with crisscrossing scattered events. With fractures 25 m apart (0.04 per m) the reflections are clean again and the scattering is weaker and patchier." caption="Shot records recorded across the fractures, for no fractures and for fractures 100, 50, 35, 25 and 10 m apart (0.01 to 0.1 fractures per meter, as labeled). From the thesis, Figure 2." %}
    </div>
</div>

**Fractures far apart compared with the wavelength (100, 50 and 35 m).** The reflection from the top of the reservoir, which never passes through the fractures, stays mostly intact. The reflection from the base, which has to cross the fractured layer twice, loses strength and breaks up from trace to trace, and the space below it fills with scattered waves crossing at every angle. The 35 m case is the most extreme, with the biggest and earliest scattered arrivals.

**Fractures close together compared with the wavelength (25 and 10 m).** At 25 m the reflections become clean again and the scattering weakens into patches. At 10 m the record looks almost like the one with no fractures. Only the base reflection's timing changes, because the fractured layer is now a slower but uniform rock to a wave 100 m long. This is the case the standard averaging methods are built for.

**Direction matters.** Along the fractures, the scattered waves are weaker and line up with the reflections, arriving with the same curved shape. Snapshots of the whole wavefield, 0.45 s after the source fires, show why:

<div class="row mt-3">
    <div class="col-12">
        {% include figure.liquid loading="eager" path="assets/img/fracture_scattering_snapshots.png" class="img-fluid rounded z-depth-1" alt="Two color wavefield snapshots side by side, blue background with yellow, red and dark blue wave crests. Left: a broad arc of reflected energy over a dense checkerboard of short vertical stripes and crisscrossing ripples filling the lower half of the panel. Right: the same arc, but beneath it a set of smooth, nested, continuous arcs with no checkerboard." caption="Snapshots of vertical ground motion in the model with fractures 50 m apart, 0.45 s after the source fires. (a) A vertical slice across the fractures: each fracture acts as a new source and sends out its own waves, forward and backward, and they interfere into a complicated pattern. (b) A slice along the fractures: the wavefield stays smooth and continuous, with the fractures guiding the waves rather than scattering them. From the thesis, Figure 4." %}
    </div>
</div>

<div class="mt-5"></div>

## Measuring Fracture Spacing

The next step was to turn what the shot records show into numbers that track fracture spacing.

**Total wave motion.** Adding up the absolute amplitude of every seismic trace over a fixed time window, across all the receivers, gives a single number for how much wave motion arrives. The window starts at the top-of-reservoir reflection and lasts the same time, about 0.4 s, at every receiver. The model with no fractures has nothing to scatter off, so its record holds only the reflections and the waves they convert into. Dividing each fractured model's total by that one gives a ratio. Most of the extra above 1 is scattered waves; the rest comes from fractures changing the reflections themselves. Across the fractures the ratio jumps to 2.6 times the unfractured level at 100 m spacing and peaks at 2.7 times at 35 m. It then falls back to the unfractured level at 10 m. The strong scattering sits where the fractures are more than about a quarter of a P-wavelength apart (25 m here), which agrees with the theory of how waves scatter off sharp changes in material properties.

**Apparent velocity.** The standard measurement of fractures is how fast the base reflection seems to travel in each direction; the difference between directions is the anisotropy. Along the fractures that velocity barely changes. Across them it should fall steadily as fractures get denser, and where the fractures are close together (25 and 10 m) it does. Where they scatter strongly it jumps around instead, because scattered waves interfere with the reflection being timed. An estimate of fracture density from velocity alone would be unreliable for fracture zones spaced tens of meters apart, the ones the averaging methods weren't built for and this study set out to detect.

<div class="row mt-3">
    <div class="col-12">
        {% include figure.liquid loading="eager" path="assets/img/fracture_scattering_attributes.svg" class="img-fluid rounded z-depth-1" alt="Two line charts against fractures per 100 m, from 0 to 10, each with a solid blue line for receivers across the fractures and a dashed orange line for receivers along them, and a shaded band from 1 to 2.86 fractures per 100 m. Left, total recorded amplitude relative to no fractures: across the fractures it rises from 1.0 to 2.57, 2.66 and 2.72 inside the band, then falls to 2.02 at 4 and 1.03 at 10; along the fractures it rises to about 2.2 and falls to 0.92. Right, apparent velocity of the base-of-reservoir reflection: across the fractures it zigzags down from 3200 m/s to 3043, 3077 and 2968 inside the band, then falls smoothly to 2872 and 2818; along the fractures it stays between 3150 and 3200." caption="Total recorded amplitude (left), summed over all receivers, and the apparent velocity of the base-of-reservoir reflection (right) for each fracture spacing, across (solid) and along (dashed) the fractures. The shaded band is the strong-scattering range, fractures 35–100 m apart. Redrawn from the thesis, Figure 5, with values read off the original plots." %}
    </div>
</div>

**A spacing signature in the reflection.** Across the fractures, the strength of the base reflection, measured in a window around it at each receiver, doesn't just fade smoothly with distance. It rises and falls in a regular rhythm as the scattered waves from each fracture interfere with it. Parallel to the fractures that rhythm is missing. A Fourier transform finds the repeat distance of that rhythm, much as it finds the pitch of a musical note. The transform is dominated by the smooth fade with distance, so each spectrum is divided by the spectrum of the same measurement from the model with no fractures. That removes the fade and leaves a sharp peak at the model's fracture spacing: once every 100 m for fractures 100 m apart, once every 50 m for fractures 50 m apart. Dividing by the spectrum from a model with fractures 25 m or 10 m apart, which scatter only weakly, gives the same peaks. That matters because a real survey has no unfractured copy of the same rock to compare against.

<div class="row mt-3">
    <div class="col-md-6 mx-auto">
        {% include figure.liquid loading="eager" path="assets/img/fracture_scattering_spectra.png" class="img-fluid rounded z-depth-1" alt="Two black-and-white line plots, one above the other, each plotting normalized amplitude from 0 to 6 against wavenumber from 0 to 0.025 per meter. Top, labeled b, for fracture density 0.01 per m: the tallest peak, about 5, sits at exactly 0.01 per m. Bottom, labeled c, for fracture density 0.02 per m: the tallest peak, about 4.5, sits at exactly 0.02 per m." caption="Spectra of reflection strength against distance, across the fractures, each divided by the same spectrum from the model with no fractures: (b) fractures 100 m apart, (c) fractures 50 m apart. The tallest peak in each falls at the true fracture density, labeled in fractures per meter: 0.01 per meter in (b), 0.02 per meter in (c). From the thesis, Figure 8, first column." %}
    </div>
</div>

Two limits showed up with the fractures 35 m apart. The first is sampling. By the Nyquist sampling theorem, the same rule that sets how often audio has to be sampled, the receivers have to be no more than half a rhythm's repeat distance apart to detect it. Receivers 20 m apart can resolve fractures down to 40 m apart, not 35. The second is the window: in that model most of the strongly scattered energy arrived just after the window around the base reflection, so the best window may depend on the fracture spacing.

**Waves sent back toward the source.** Much of the scattered energy arrives well after the reflections. A two-dimensional Fourier transform sorts the waves in that later part of each record by frequency and by the direction they move across the receivers.

<div class="row mt-3">
    <div class="col-md-10 mx-auto">
        {% include figure.liquid loading="eager" path="assets/img/fracture_scattering_fk.png" class="img-fluid rounded z-depth-1" alt="Six color panels in three rows of two, each plotting frequency from 0 to 100 Hz against wavenumber from minus 0.025 to plus 0.025 per meter, dark blue background with bright yellow-red spots. With no fractures and with fractures 10 m apart, a single bright diagonal streak lies entirely on the negative side. With fractures 100, 50, 35 and 25 m apart, compact bright spots appear on the positive side: near 40 Hz for 100 and 50 m, near 60 Hz for 35 m, and near 70 Hz for 25 m." caption="Frequency against wavenumber for the late, scattered part of the records across the fractures. Energy on the left (negative wavenumber) moves away from the source; energy on the right (positive wavenumber) moves back toward it, which only scattering can produce. With no fractures and with fractures 10 m apart, the right side is empty. In between, compact backscattered peaks appear, and they move to higher frequency as the fractures get closer together. From the thesis, Figure 9." %}
    </div>
</div>

Across the fractures, the backscattered energy shows up as compact peaks in a narrow band of frequencies, near 40 Hz for fractures 100 and 50 m apart, about 60 Hz at 35 m and about 70 Hz at 25 m. With no fractures, or fractures 10 m apart, there is no backscattered energy at all. Along the fractures, the same peaks appear but on the outgoing side, because waves scattered along the fracture direction travel out with the reflections. The frequency of the peaks responds to the fracture spacing, and the side they fall on gives away which way the fractures run.

<div class="mt-5"></div>

## What It Showed

- **Scattering is information, not noise.** When fractures are more than about a quarter wavelength apart, they fill the record with scattered waves, and those waves carry their spacing.
- **The standard measurement can fail for widely spaced fractures.** In the strong-scattering range, the apparent velocity that anisotropy methods rely on jumps around instead of tracking fracture density.
- **Two measurements that track spacing.** The rhythm in reflection strength across the fractures recovered the exact spacing of fractures 50 m and 100 m apart, whichever model was used to remove the trend. The frequency of backscattered peaks rose as the fractures got denser.
- **Direction is part of the signal.** Records across and along the fractures differ in ways that point to which way the fractures run. Processing that averages records across the fractures, as stacking does, may throw away fracture information that records along them preserve.
- **Survey design sets the limit.** Receivers have to be closer together than half the smallest fracture spacing you want to resolve.

**What's still open.** The study varied only fracture spacing, with one component of motion, in a simple three-layer model. The thesis calls for testing how fracture stiffness, the width of each fracture zone (fixed here at the 5 m grid size), uneven spacing and reservoir thickness change the scattered wavefield. It also calls for horizontal components to separate P- and S-wave scattering, and for models closer to real data, with more layers above the reservoir, energy loss along the way, and anisotropic layers.

Mark Willis and colleagues at the Earth Resources Laboratory carried the work forward into the Scattering Index method, which maps fracture orientation and density from scattered energy in multi-direction 3-D surveys: [Willis et al. (2006)](https://doi.org/10.1190/1.2235977), _Geophysics_.

<div class="mt-5"></div>

## Publications

- Pearce, F. D. (2003). [Seismic scattering attributes to estimate reservoir fracture density: a numerical modeling study](http://hdl.handle.net/1721.1/30127). M.S. thesis, Massachusetts Institute of Technology.
- Pearce, F., D. R. Burns, R. V. N. Rao, M. E. Willis, and J. Byun (2003). [Fracture density estimation using spectral analysis of reservoir reflections: a numerical modeling approach](http://hdl.handle.net/1721.1/67867). _Earth Resources Laboratory Industry Consortia Annual Report_, 2003-07, Massachusetts Institute of Technology.
- Willis, M. E., F. Pearce, D. R. Burns, J. Byun, and B. Minsley (2004). [Reservoir fracture orientation and density from reflected and scattered seismic energy](https://doi.org/10.3997/2214-4609-pdb.3.c043). _66th EAGE Conference & Exhibition_, Paris.

More in [publications](/publications/).
