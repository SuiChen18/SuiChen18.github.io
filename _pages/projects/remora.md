---
permalink: /projects/remora/
title: "REMORA"
layout: single
author_profile: true

---

# Autonomous GNC for Small-Body Proximity Operations

## Project Overview

REMORA(REndezvous Mission for Orbital Reconstruction of Asteroids) is a research project focused on developing autonomous guidance, navigation and control (GNC) capabilities for spacecraft operations near small bodies. The work investigates how spacecraft can navigate and perform proximity operations autonomously, with limited reliance on ground-based intervention.

My contribution focuses on the development and assessment of autonomous GNC algorithms, including image-based optical navigation, spacecraft guidance, translational control and attitude manoeuvres. The initial activity focuses on autonomous hovering near an asteroid, establishing a basis for further proximity operations research.

## Autonomous Hovering Concept

The autonomous hovering concept considers a spacecraft maintaining its position within a defined region relative to an asteroid. The concept establishes the reference frame and operational geometry used by the onboard GNC system.

<figure class="project-figure">
  <img src="/images/projects/remora/hover_figure.png"
       alt="Autonomous hovering concept"
       style="width: 50%;">
  <figcaption>
    Figure 1. Autonomous hovering concept and asteroid-centred reference frame.
  </figcaption>
</figure>


## Autonomous GNC Architecture

The proposed GNC architecture integrates navigation, guidance and control to support autonomous hovering operations. The navigation system estimates the spacecraft state, while the guidance and control algorithms monitor its position relative to the hovering region and calculate corrective manoeuvres when required. An attitude-control function aligns the spacecraft thruster with the commanded manoeuvre direction.

<figure class="project-figure">
  <img src="/images/projects/remora/hover_GNC_flowchart.png"
       alt="Autonomous hovering concept"
       style="width: 60%;">
  <figcaption>
    Figure 2. Overall architecture of the autonomous hovering GNC system.
  </figcaption>
</figure>


## Hovering Simulation

The GNC algorithms are assessed through numerical simulations of spacecraft hovering near an asteroid. The simulations examine the spacecraft trajectory, its motion relative to the hovering region and the manoeuvres required to maintain the desired position.

**[Placeholder: Insert hovering simulation animation here]**

*Figure 3. Simulation of autonomous spacecraft hovering near an asteroid.*

## Laboratory Facilities and Team

Hardware testing of the hovering GNC algorithms is planned at the University of Liverpool's Zero-G AstroLab. The laboratory offers facilities for experimental testing of spacecraft guidance, navigation and control systems.

**[Placeholder: Insert ZeroG-Astro laboratory photograph here]**

*Figure 4. ZeroG-Astro laboratory facilities, University of Liverpool.*

**[Placeholder: Insert group photograph here]**

*Figure 5. REMORA research team at the ZeroG-Astro laboratory.*





[Back to Projects & Missions](/projects/)
