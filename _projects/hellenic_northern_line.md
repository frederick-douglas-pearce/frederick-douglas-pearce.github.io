---
layout: page
title: Imaging Sinking Continental Crust Beneath Northern Greece
description: Processing distant-earthquake recordings to image the continental crust sinking beneath northern Greece
img: assets/img/nl_subducted_crust.svg
og_image: https://frederick-douglas-pearce.github.io/assets/img/hellenic_northern_line-og.png
importance: 2
category: research
---

## Overview

Along the west coast of Greece, the plate to the west is sliding beneath the Greek mainland and sinking into the Earth's mantle. The southern part of that boundary, beneath the Peloponnesus, is consuming oceanic lithosphere (the crust and uppermost mantle, which together make up the rigid tectonic plates) at about 35 mm a year. North of the Cephalonia transform fault, continental lithosphere is being consumed at only 5–8 mm a year. Continental lithosphere is less dense than oceanic lithosphere, due in large part to its thicker crust, so it resists sinking. Marine surveys show the continental crust offshore of northern Greece is about 27 km thick: about 19 km of crystalline rock under about 8 km of lower-density sedimentary rock. There was little seismic evidence on whether that crust actually goes down into the mantle, or what happens to it if it does, because most earlier studies had focused on the faster-moving, southern part.

This project imaged the sinking plate beneath northern Greece with a dense array of stations. I processed the recordings with the workflow I had rebuilt for the [southern line](/projects/hellenic_southern_line/), so both images can be compared in detail. The images from the northern line show a layer about 20 km thick dipping into the mantle at about 17 degrees, the same angle as the oceanic crust to the south. That thickness matches the crystalline part of the continental crust offshore, provided the sedimentary rocks on top get scraped off and added to the overriding plate on the way down. It also matches Royden and Papanikolaou's geodynamic models, which predicted from modeling alone that about 20 km of continental crust is carried down to mantle depths.

