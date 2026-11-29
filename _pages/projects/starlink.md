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

**[Placeholder: Insert constellation simulation or conjunction detection flowchart]**

*Figure 1. Starlink constellation configuration and conjunction assessment framework.*

## Key Findings

The analysis showed that conjunctions within a constellation can have substantially different encounter geometries and relative velocities. Three main types were identified:

- **Coplanar conjunctions:** Low-relative-velocity encounters between satellites in nearly the same orbital plane, largely driven by differential drag.
- **Near-coplanar conjunctions:** Encounters between satellites in closely spaced orbital planes, often occurring at higher latitudes.
- **Out-of-plane conjunctions:** Higher-relative-velocity encounters between satellites in more widely separated orbital planes, with many occurring closer to the equator.

The Generation 1 study also found that 55.64% of the detected conjunctions involved satellites still raising their orbits. Coplanar conjunctions had collision probabilities around 10⁻⁷, approximately one order of magnitude higher than the other two categories.

In the Generation 2A follow-on analysis, 19,964 conjunction pairs with miss distances below 1 km were identified over a 10-day simulation. The results showed that the three conjunction types occurred in different proportions, with out-of-plane encounters accounting for the largest share.

**[Placeholder: Insert conjunction location or relative-velocity classification results]**

*Figure 2. Classification of conjunctions according to their encounter geometry and relative velocity.*

## Relevance to Space Safety

This work highlights the importance of considering not only the number of close approaches, but also their underlying orbital dynamics. Understanding the encounter geometry, relative velocity and location can help distinguish different conjunction scenarios and support the selection of suitable collision avoidance strategies for large satellite constellations.


[Back to Projects & Missions](/projects/)

