---
permalink: /projects/starlink/
title: "Starlink Conjunction Analysis"
layout: single
author_profile: true

---

# Satellite Conjunction Characterisation and Assessment

## Project Overview

The rapid growth of large satellite constellations such as Starlink is increasing the number of spacecraft operating in Low Earth Orbit (LEO). While operational satellites can perform collision avoidance manoeuvres, a spacecraft that loses its orbit-maintenance capability may drift from its nominal orbit and create close approaches with other satellites in the same constellation.

This research investigated these self-induced, or *endogenous*, conjunctions within the Starlink constellation. The aim was to understand how the geometry and relative motion of satellite pairs influence close approaches, and how this information could support future collision avoidance planning.

## Conjunction Detection and Dynamical Analysis

A high-resolution conjunction assessment framework was developed to identify close approaches between a failed satellite and the remaining operational spacecraft. The analysis considered the natural orbital evolution of the failed spacecraft under perturbations, while the other satellites maintained their nominal orbits.

The initial study examined the Starlink Generation 1 constellation using satellite orbital data. The work was subsequently extended to a proposed Generation 2A configuration, covering three orbital shells. For this larger constellation, a multi-stage smart sieve method was implemented to improve conjunction detection efficiency while retaining high detection resolution.

<figure class="project-figure">
  <img src="/images/projects/starlink/initial3D_shell2.png"
       alt="Starlink initial3D_shell2"
       style="width: 70%;">
  <figcaption>
    Figure 1. Starlink Generation 2A constellation configuration (Shell 2).
  </figcaption>
</figure>

<figure class="project-figure">
  <img src="/images/projects/starlink/simulation_florchart.png"
       alt="Starlink simulation_florchart"
       style="width: 70%;">
  <figcaption>
    Figure 2. Conjunction assessment simulation flowchart.
  </figcaption>
</figure>

## Conjunction Classification

<figure class="project-figure">
  <img src="/images/projects/starlink/EncAngle_categories_00054.pdf"
       alt="Starlink categories"
       style="width: 70%;">
  <figcaption>
    Figure 3. Classification of conjunctions according to their encounter geometry and relative velocity.
  </figcaption>
</figure>

## Relative Motion between Satellites in Conjunction

<figure class="project-figure">
  <img src="/images/projects/starlink/refined_traj_linear_maxDeltaV.png"
       alt="Starlink refined_traj_linear_maxDeltaV"
       style="width: 70%;">
  <figcaption>
    Figure 4. Relative motion between two satellites in conjunction with high relative velocity.
  </figcaption>
</figure>

<figure class="project-figure">
  <img src="/images/projects/starlink/refined_traj_CW_minDeltaR.png"
       alt="Starlink refined_traj_CW_minDeltaR"
       style="width: 70%;">
  <figcaption>
    Figure 5. Relative motion between two satellites in conjunction with low relative velocity.
  </figcaption>
</figure>


## Relevance to Space Safety & Space Situational Awareness

This work highlights the importance of considering not only the number of close approaches, but also their underlying orbital dynamics. Understanding the encounter geometry, relative velocity and location can help distinguish different conjunction scenarios and support the selection of suitable collision avoidance strategies for large satellite constellations.

This work contributes to a better understanding of the dynamics of close encounters within large satellite constellations, and how different conjunction scenarios may require different collision avoidance responses. The results are important for developing more effective space situational awareness and more autonomous, resilient collision avoidance strategies in an increasingly congested orbital environment.


[Back to Projects & Missions](/projects/)

