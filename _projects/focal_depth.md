---
layout: page
title: Earthquake Depth from Distant Stations
description: Finding how deep an earthquake started from the echo hidden in recordings hundreds of kilometers away
img: assets/img/focal_depth_schematic.svg
og_image: https://frederick-douglas-pearce.github.io/assets/img/focal_depth-og.png
importance: 4
category: research
---

## Overview

When an earthquake happens, seismologists locate it from the times its waves arrive at seismic stations. That pins down the spot on the map well, but the depth where the rupture started is much harder to get. Depth depends on stations close to the earthquake, ideally within about one depth's distance of it. Far from dense networks, the depth of a shallow earthquake can be off by several kilometers or more. Depth matters: it says which fault or rock layer slipped, it affects how hard the ground shakes above, and it is one of the first checks for telling an earthquake from an underground explosion, which is rarely more than a kilometer or two deep.

Every earthquake also sends out an echo that carries its depth. For shallow earthquakes, roughly 10 km deep or less, part of the energy travels upward, bounces off the ground surface, and then follows the direct wave along a similar path to every station. The delay between the two is about the time it takes a wave to travel from the earthquake up to the surface and back down, so a deeper earthquake has a longer delay. At stations a few hundred kilometers away, though, the crust scatters both waves into an overlapping sequence of reverberations tens of seconds long, and the echo can't be seen.

This project developed a way to dig that echo out. It compares each recording with shifted copies of itself, so a pattern that repeats after a fixed delay shows up as a peak, and summing the results across a group of distant stations boosts that peak. Scattering scrambles each station's recording differently and largely averages out, while the echo repeats at the same delay at every station and adds up. Tested on 33 earthquakes in Southern California, using only stations 300 to 1000 km away, the method's depths differed from those of the dense local network by 0.9 km on average.

This was one of my two general exam projects for the PhD qualifying exam at MIT; the other was the [nonlinear soil project](/projects/nonlinear_soil/). It builds on Rongrong Lu's [2008 MIT PhD thesis](http://hdl.handle.net/1721.1/43151), which used time-reversed acoustics to locate earthquakes and showed that comparing a scattered recording with itself should bring out the echo. I developed the time-frequency correlation method described here, ran the synthetic tests, and processed and analyzed all 33 earthquakes. It was written up as an appendix to a draft of my thesis, but neither exam project went into the final thesis, which is on an unrelated topic. This one was never published.

<div class="mt-5"></div>

## The Method

<div class="row mt-3">
    <div class="col-md-10 mx-auto">
        {% include figure.liquid loading="eager" path="assets/img/focal_depth_schematic.svg" class="img-fluid rounded z-depth-1" alt="A cross-section through the crust with the mantle below, not to scale. A red star marks a shallow earthquake at depth D. A solid line, Pg, leaves the earthquake heading down, travels through the crust and comes back up to three blue station triangles 300 to 1000 km away. A dashed line, pPg, first goes straight up to the surface, bounces off it, then follows almost the same path to the stations. Small dark patches through the crust stand for the rock variations that scatter both waves." caption="The direct wave (Pg) and its echo off the surface (pPg) travel nearly the same path through the crust, so they are scattered the same way. The delay between them depends on the depth D. Redrawn from Figure E.1 of the draft thesis; not to scale." %}
    </div>
</div>

**The idea.** Because the direct wave and the echo leave the earthquake only a few kilometers apart and then follow almost the same path, the crust scatters them the same way. Each station's recording is then the earthquake's pulse, plus a delayed copy of the same pulse, smeared out by that station's own scattering. If the scattering is random enough, comparing the recording with itself at every possible time shift (an autocorrelation) cancels it out, leaving a central peak at zero shift and a smaller peak at the echo delay. The more scattered energy the analysis includes, and the more stations it adds up, the cleaner that peak should be.

**What I added.** The time-frequency correlation method compares each recording with copies of itself shifted in frequency as well as in time. This is the ambiguity function that radar and sonar use to pick out a target's echo. Depending on how the fault is oriented, the echo can leave the earthquake with the same polarity as the direct wave or the opposite one, and the bounce off the surface flips it again. Working with a complex form of each recording that follows its envelope, rather than the raw seismic traces, makes each station's comparison insensitive to that. The result is a two-dimensional pattern, a fingerprint of the earthquake's own pulse, that repeats at the echo delay and is easier to pick out than a single bump. Adding the patterns from every station strengthens what they share and averages out what they don't.

**Testing it.** Synthetic recordings were built from a source pulse and its echo 3.0 s later, each scrambled by its own random scattering. No echo is visible in any of the recordings, but the method recovers it clearly (left panel below).

