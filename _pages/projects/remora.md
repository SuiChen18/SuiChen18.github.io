---
permalink: /projects/remora/
title: "REMORA"
layout: single
author_profile: true

---

# Autonomous GNC for Small-Body Proximity Operations

## Project Overview

REMORA (REndezvous Mission for Orbital Reconstruction of Asteroids) is a research project focused on developing autonomous guidance, navigation and control (GNC) capabilities for spacecraft operations near small bodies. The work investigates how spacecraft can navigate and perform proximity operations autonomously, with limited reliance on ground-based intervention.

My contribution focuses on the development and assessment of autonomous GNC algorithms, including image-based optical navigation, spacecraft guidance, translational control and attitude manoeuvres. The initial activity focuses on autonomous hovering near an asteroid, establishing a basis for further proximity operations research.

## Autonomous Hovering Concept

The autonomous hovering concept considers a spacecraft maintaining its position within a defined region relative to an asteroid. 

<figure class="project-figure">
  <img src="/images/projects/remora/hover_figure.png"
       alt="Autonomous hovering concept"
       style="width: 50%;">
  <figcaption>
    Figure 1. Autonomous hovering concept and asteroid-centred reference frame.
  </figcaption>
</figure>


## Autonomous GNC Architecture

The proposed GNC architecture integrates navigation, guidance and control blocks to support autonomous hovering operations. 

<figure class="project-figure">
  <img src="/images/projects/remora/hover_GNC_flowchart.png"
       alt="Autonomous GNC Architecture"
       style="width: 90%;">
  <figcaption>
    Figure 2. Overall architecture of the autonomous hovering GNC system.
  </figcaption>
</figure>


## Image Processing

<figure class="project-figure">
  <img src="/images/projects/remora/asteroid_animation_with_footnote.gif"
       alt="Asteroid animation"
       style="width: 70%;">
  <figcaption>
    Figure 3. Synthetic asteroid generated during asteroid approaching.
  </figcaption>
</figure>

<figure class="project-figure">
  <img src="/images/projects/remora/features_outliers_ORB_0-7_anglethre0-2_5km.png"
       alt="ORB result"
       style="width: 80%;">
  <figcaption>
    Figure 4. Feature detection and tracking.
  </figcaption>
</figure>

## Hovering GNC Simulation

The GNC algorithms are assessed through numerical simulations of spacecraft hovering near an asteroid. 

<figure class="project-figure">
  <img src="/images/projects/remora/hoverTraj_5km_48hrs_box40.png"
       alt="Hovering simulation"
       style="width: 100%;">
  <figcaption>
    Figure 5. Simulation of autonomous spacecraft hovering near an asteroid.
  </figcaption>
</figure>


## Laboratory Facilities and Team

Hardware testing of the GNC algorithms is planned at the University of Liverpool's Zero-G AstroLab, which offers facilities for experimental testing.

<figure class="project-figure">
  <img src="/images/projects/remora/zerogLab.png"
       alt="ZeroG AstroLab facility"
       style="width: 80%;">
  <figcaption>
    Figure 6. Testing facilities in the Zero-G AstroLab, University of Liverpool.
  </figcaption>
</figure>

<figure class="project-figure">
  <img src="/images/projects/remora/zerogLab_team.png"
       alt="ZeroG AstroLab facility"
       style="width: 80%;">
  <figcaption>
    Figure 7. REMORA research team at the Zero-G AstroLab, University of Liverpool.
  </figcaption>
</figure>



[Back to Projects & Missions](/projects/)
