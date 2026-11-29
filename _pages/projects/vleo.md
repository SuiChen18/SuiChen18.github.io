---
permalink: /projects/vleo/
title: "VLEO Satellite Operations"
author_profile: true

---

# Orbital Dynamics and Propulsion-Based Orbit Maintenance in VLEO

## Project Overview

Very Low Earth Orbit (VLEO) offers advantages for Earth observation and satellite communications, including improved imaging resolution and shorter communication links. However, the increased atmospheric drag at these altitudes leads to rapid orbital decay, making accurate orbit prediction and regular orbit maintenance essential for sustained operations.

This research was conducted in collaboration with researchers at Nanyang Technological University (NTU), Singapore, in the context of the ELITE (Extremely Low-Earth Imaging and Technology Explorer) satellite programme. ELITE is an NTU-led satellite development programme investigating sustained spacecraft operations in VLEO.

My work focused on analysing orbital decay and developing electric propulsion-based orbit maintenance strategies. The study considered the effects of atmospheric density uncertainty and solar activity on orbital evolution, and assessed the manoeuvre requirements for maintaining the satellite at different operational altitudes.

## Solar Activity Prediction and Orbital Decay 

Solar activity was forecast using observations from previous solar cycles and incorporated into the atmospheric density model.

<figure class="project-figure">
  <img src="/images/projects/vleo/SC25pre_2.png"
       alt="Solar cycle 25 prediction"
       style="width: 70%;">
  <figcaption>
    Figure 1. Prediction of Solar Cycle 25 based on observation data from the previous solar cycles.
  </figcaption>
</figure>

A numerical orbit propagation was developed to predict the satellite's orbital evolution under atmospheric drag and other perturbations in VLEO. Under the adopted Solar Cycle 23-based forecast, the satellite was predicted to re-enter the atmosphere approximately two months after deployment at 300 km if no orbit maintenance manoeuvres were performed.

<figure class="project-figure">
  <img src="/images/projects/vleo/decay_traj_comparison_J2.png"
       alt="Traj decay"
       style="width: 70%;">
  <figcaption>
    Figure 2. Predicted orbital decay under different solar activity models.
  </figcaption>
</figure>


## Orbit Maintenance and Manoeuvre Strategies

Electric propulsion manoeuvre strategies were investigated to compensate for atmospheric drag and maintain the desired operational altitude. The analysis considered different target altitudes, allowable altitude drops, and thruster firing durations. The ΔV requirements, thrusting frequency and thrust magnitude for different orbit maintenance strategies were quantified.

<figure class="project-figure">
  <img src="/images/projects/vleo/deltaV_contour.png"
       alt="Traj decay"
       style="width: 70%;">
  <figcaption>
    Figure 3. Orbit maintenance ΔV requirements across different operational altitudes and altitude drop thresholds.
  </figcaption>
</figure>

<figure class="project-figure">
  <img src="/images/projects/vleo/deltaV_contour.png"
       alt="Traj decay"
       style="width: 70%;">
  <figcaption>
    Figure 4. Orbit maintenance thrusting frequency requirements across different operational altitudes and altitude drop thresholds.
  </figcaption>
</figure>


[Back to Projects & Missions](/projects/)