**Real earthquakes.** The test set was 33 earthquakes from the Southern California Earthquake Data Center catalog, recorded from 2001 to 2007, of magnitude 3.1 to 5.2 and catalog depth 2 to 16 km. All had the catalog's best location quality, meaning depths good to within 2 km, from the dense local network. For each earthquake I picked 4 to 19 broadband stations 300 to 1000 km away, most within a 90° range of directions, and analyzed the vertical ground motion over a window long enough to hold the scattered tail. Each measured delay was turned into a depth with the Southern California 3-D velocity model under the epicenter, assuming the echo traveled straight up and back.

<div class="row mt-3">
    <div class="col-12">
        {% include figure.liquid loading="eager" path="assets/img/focal_depth_tfc.png" class="img-fluid rounded z-depth-1" alt="Two line plots of normalized correlation amplitude against time shift from minus 8 to plus 8 seconds, each with a black and a red curve and a dashed blue vertical line. a, synthetic test: a central peak of 1 at zero and clear side peaks of about 0.3 at plus and minus 3 seconds, where the dashed line sits. b, earthquake 28: a narrower central peak of 1 and small side peaks of about 0.1 near plus and minus 2.6 seconds, at the dashed line." caption="Output of the method, added up over all stations, for a) the synthetic test, with the echo 3.0 s after the direct wave, and b) earthquake #28, picked at 2.6 s. Black compares each recording with time-shifted copies only; red also sums over the frequency shifts. The dashed blue line marks the echo delay. From Figures E.4 and E.9 of the draft thesis." %}
    </div>
</div>

Earthquake #28, a magnitude 4.6 under Chatsworth in Los Angeles' San Fernando Valley on 9 August 2007, shows how the real data compare. With 16 stations 308 to 900 km to the north and northwest, the method found an echo 2.6 s after the direct wave, a depth of 6.1 km against the catalog's 7.6 km. The echo peak is there, but much weaker than in the synthetic test: about a tenth of the main peak rather than a third.

<div class="mt-5"></div>

## What It Showed

<div class="row mt-3">
    <div class="col-md-8 mx-auto">
        {% include figure.liquid loading="eager" path="assets/img/focal_depth_results.svg" class="img-fluid rounded z-depth-1" alt="A scatter plot of 33 dots, catalog depth on the horizontal axis and depth from distant stations on the vertical axis, both 0 to 17 km. The dots lie close to a dashed diagonal line of perfect agreement and all but one fall inside a shaded band 2 km either side of it. A solid blue best-fit line with R squared 0.93 runs slightly above the diagonal for shallow earthquakes and slightly below it for the deepest. Earthquake 28, at catalog 7.6 km and 6.1 km from distant stations, is circled in red." caption="Depths from distant stations against catalog depths for the 33 test earthquakes. The shaded band is the catalog's own uncertainty of 2 km. Redrawn from Figure E.11 of the draft thesis using the exact values in its Table E.2." %}
    </div>
</div>

- **Distant stations can measure depth.** Using only stations 300 km or more away, the depths differed from the local-network catalog by 0.9 km on average, and 32 of the 33 fell within the catalog's own 2 km uncertainty.
- **Best for shallow earthquakes.** For the 16 earthquakes shallower than 8 km, the average difference was 0.6 km. These are the earthquakes whose depths are usually hardest to get from arrival times.
- **Deep earthquakes come out too shallow.** For the 9 earthquakes 12 km or deeper, the method's depths averaged 1.1 km shallower than the catalog. One explanation is that the paths of the direct wave and the echo separate more near a deeper source, so they are no longer scattered the same way.

**What's still open.** The idea is sound in principle, but in practice the method had real problems, and it was never published:

- Each echo delay was picked by hand, and the filter that removes low frequencies was adjusted from one earthquake to the next (cutoffs from 0.5 to 3 Hz). An automated version with fixed settings would be needed before the method could be used routinely.
- On real data the echo peak was weak, much weaker than in the synthetic tests, so picking it took judgment.
- The catalog depths aren't exact either; agreement within 2 km is about as close as this comparison can show. Explosions, whose depths are known, would make a sharper test.
- The method assumes the echo has the same strength and polarity, relative to the direct wave, at every station in the group. An earthquake radiates in a four-lobed pattern, with opposite polarity in neighboring lobes, so that only holds over a limited range of directions. That is why each station group was kept narrow, and a group that straddles a polarity change would partly cancel its own echo. An explosion pushes out about equally in every direction, so it doesn't have this problem.
- The test covered 33 earthquakes in one region, used only the vertical component of motion, and assumed the echo traveled straight up and back through a known velocity model.

The draft also proposed applying the same approach to other echoes, such as the shear-wave echo, and checking the delays against each other to reduce the uncertainty in each pick.
