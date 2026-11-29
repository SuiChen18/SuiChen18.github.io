---
permalink: /projects/deepspacepulse/
title: "DeepSpacePULSE"
layout: single
author_profile: true

---

# Autonomous X-ray Pulsar Navigation

## Project Overview

DeepSpacePULSE (A New X-ray Pulsar Navigation System for Deep Space Exploration) investigated the feasibility of using X-ray pulsars as natural navigation beacons for autonomous spacecraft navigation. Unlike conventional navigation methods that rely on ground-based tracking or Earth-based infrastructure, X-ray pulsars offer stable celestial references that can support spacecraft state estimation independently of their distance from Earth.

The project was developed at both Politecnico di Milano, Italy and Institute of Space Sciences (ICE-CSIC) in Barcelona, Spain. As the project lead, I developed the end-to-end X-ray pulsar navigation algorithm pipeline, covering pulsar characterisation and selection, observation-based measurement modelling, observation strategy and onboard navigation filtering.

## Autonomous X-ray Pulsar Navigation

The navigation architecture integrates pulsar selection, X-ray observation modelling and spacecraft state estimation. Real observations from NASA's NICER mission were used to develop an observation-driven measurement model, allowing navigation performance to be assessed under realistic detector conditions.

An Extended Kalman Filter (EKF) was implemented for onboard spacecraft state estimation. The overall framework also accounts for pulsar timing stability, spacecraft–pulsar geometry and source visibility when selecting suitable pulsars for navigation.

<figure class="project-figure">
  <img src="/images/projects/deepspacepulse/XNAV scheme.png"
       alt="XNAV scheme"
       style="width: 100%;">
  <figcaption>
    Figure 1. Overall X-ray pulsar navigation architecture.
  </figcaption>
</figure>

<figure class="project-figure">
  <img src="/images/projects/deepspacepulse/xnav_navigation.png"
       alt="XNAV navigation"
       style="width: 100%;">
  <figcaption>
    Figure 2. X-ray pulsar navigation blocks.
  </figcaption>
</figure>

## Navigation Performance and Results

The navigation framework was evaluated in two representative scenarios: a spacecraft on an Earth–Jupiter interplanetary transfer and a satellite in a 600 km Low Earth Orbit (LEO).

The simulations investigated the effects of pulsar selection, detector effective area, observation duration and timing-model uncertainty on navigation performance. A key finding was the trade-off between short-term positioning accuracy and long-term autonomous operation.

**[Placeholder: Insert LEO navigation performance plot here]**

*Figure 2. XNAV positioning performance in Low Earth Orbit.*

**[Placeholder: Insert Earth–Jupiter transfer navigation results here]**

*Figure 3. XNAV positioning performance during an Earth–Jupiter transfer.*

**[Placeholder: Insert pulsar timing stability / long-term navigation comparison here]**

*Figure 4. Comparison of navigation performance using pulsar combinations with different timing stability.*

## Research Impact

The results show that practical autonomous X-ray pulsar navigation requires more than selecting the brightest available pulsars. Navigation accuracy, pulsar timing stability, observation geometry and source visibility must be considered together.

The work establishes an end-to-end framework for assessing these factors and their combined effects on spacecraft navigation performance, supporting the development of future compact and autonomous XNAV systems for deep-space exploration.


[Back to Projects & Missions](/projects/)

