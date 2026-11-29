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

In the video below, I introduce the X-ray pulsar navigation concept and its potential application to sustainable space exploration.

<div class="project-video">
  <iframe
    src="https://www.youtube-nocookie.com/embed/X1BHo7fR-Hg"
    title="DeepSpacePULSE: X-ray Pulsar Navigation"
    allowfullscreen>
  </iframe>
</div>

## Autonomous X-ray Pulsar Navigation

The navigation architecture integrates pulsar selection, X-ray observation modelling and spacecraft state estimation. Real observations from NASA's NICER mission were used to develop an observation-driven measurement model, allowing navigation performance to be assessed under realistic detector conditions.

An Extended Kalman Filter (EKF) was implemented for onboard spacecraft state estimation. The overall framework also accounts for pulsar timing stability, spacecraft-pulsar geometry and source visibility when selecting suitable pulsars for navigation.

<figure class="project-figure">
  <img src="/images/projects/deepspacepulse/XNAV scheme.png"
       alt="XNAV scheme"
       style="width: 70%;">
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

<figure class="project-figure">
  <img src="/images/projects/deepspacepulse/filter_pos_RTN_crab_3_6hrs_20MC_LEO.png"
       alt="XNAV filter pos results"
       style="width: 70%;">
  <figcaption>
    Figure 3. X-ray pulsar navigation EKF performance.
  </figcaption>
</figure>


## Research Impact

The work establishes an end-to-end framework for assessing several pulsar selection criteria and their combined effects on spacecraft navigation performance, supporting the development of future compact and autonomous XNAV systems for Earth-based and deep-space exploration.


[Back to Projects & Missions](/projects/)