The northern line was the second part of the seismic imaging in Chapter 2 of my [thesis](https://dspace.mit.edu/handle/1721.1/97259), published with the southern line in the _Journal of Geophysical Research_ as [Pearce et al. (2012)](https://doi.org/10.1029/2011JB009023). I joined the project near the end of data collection: I did the last service run on the northern line, collecting its final batch of data, and helped take the stations down at the end of the deployment. I then did all of the data processing and imaging. My advisor, Stéphane Rondenay, developed the preprocessing and imaging methods in his own PhD work, advised me throughout, and was instrumental in editing the paper. Leigh Royden was the project's principal investigator, and Royden's geodynamic modeling helped motivate it. Our colleagues at the National Observatory of Athens, Maria Sachpazi and Marinos Charalampakis, were key to collecting the data. [Comparing the northern and southern images](/projects/hellenic_slab_comparison/), and what the difference between them says about how the two segments of the plate have moved, is written up separately.

<div class="mt-5"></div>

## The Experiment

<div class="row mt-3">
    <div class="col-md-10 mx-auto">
        {% include figure.liquid loading="eager" path="assets/img/sl_map.jpg" class="img-fluid rounded z-depth-1" alt="A relief map of Greece and the surrounding seas, from 35 to about 41.5 degrees north and about 18.5 to 26 degrees east. White circles mark the northern line of seismic stations, running southwest to northeast across northern Greece from the coast opposite Corfu, with a thick black line, NL, along it. White squares mark the southern line, SL, across the Peloponnesus. A red line offshore marks the Cephalonia transform fault, with a dashed orange line north of it marking the thrust front of the northern segment and a yellow line south of it marking the trench. Magenta arrows show GPS velocities relative to Eurasia." caption="The study area. White circles are the northern line's stations, and the thick black line labeled NL is the profile they were imaged along; white squares are the southern line (SL). The dashed orange line offshore marks the front of the northern segment, where the continental plate starts its descent, and the red line marks the Cephalonia transform fault (CTF) that separates it from the faster southern segment. Magenta arrows are GPS velocities relative to Eurasia. Thesis Figure 2.1a, with its longitude labels corrected (two read °N instead of °E in the original and in the published paper)." %}
    </div>
</div>

**Stations.** The northern line was the second deployment of the MEDUSA project (Multidisciplinary Experiments for Dynamic Understanding of Subduction under the Aegean Sea). Portable broadband seismometers from the IRIS-PASSCAL instrument pool were set up in a line of 40 stations across northern Greece from November 2007 to April 2009. The line runs from the Ionian coast opposite Corfu to northeast of Thessaloniki, roughly perpendicular to the trench and densest near it. As in the south, most stations were installed in small buildings such as churches and monasteries, so the recordings carried the same kind of low-frequency site noise.

**Earthquakes.** The method is the same as for the southern line: earthquakes 30° to 90° away and larger than magnitude 5.5, whose first-arriving P wave comes up from below as a nearly planar wavefront. Every sharp change in the Earth's mechanical properties beneath the line scatters a little of that wave's energy into weaker waves that trail behind it, and those scattered waves are the signal.

<div class="mt-5"></div>

## Processing the Northern Line

The imaging method, a 2-D Generalized Radon Transform (GRT) inversion, and the preprocessing that feeds it are described on the [southern line](/projects/hellenic_southern_line/#the-imaging-method) page. By the time the northern data came in, that workflow was in place, so the northern line was processed with it from the start: a filter chosen for every station and every earthquake, repeated alignment of the P waves across stations, long windows for estimating the incoming wave, and damping chosen per station. I processed more than 120 earthquakes to arrive at the final set of 71, compared with 51 for the southern line's final set.

Two things had to be set before the image could be built.

**Which way the plate dips.** The 2-D method assumes the structure doesn't change along the trench, so the image has to be built along the direction the plate dips most steeply. I built images along a range of directions and selected the one where the dipping layer came out sharpest and strongest: N60E, give or take 10°, the same as for the southern line.

**How fast waves travel.** The image needs a starting model of P- and S-wave speeds with depth, to work out when scattered energy from each point should arrive. P-wave speeds came from averaging earlier regional models beneath the line. S-wave speeds were poorly known in northern Greece, so I adjusted them until the different types of scattered waves placed the sinking layer and the overriding Moho (the Moho is the boundary between a plate's crust and the denser mantle rock beneath it) at the same depths. The best fit was a P-to-S speed ratio of about 1.8 between 20 and 60 km depth.

<div class="mt-5"></div>

## Results

<div class="row mt-3">
    <div class="col-12">
        {% include figure.liquid loading="eager" path="assets/img/nl_composite.png" class="img-fluid rounded z-depth-1" alt="Two seismic cross-sections side by side, 0 to about 330 km along the profile and 0 to 150 km deep, colored red for slower and blue for faster than average. In both, a thick red band outlined by black lines dips from about 20 to 40 km depth at the left edge to about 60 km depth for its top and about 100 km depth for its base, some 130 to 165 km along the profile. A short line across the band splits it into UD, its updip part, and DD, its downdip part. A black line labeled NOM runs from about 42 km depth near the band to about 34 km depth at the right edge. The label Multiples marks fainter dipping bands deeper down." caption="The northern line image, from P-wave speed (left, ±8%) and S-wave speed (right, ±4%); red is slower than average, blue faster. The red band outlined in black is the sinking continental crust, split into an updip part (UD) and a downdip part (DD) at about 50 km depth. NOM marks the overriding Moho, the base of the overriding plate's crust. Bands labeled Multiples are echoes, not structure. Thesis Figure 2.5c–d." %}
    </div>
</div>

**The sinking crust is about 20 km thick.** A slow layer dips at about 17° from about 30 km depth to 70 km, the same dip as the oceanic crust beneath the southern line. Its base, the slab Moho, is clear down to nearly 100 km. Below about 50 km it is a single slow layer about 20 km thick. That matches the 19 km of crystalline crust that marine surveys measured offshore, which is the evidence that it's continental crust, provided the 8 km or so of sedimentary rocks riding on top of it are scraped off before it gets this deep. Royden and Papanikolaou's geodynamic models of northern Greece, which predicted that about 20 km of continental crust reaches mantle depths, needed that much material removed for the plate to sink at 5–8 mm a year.

**A less clear top above 50 km.** Above about 50 km depth, only the lower 12 km of the crust shows up clearly as slow, and the image has no sharp upper boundary. One explanation is a broad zone where sedimentary rock, and perhaps some of the upper crystalline crust, is scraped off the sinking plate and added to the base of the overriding plate. We drew the top of the crust at a weak boundary where speeds go up with depth, which is what you'd expect where the crystalline crust meets slower, scraped-off sedimentary rock above it. Layers within that scraped-off zone need not differ much in wave speed from one another, or be large enough to show up in an image built from distant earthquakes, so a patchy top of the crust above 50 km is not surprising.

**At least 220 km of continent has gone down.** With the trench about 50 km west of the line, the imaged layer adds up to at least 220 km of continental plate that has sunk beneath northern Greece. At published estimates of how fast this segment has moved over time, the deepest of it entered the trench 20–25 million years ago, so continental crust has been going down here continuously since then, in line with the geologic record onshore.

**The top fades at about 70 km.** The top of the layer fades at about 70 km depth, more gradually than in the south, while the slab Moho continues to nearly 100 km. The image fits several explanations and can't pick between them:

- Echoes (multiples) cross the image near this depth and blur it.
- The plate may steepen here, beyond what the method can resolve.
- The crust may be changing into denser minerals under the rising pressure and temperature, so it no longer looks slow, as some models of sinking continental crust predict. The image can't say which minerals, and no earthquakes accompany the change here, as they often do in sinking oceanic crust.
- The plate may be torn, since the Cephalonia transform fault, projected inland, meets the layer at about this depth (see the [comparison](/projects/hellenic_slab_comparison/#how-the-two-segments-connect)).

**The overriding plate's crust.** The overriding Moho sits at about 44 km near the sinking plate and rises to about 35 km at the eastern end of the line, as earlier, coarser studies found. The dense line resolves finer details: its signal is strong in three patches separated by two gaps, about 180 km and 260 km along the profile. That may reflect northern Greece's history of piecing together continental fragments and ocean basins.

<div class="mt-5"></div>

## What's Still Open

- **Depth and dip to within a few kilometers.** Tests with synthetic data for a range of realistic rock properties put the uncertainty at under 4 km for the depth of boundaries in the image and under 3° for their dip.
- **The deeper part varies along the trench.** Images built from earthquakes to the north-northwest, from beneath the line, and to the south-southeast all show the shallow part of the layer the same way, but the deeper part changes between them and looks braided from the south-southeast. Those differences, from variation along the trench and possibly anisotropy (wave speeds that depend on direction), partly cancel when all the earthquakes are combined, which is why the deeper part looks weaker in the main image; however, a 2-D method can't resolve variation along the trench.
- **Why the top fades.** Each of the four explanations above fits the image. Separating them needs a different kind of data, such as receiver functions or stations along the trench. In Chapter 3 of the thesis I imaged the region in 3-D with receiver functions.
- **What lies between the two lines.** The northern and southern lines are about 270 km apart along the trench. How the plate connects between them is part of the [comparison](/projects/hellenic_slab_comparison/#how-the-two-segments-connect).

<div class="mt-5"></div>

## Publications

- Pearce, F. D., S. Rondenay, M. Sachpazi, M. Charalampakis, and L. H. Royden (2012). [Seismic investigation of the transition from continental to oceanic subduction along the western Hellenic Subduction Zone](https://doi.org/10.1029/2011JB009023). _Journal of Geophysical Research: Solid Earth_, 117(B7), B07306.
- Pearce, F. D. (2015). [Seismic imaging of the western Hellenic subduction zone: the relationship between slab composition, retreat rate, and overriding lithosphere genesis](https://dspace.mit.edu/handle/1721.1/97259). Ph.D. thesis, Massachusetts Institute of Technology. Chapter 2.

More in [publications](/publications/).
