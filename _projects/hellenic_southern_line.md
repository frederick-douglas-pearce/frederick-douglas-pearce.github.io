---
layout: page
title: Imaging Sinking Ocean Crust Beneath Southern Greece
description: Processing distant-earthquake recordings to image the ocean crust sinking beneath the Peloponnesus
img: assets/img/sl_subducted_crust.svg
og_image: https://frederick-douglas-pearce.github.io/assets/img/hellenic_southern_line-og.png
importance: 3
category: research
---

## Overview

Off the west coast of Greece, the floor of the Ionian Sea is sliding beneath the Greek mainland at about 35 mm a year beneath the Peloponnesus, and sinking into the Earth's mantle. This process, subduction, drives most of the region's earthquakes and volcanoes. Marine surveys show that the sea floor going in carries 5–8 km of oceanic crust. What that crust looks like once it has gone down, 30 to 100 km beneath the mainland, can only be seen with seismic imaging.

An earlier study of the same recordings, [Suckale et al. (2009)](https://doi.org/10.1111/j.1365-246X.2009.04170.x), imaged the sinking crust as a dipping layer 15–22 km thick, unusually thick for oceanic crust. That left two uncomfortable possibilities: either the sinking plate isn't ordinary oceanic crust, or the imaging method wasn't producing a faithful picture.

This project reprocessed the data from the start. I rebuilt the processing that cleans up the recordings before they are turned into an image, fitting the filters to every station and every earthquake rather than to every station, and fixing a misalignment problem that was amplifying the noisiest stations. The new image shows the same main features as the earlier one, but places the sinking layer at about 8 km thick, matching the oceanic crust that enters the trench. A separate study nearby, using a different seismic method (receiver functions), found a 7 km layer at the same dip.

This was the first project of my PhD at MIT and became part of Chapter 2 of my [thesis](https://dspace.mit.edu/handle/1721.1/97259), published in the _Journal of Geophysical Research_ as [Pearce et al. (2012)](https://doi.org/10.1029/2011JB009023). I took over the processing and imaging code from Jenny Suckale when she left the project, and did all of the reprocessing and imaging from that point. My advisor, Stéphane Rondenay, developed the preprocessing and imaging methods in his own PhD work, advised me throughout, and was instrumental in editing the paper. Leigh Royden was the project's principal investigator, and Royden's geodynamic modeling helped motivate it. Our colleagues at the National Observatory of Athens, Maria Sachpazi and Marinos Charalampakis, were key to collecting the data. The same paper imaged a [second line of stations across northern Greece](/projects/hellenic_northern_line/). [Comparing the two images](/projects/hellenic_slab_comparison/) shows how much farther the southern segment of the plate has pulled back.

<div class="mt-5"></div>

## The Experiment

<div class="row mt-3">
    <div class="col-md-10 mx-auto">
        {% include figure.liquid loading="eager" path="assets/img/sl_map.jpg" class="img-fluid rounded z-depth-1" alt="A relief map of Greece and the surrounding seas, from 35 to about 41.5 degrees north and about 18.5 to 26 degrees east. White squares mark the southern line of seismic stations, running southwest to northeast from the west coast of the Peloponnesus to the Aegean coast, with a thick black line, SL, along it. White circles mark the northern line, NL, across northern Greece. A yellow line offshore to the southwest marks the trench, a red line marks the Cephalonia transform fault, and magenta arrows show GPS velocities relative to Eurasia." caption="The study area. White squares are the southern line's stations, and the thick black line SL is the profile they were imaged along; white circles are the northern line (NL). The yellow line marks the trench where the Ionian sea floor starts its descent, and magenta arrows are GPS velocities relative to Eurasia. Thesis Figure 2.1a, with its longitude labels corrected (two read °N instead of °E in the original and in the published paper)." %}
    </div>
</div>

**Stations.** As part of the MEDUSA project (Multidisciplinary Experiments for Dynamic Understanding of Subduction under the Aegean Sea), portable broadband seismometers from the IRIS-PASSCAL instrument pool were set up in a line of 40 stations across southern Greece from June 2006 to October 2007. The line runs roughly perpendicular to the trench, densest near the trench, where the sinking plate is shallowest and needs the finest sampling. To protect the instruments, most were installed in small buildings, mostly churches and monasteries, often next to sedimentary basins. That decision mattered later: even with the buildings on solid rock, nearby sedimentary basins can trap and reverberate seismic waves ("ringing"), and local topographic effects can add to it. That low-frequency site noise ended up in the recordings.

**Earthquakes.** The method uses earthquakes 30° to 90° away (roughly 3,300 to 10,000 km), large enough (magnitude above 5.5) that their first-arriving P wave can be picked out at every station. By that distance the wave arrives from below as a nearly planar wavefront. As it passes up through the sinking plate, every sharp change in the Earth's mechanical properties scatters a little of its energy into weaker waves that trail behind it. Those scattered waves are the signal.

<div class="mt-5"></div>

## The Imaging Method

The image is built in two stages.

**Preprocessing** separates the scattered waves from the incoming P wave and from noise. For each earthquake, it aligns the P wave across all the stations, extracts from the aligned P waves an estimate of the wave that came in from below, and then divides each station's recording by that estimate (deconvolution). That strips out the earthquake's source signature (the unique pattern of vibration generated by slip on the fault), leaving a normalized record of what the structure beneath the station scattered.

**Imaging** projects the scattered waves back into the subsurface to identify where they came from. The 2-D Generalized Radon Transform (GRT) inversion, developed by Rondenay and colleagues, calculates, for every point in the image, when energy scattered from that point would arrive at each station for each type of scattered wave (each "phase"). It then sums the amplitudes in the scattered-wave recordings at those times. A point that really scatters energy adds up; noise mostly cancels. The result is a cross-section showing where P- and S-wave speeds are faster or slower than average. Layers of sinking crust are slower than the mantle around them, so they show up as dipping red bands.

Image quality depends on how cleanly the scattered waves are separated from the incoming P wave and from noise. Most of my work was in the preprocessing.

<div class="mt-5"></div>

## What I Changed

The preprocessing is a chain: each step feeds the next, so a problem early on gets passed down and often amplified. The changes below build on one another.

**A filter for every station and every earthquake.** The earlier study had already filtered out low-frequency site noise, with one filter per station chosen from a noise analysis of that station and then applied to every earthquake. But the noise at a station can change from earthquake to earthquake, since waves arriving from different directions interact with the local topography differently, and so does how much energy each earthquake sends at each frequency. I inspected the spectrum of every station-earthquake pair and chose its low-frequency cutoff individually, to keep the band where the scattered body waves carried energy and to cut the amplified low frequencies below it. Pairs that were too noisy even in that band were dropped, usually 2–4 stations per earthquake, with no significant loss of coverage. Every pair needed a pick, including stations later dropped from an earthquake. The line had 40 stations, and I processed more than 100 earthquakes to arrive at the final set, so that's thousands of picks. I wrote a small GUI for it: one click on a spectrum picked the cutoff, a second saved it to file. Because the picks were saved, I only had to make them once, and could then tune the rest of the preprocessing for each earthquake without repeating the picking.

**Fixing misalignment.** The P waves are aligned across stations by multichannel cross-correlation. At a noisy station, the correlation locks on poorly and the station's P wave ends up slightly out of step with the others. The extracted incoming wave then comes out too weak at that station, and dividing by that small value boosts the station's scattered waves. The stations with the worst time alignment end up with the loudest signal in the image. Cleaner filtering made the correlations more reliable, and iterating on the alignment, estimation and division steps tightened the alignment across all stations. Better alignment also let earthquakes into the dataset that had been too noisy to use before, and more earthquakes means more stacking and a cleaner image.

**Longer windows.** The incoming wave was estimated from windows up to about 180 s long, so that it includes scattering that happened near the earthquake, not only beneath the stations. This mattered most for large earthquakes, whose source signature and near-source scattering can stretch over several minutes.

**Damping chosen per station.** Deconvolution needs damping to stay stable, and the earlier workflow used one damping value for every recording. Heavy damping acts like a filter that removes high frequencies. I chose the smallest damping that kept each station component stable, which let more of the higher frequencies through.

**Higher frequencies.** Together, these changes made usable frequencies up to 0.5 Hz, where the earlier image had stopped at 0.3 Hz. Most earthquakes didn't send much energy between 0.3 and 0.5 Hz, but some did, and they raised the image's best possible resolution from about 3–4 km to about 2–3 km.

**Stricter earthquake selection.** For very active regions such as Indonesia, which would otherwise dominate the image, I imaged each earthquake on its own and kept only those consistent with the rest. Better preprocessing also made room for weaker earthquakes from quiet directions, such as central Africa, which fill gaps in the directions the waves arrive from. The final image used 51 earthquakes, compared with 48 in the earlier study.

<div class="mt-5"></div>

## Results

<div class="row mt-3">
    <div class="col-12">
        {% include figure.liquid loading="eager" path="assets/img/sl_composite.png" class="img-fluid rounded z-depth-1" alt="Two seismic cross-sections side by side, 0 to about 260 km along the profile and 0 to 150 km deep, colored red for slower and blue for faster than average. In both, a thin red band dips from about 40 km depth at the left edge to about 90 km depth some 150 km along the profile, outlined by black lines. It is labeled UD for its updip part and DD for its downdip part, with a dashed line labeled SI above the updip part. A black line labeled SOM runs nearly flat at 30 to 40 km depth across the right side. The label Multiples marks fainter dipping bands deeper down." caption="The reprocessed image, from P-wave speed (left, ±10%) and S-wave speed (right, ±5%); red is slower than average, blue faster. The thin red band is the sinking oceanic crust, split into an updip part (UD) and a downdip part (DD). SI marks a layer of subducted sediment along the plate boundary, and SOM the overriding Moho, the base of the overriding plate's crust. Bands labeled Multiples are echoes, not structure. Thesis Figure 2.3c–d." %}
    </div>
</div>

**The sinking crust is about 8 km thick.** It dips at about 17° from about 30 km to 80 km depth and averages about 8 km thick, measured across the layer. Matching the 5–8 km of crust that marine surveys measured before it enters the trench is the simplest evidence that it's oceanic crust, provided most of the sediment riding on top of it is scraped off along the way. A receiver-function study of stations to the south, a different method, found a 7 km layer at the same 17° dip.

**A change at about 40 km depth.** Above about 40 km, where the plate boundary meets the overriding Moho (the Moho is the boundary between a plate's crust and the denser mantle rock beneath it), the slow layer is thicker (about 12 km) and has a sharp top with internal layering. The best explanation is a layer of sediment dragged down between the two plates, some of which gets stuck to the underside of the overriding crust at those depths. Below 40 km the layer is simpler and thickens gradually from about 7 to 10 km.

**The top fades at about 80 km.** The top of the crust disappears at about 80 km depth, while a faint signal from its base, the slab Moho, continues to about 125 km. That matches what thermal models predict for this plate: at about 80 km the upper crust's basalt turns into eclogite, a denser rock that releases its water and no longer looks slow, while the deeper part of the crust stays hydrated much longer.

**The overriding plate's crust.** The overriding Moho sits at about 40 km beneath the mountains and rises to about 30 km beneath the Aegean coast, consistent with the earlier study.

**Checked from three directions.** Images built from earthquakes to the north-northwest, from beneath the line, and to the south-southeast each show the sinking layer with the same thickness and position, so it isn't an artifact of the line seeing structure off to one side.

<div class="mt-5"></div>

## What's Still Open

- **Thickness to within a few kilometers.** Tests with synthetic data for a range of realistic rock properties put the uncertainty at under 4 km for the layer's thickness and depth, and under 3° for its dip.
- **Where to draw the edges.** The layer's boundaries are where the image crosses from slow to fast, and those crossings aren't sharp. Drawn by hand, the outlines enclose more than the slowest core, and the 8 km figure depends on that choice. In Chapter 3 of the thesis I imaged the same line in 3-D with receiver functions, where the thickness is easier to interpret.
- **A better fix for alignment.** The repeated alignment here reduced the misalignment problem but didn't remove it. Appendix B of the thesis describes a better approach, developed too late for this project.
- **A two-dimensional assumption.** The method assumes the structure doesn't change along the trench. The three-direction test supports that here, but the plate under southern Greece isn't perfectly two-dimensional.

<div class="mt-5"></div>

## Publications

- Pearce, F. D., S. Rondenay, M. Sachpazi, M. Charalampakis, and L. H. Royden (2012). [Seismic investigation of the transition from continental to oceanic subduction along the western Hellenic Subduction Zone](https://doi.org/10.1029/2011JB009023). _Journal of Geophysical Research: Solid Earth_, 117(B7), B07306.
- Pearce, F. D. (2015). [Seismic imaging of the western Hellenic subduction zone: the relationship between slab composition, retreat rate, and overriding lithosphere genesis](https://dspace.mit.edu/handle/1721.1/97259). Ph.D. thesis, Massachusetts Institute of Technology. Chapter 2.
- Suckale, J., S. Rondenay, M. Sachpazi, M. Charalampakis, A. Hosa, and L. H. Royden (2009). [High-resolution seismic imaging of the western Hellenic subduction zone using teleseismic scattered waves](https://doi.org/10.1111/j.1365-246X.2009.04170.x). _Geophysical Journal International_, 178(2), 775–791. The earlier study of the same data.

More in [publications](/publications/).
