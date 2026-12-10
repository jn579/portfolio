---
layout: project
title: Pedestrian Bridge Design
description: 
featured: false   # change to true to always show this project on your home page
image: /assets/images/radio-machine-cad.jpg
imagealt: Line-art CAD drawing of a vintage tabletop radio, with four vacuum tubes and a tuning coil mounted above the dial and speaker grilles
---

> 📄 **Example page.** Replace all of it with your own project. The Latin text below is
> filler, here to show what a finished page looks like.

## Executive Summary


To provide the Ithaca community with a safe, lightweight pedestrian crossing across a 12.0 m gorge, this project develops and verifies a symmetric, planar pin-jointed truss bridge designed to support a 30 kN distributed pedestrian load (15 kN per longitudinal truss) while minimizing structural mass.

Using an **inverted (sagging) bottom-chord truss configuration** spanning six 2.0 m bays, tapering from 2.8 m high at the pin-and-roller supports to 2.0 m at midspan, the final design optimizes member sizing with **6061-T6 aluminum hollow square tubing** (60 × 60 × 4 mm for primary compression members and 35 × 35 × 3 mm for tension, vertical, and zero-force members).

Accounting for both pedestrian tributary loads and structural self-weight, the final two-truss system achieves a total structural truss mass of **160.2 kg** (80.1 kg per truss), maintains a minimum factor of safety of **2.90** against Euler buckling (≥ 2.0 required), and limits maximum midspan vertical deflection to **6.34 mm** (≤ 25.0 mm allowable).

## Geometry & Initial Sketches
To select the most efficient structural geometry before detailed optimization, **Candidate A (Constant-Height Pratt Truss, h = 2.4 m)** and **Candidate B (Inverted Bottom-Chord Truss, h = 2.8 m → 2.0 m)** were evaluated under identical tributary loads (1.25 kN ends, 2.50 kN interior) and two-size 6061-T6 aluminum tube sizing.

<table class="truss-table">
  <thead>
    <tr>
      <th>Comparison Metric</th>
      <th>Candidate A: Constant-Height Pratt</th>
      <th>Candidate B: Inverted Bottom-Chord</th>
      <th>Engineering Advantage</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Total Member Length (1 Truss)</td>
      <td>59.54 m</td>
      <td><strong>57.07 m</strong></td>
      <td>Saves 4.94 m of tubing across bridge</td>
    </tr>

    <tr>
      <td>Zero-Force Members</td>
      <td>2 (HA, NG)</td>
      <td><strong>5</strong> (HA, HI, KD, MN, NG)</td>
      <td>Eliminates heavy outer top-chord compression</td>
    </tr>

**Selection Conclusion:** Although Candidate B experiences a slightly higher midspan chord force ($11.25\text{ kN}$ vs. $9.38\text{ kN}$) due to its shallower $2.0\text{ m}$ midspan depth, it remains well within stress and deflection limits ($6.34\text{ mm} \le 25\text{ mm}$) while reducing total structural mass by **23.8 kg**. Candidate B was therefore selected for full verification.
## Free Body Diagrams
## Member-Force Analysis
## Material & Cross-Section Selection
## Vertical Deflection (Virtual Work)
## Design Iterations & Mass

## Final Drawing & Recommendations

<table class="truss-table">
  <thead>
    <tr>
      <th>Member(s)</th>
      <th>Length (m)</th>
      <th>Internal Force (kN)</th>
      <th>Sense</th>
    </tr>
  </thead>
  <tbody>
    <tr><td>HA, NG</td><td>2.800</td><td>0.00</td><td>Zero-force</td></tr>
    <tr><td>HI, MN</td><td>2.000</td><td>0.00</td><td>Zero-force</td></tr>
    <tr><td>KD</td><td>2.000</td><td>0.00</td><td>Zero-force</td></tr>

    <tr><td>AI, GM</td><td>3.441</td><td>-8.96</td><td>Compression</td></tr>
    <tr><td>IJ, LM</td><td>2.000</td><td>-9.52</td><td>Compression</td></tr>
    <tr><td>JK, KL</td><td>2.000</td><td>-11.25</td><td>Compression</td></tr>
    <tr><td>JC, LE</td><td>2.100</td><td>-1.73</td><td>Compression</td></tr>

    <tr><td>AB, FG</td><td>2.040</td><td>+5.31</td><td>Tension</td></tr>
    <tr><td>BC, EF</td><td>2.022</td><td>+5.27</td><td>Tension</td></tr>
    <tr><td>CD, DE</td><td>2.002</td><td>+9.54</td><td>Tension</td></tr>
    <tr><td>IB, MF</td><td>2.400</td><td>+2.76</td><td>Tension</td></tr>
    <tr><td>IC, ME</td><td>2.900</td><td>+6.26</td><td>Tension</td></tr>
    <tr><td>JD, LD</td><td>2.828</td><td>+2.44</td><td>Tension</td></tr>
  </tbody>
</table>