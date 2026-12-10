---
layout: project
title: Pedestrian Bridge Design
description: 
featured: false   # change to true to always show this project on your home page
image: /assets/images/Front Cover.jpg
imagealt: Azure Magazine HighLine Bridge
permalink: /projects/pedestrianbridgedesign/
---

## Executive Summary

To provide the Ithaca community with a safe, lightweight pedestrian crossing across a 12.0 m gorge, this project develops and verifies a symmetric planar pin-jointed truss bridge designed to support a 30 kN distributed pedestrian load while minimizing structural mass.

Using an **inverted bottom-chord truss configuration** spanning six 2.0 m bays, tapering from 2.8 m at the supports to 2.0 m at midspan, the final design optimizes member sizing with **6061-T6 aluminum hollow square tubing**.

The final two-truss system achieves a total structural mass of **160.2 kg**, maintains a minimum factor of safety of **2.90**, and limits maximum midspan deflection to **6.34 mm**.

## Geometry & Initial Sketches

<img src="{{'/assets/images/pratt2 final.png' | relative_url }}" alt="External Image" width="500">
<img src="{{'/assets/images/design final.png' | relative_url }}" alt="External Image" width="500">


<table>
  <thead>
    <tr>
      <th>Geometric / Statics Metric</th>
      <th>Candidate A: Constant-Height Pratt (h = 2.4 m)</th>
      <th>Candidate B: Inverted Bottom-Chord (h = 2.8 m &rarr; 2.0 m)</th>
      <th>Structural Advantage</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>Total Member Length (1 Truss)</strong></td>
      <td>59.54 m (25 members)</td>
      <td><strong>57.07 m</strong> (25 members)</td>
      <td><strong>4.1% shorter</strong> baseline bar length (saves 2.47 m per truss)</td>
    </tr>
    <tr>
      <td><strong>Zero-Force Members</strong></td>
      <td>2 (HA, NG)</td>
      <td><strong>5</strong> (HA, HI, KD, MN, NG)</td>
      <td>Eliminates outer top-chord forces completely</td>
    </tr>
    <tr>
      <td><strong>Compression Members Subject to Buckling</strong></td>
      <td>10 members (21.60 m total)</td>
      <td><strong>6 members</strong> (14.88 m total)</td>
      <td>Verticals IB, MF switch to tension; <strong>31% less</strong> compression length</td>
    </tr>
    <tr>
      <td><strong>Max Chord Force (External Load)</strong></td>
      <td>9.38 kN</td>
      <td>11.25 kN</td>
      <td>Slightly higher midspan force due to 2.0 m midspan height</td>
    </tr>
  </tbody>
</table>

<p>
  <strong>Selection Conclusion:</strong> Although Candidate B carries a slightly higher midspan chord force (11.25 kN vs. 9.38 kN) due to its shallower 2.0 m midspan depth, it reduces total member length by 2.47 m per truss, creates five zero-force members, and cuts total compression-member length by 31% (from 21.60 m to 14.88 m). Candidate B was therefore selected for full analysis and sizing.
</p>

## Free Body Diagrams and Member-Force Analysis
<img src="{{'/assets/images/calcs.png' | relative_url }}" alt="External Image" width="500">

[View Full Member Force Calculations (PDF)]({{ '/assets/pins.pdf' | relative_url }})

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

## Material & Cross-Section Selection
<img src="{{'/assets/images/cross section.png' | relative_url }}" alt="External Image" width="500">
<img src="{{'/assets/images/alum alloy.png' | relative_url }}" alt="External Image" width="500">
<img src="{{'/assets/images/amin.jpg' | relative_url }}" alt="External Image" width="500">

## Vertical Deflection (Virtual Work)

Using **Aluminum Alloy 6061-T6** (E = 69.64 GPa, ρ = 2713 kg/m³, σᵧ = 241.3 MPa) and a uniform **60 mm × 60 mm × 4 mm hollow square tube** (A = 8.96 × 10⁻⁴ m², I = 4.707 × 10⁻⁷ m⁴, EA = 62,397 kN):

The virtual forces *nᵢ* (for a 1 kN downward unit load at midspan Joint D) depend only on truss geometry and remain unchanged.

<table class="truss-table">
  <thead>
    <tr>
      <th>Member Pair</th>
      <th>n<sub>i</sub></th>
      <th>F<sub>i</sub> (kN)</th>
      <th>L<sub>i</sub> (m)</th>
      <th>2·n<sub>i</sub>F<sub>i</sub>L<sub>i</sub> (kN²·m)</th>
    </tr>
  </thead>
  <tbody>
    <tr><td>AI, GM</td><td>-0.7169</td><td>-8.961</td><td>3.441</td><td>44.21</td></tr>
    <tr><td>IJ, LM</td><td>-0.9524</td><td>-9.524</td><td>2.000</td><td>36.28</td></tr>
    <tr><td>JK, KL</td><td>-1.5000</td><td>-11.250</td><td>2.000</td><td>67.50</td></tr>
    <tr><td>JC, LE</td><td>-0.5476</td><td>-1.726</td><td>2.100</td><td>3.97</td></tr>
    <tr><td>AB, FG</td><td>+0.4250</td><td>+5.312</td><td>2.040</td><td>9.21</td></tr>
    <tr><td>BC, EF</td><td>+0.4213</td><td>+5.267</td><td>2.022</td><td>8.97</td></tr>
    <tr><td>CD, DE</td><td>+0.9534</td><td>+9.536</td><td>2.002</td><td>36.40</td></tr>
    <tr><td>IB, MF</td><td>+0.0208</td><td>+2.761</td><td>2.400</td><td>0.28</td></tr>
    <tr><td>IC, ME</td><td>+0.7768</td><td>+6.258</td><td>2.900</td><td>28.19</td></tr>
    <tr><td>JD, LD</td><td>+0.7745</td><td>+2.441</td><td>2.828</td><td>10.69</td></tr>
  </tbody>
  <tfoot>
    <tr>
      <th colspan="4">Total Σ(n<sub>i</sub>F<sub>i</sub>L<sub>i</sub>)</th>
      <th>245.70 kN²·m</th>
    </tr>
  </tfoot>
</table>

Dividing by **EA = 62,397 kN** gives the midspan vertical deflection before self-weight:

**Δ<sub>D,ext</sub> = 245.70 / 62,397 = 0.003938 m = 3.94 mm**

**PASS** (3.94 mm ≤ 25 mm allowable)

## Design Iterations & Mass

<h2>Comparison of Design Iterations</h2>
<p>
  After selecting the inverted bottom-chord geometry, three material and cross-section iterations were evaluated to satisfy factor-of-safety (&ge; 2.0) and vertical deflection (&le; 25 mm) limits while minimizing structural weight.
  Each iteration answers one clear question: first whether a uniform 6061-T6 aluminum square tube works under external loads, next whether it still holds up once its own weight is included, and finally whether downsizing lighter members reduces mass without sacrificing safety.
</p>

<table>
  <thead>
    <tr>
      <th>Iteration</th>
      <th>Tube Section(s)</th>
      <th>Loads Included</th>
      <th>Single Truss Mass</th>
      <th>Total Truss Mass (2 Trusses)</th>
      <th>Min FS</th>
      <th>Max Deflection</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>Iteration 1</strong><br>(Initial Sizing)</td>
      <td>60 &times; 60 &times; 4 mm (all members)</td>
      <td>External load only</td>
      <td>138.7 kg</td>
      <td>277.4 kg</td>
      <td>3.05 (Buckling on AI)</td>
      <td>3.94 mm</td>
    </tr>
    <tr>
      <td><strong>Iteration 2</strong><br>(Self-Weight Check)</td>
      <td>60 &times; 60 &times; 4 mm (all members)</td>
      <td>External load + self-weight (&times;1.0907)</td>
      <td>138.7 kg</td>
      <td>277.4 kg</td>
      <td>2.80 (Buckling on AI)</td>
      <td>4.29 mm</td>
    </tr>
    <tr>
      <td><strong>Iteration 3</strong><br>(Final Weight Optimization)</td>
      <td>60 &times; 60 &times; 4 mm (heavy compression)<br>35 &times; 35 &times; 3 mm (other members)</td>
      <td>External load + updated self-weight (&times;1.0524)</td>
      <td><strong>80.1 kg</strong></td>
      <td><strong>160.2 kg</strong></td>
      <td><strong>2.90</strong> (Buckling on AI)</td>
      <td><strong>6.34 mm</strong> (&le; 25 mm)</td>
    </tr>
  </tbody>
</table>

<details>
  <summary><strong>Click to view step-by-step math for Iterations 1, 2, and 3</strong></summary>

  <h4>Material &amp; Section Constants (6061-T6 Aluminum)</h4>
  <ul>
    <li>&rho; = 2713 kg/m<sup>3</sup>, E = 69.64 GPa, &sigma;<sub>y</sub> = 241.3 MPa (&sigma;<sub>allow</sub> = 120.7 MPa for FS &ge; 2.0), total single-truss member length L<sub>tot</sub> = 57.066 m.</li>
    <li><strong>60 &times; 60 &times; 4 mm tube</strong> (b<sub>i</sub> = 52 mm): A<sub>1</sub> = 0.060<sup>2</sup> &minus; 0.052<sup>2</sup> = 8.96 &times; 10<sup>&minus;4</sup> m<sup>2</sup>; I<sub>1</sub> = (0.060<sup>4</sup> &minus; 0.052<sup>4</sup>) / 12 = 4.707 &times; 10<sup>&minus;7</sup> m<sup>4</sup>; EA<sub>1</sub> = 62,397 kN.</li>
    <li><strong>35 &times; 35 &times; 3 mm tube</strong> (b<sub>i</sub> = 29 mm): A<sub>2</sub> = 0.035<sup>2</sup> &minus; 0.029<sup>2</sup> = 3.84 &times; 10<sup>&minus;4</sup> m<sup>2</sup>; I<sub>2</sub> = (0.035<sup>4</sup> &minus; 0.029<sup>4</sup>) / 12 = 6.611 &times; 10<sup>&minus;8</sup> m<sup>4</sup>; EA<sub>2</sub> = 26,742 kN.</li>
  </ul>

  <h4>Iteration 1: 60 &times; 60 &times; 4 mm Uniform Tube (External Load Only)</h4>
  <ul>
    <li><strong>Mass:</strong> m<sub>1</sub> = &rho; A<sub>1</sub> L<sub>tot</sub> = 2713 &times; (8.96 &times; 10<sup>&minus;4</sup>) &times; 57.066 = <strong>138.7 kg</strong> per truss (<strong>277.4 kg</strong> for two trusses).</li>
    <li><strong>Yield check (top chord JK, KL: F = 11.25 kN):</strong> &sigma; = 11,250 / (8.96 &times; 10<sup>&minus;4</sup>) = 12.56 MPa &rArr; FS<sub>yield</sub> = 241.3 / 12.56 = <strong>19.2 &ge; 2.0 (PASS)</strong>.</li>
    <li><strong>Buckling check (diagonal AI, L = 3.441 m, F = 8.961 kN):</strong> P<sub>cr,AI</sub> = [&pi;<sup>2</sup> (69.64 &times; 10<sup>9</sup>)(4.707 &times; 10<sup>&minus;7</sup>)] / (3.441)<sup>2</sup> = <strong>27.32 kN</strong> &rArr; FS<sub>buckling</sub> = 27.32 / 8.961 = <strong>3.05 &ge; 2.0 (PASS)</strong>.</li>
    <li><strong>Deflection (virtual work sum &Sigma;n<sub>i</sub>F<sub>i</sub>L<sub>i</sub> = 245.70 kN<sup>2</sup>&middot;m):</strong> &Delta;<sub>D</sub> = (245.70 / 62,397) &times; 1000 = <strong>3.94 mm &le; 25 mm (PASS)</strong>.</li>
  </ul>

  <h4>Iteration 2: Adding Self-Weight to the Uniform 60 &times; 60 &times; 4 mm Tube</h4>
  <ul>
    <li><strong>Self-weight &amp; load scaling:</strong> W<sub>1</sub> = 138.72 &times; 9.81 = 1.361 kN over 12.0 m (w<sub>sw</sub> = 0.1134 kN/m). Interior nodes increase from 2.50 kN to 2.50 + 0.1134(2.0) = 2.727 kN, giving a scale factor of 2.727 / 2.500 = <strong>1.0907</strong>.</li>
    <li><strong>Yield check (JK, KL):</strong> F = 11.25 &times; 1.0907 = 12.27 kN &rArr; &sigma; = 13.69 MPa &rArr; FS<sub>yield</sub> = <strong>17.6 &ge; 2.0 (PASS)</strong>.</li>
    <li><strong>Buckling check (AI):</strong> F = 8.961 &times; 1.0907 = 9.77 kN vs. P<sub>cr,AI</sub> = 27.32 kN &rArr; FS<sub>buckling</sub> = <strong>2.80 &ge; 2.0 (PASS)</strong>.</li>
    <li><strong>Deflection:</strong> &Delta;<sub>D</sub> = 3.94 &times; 1.0907 = <strong>4.29 mm &le; 25 mm (PASS)</strong>.</li>
  </ul>

  <h4>Iteration 3: Two-Size Tube Optimization (With Self-Weight)</h4>
  <ul>
    <li><strong>Why change sizes:</strong> Only six compression members (AI, GM, IJ, LM, JK, KL; total L<sub>A</sub> = 14.882 m) need the stiffer 60 &times; 60 &times; 4 mm tube. The remaining 19 members (total L<sub>B</sub> = 42.184 m) carry lower forces or zero force, so using 35 &times; 35 &times; 3 mm tubing cuts weight.</li>
    <li><strong>Updated mass &amp; self-weight scaling:</strong> m<sub>1</sub> = 2713 &times; [(8.96 &times; 10<sup>&minus;4</sup>)(14.882) + (3.84 &times; 10<sup>&minus;4</sup>)(42.184)] = <strong>80.1 kg</strong> per truss (<strong>160.2 kg</strong> total, a 42.2% drop). With W<sub>1</sub> = 0.786 kN, interior loads become 2.631 kN, giving a scale factor of <strong>1.0524</strong>.</li>
    <li><strong>Buckling check (AI, 60 &times; 60 &times; 4 mm):</strong> F = 8.961 &times; 1.0524 = 9.43 kN vs. P<sub>cr,AI</sub> = 27.32 kN &rArr; FS<sub>buckling</sub> = <strong>2.90 &ge; 2.0 (PASS)</strong>.</li>
    <li><strong>Buckling check (JC, L = 2.100 m, 35 &times; 35 &times; 3 mm):</strong> P<sub>cr,JC</sub> = [&pi;<sup>2</sup>(69.64 &times; 10<sup>9</sup>)(6.611 &times; 10<sup>&minus;8</sup>)] / (2.100)<sup>2</sup> = 10.30 kN vs. F = 1.726 &times; 1.0524 = 1.82 kN &rArr; FS<sub>buckling</sub> = <strong>5.67 &ge; 2.0 (PASS)</strong>.</li>
    <li><strong>Yield check (CD tension, 35 &times; 35 &times; 3 mm):</strong> F = 9.536 &times; 1.0524 = 10.04 kN &rArr; &sigma; = 26.14 MPa &rArr; FS<sub>yield</sub> = 241.3 / 26.14 = <strong>9.23 &ge; 2.0 (PASS)</strong>.</li>
    <li><strong>Deflection:</strong> Group A virtual work sum is 147.99 kN<sup>2</sup>&middot;m and Group B is 97.71 kN<sup>2</sup>&middot;m. External deflection is (147.99 / 62,397 + 97.71 / 26,742) &times; 1000 = 6.03 mm; with self-weight (&times;1.0524), &Delta;<sub>D</sub> = <strong>6.34 mm &le; 25 mm (PASS)</strong>.</li>
  </ul>
</details>


## Final Drawing & Recommendations
<img src="{{'/assets/images/my_design.png' | relative_url }}" alt="External Image" width="500">

The final design uses a symmetric 12.0 m inverted bottom-chord planar truss (six 2.0 m bays, tapering from 2.8 m at the supports to 2.0 m at midspan) fabricated from **6061-T6 aluminum hollow square tubing**. Pairing **60 × 60 × 4 mm** tubes on the six primary compression members (`AI, GM, IJ, LM, JK, KL`) with **35 × 35 × 3 mm** tubes on the remaining 19 members achieves a total two-truss structural mass of **160.2 kg** (a 42.2% reduction from the uniform-section design), maintains a minimum factor of safety of **2.90** against Euler buckling (well above the FS requirement), and limits maximum midspan vertical deflection to **6.34 mm** (well below the 25 mm limit.)

## Practical Engineering Recommendations
* **Apply Loads at the Pins:** Connect deck cross-beams to the lower joints (`A`–`G`) so forces stay purely axial in the truss members rather than creating local bending moments in the bottom chord.
* **Prevent Out-of-Plane Buckling:** Our 2D truss analysis only checks buckling in the plane of the truss, so add cross-bracing between the two trusses to keep long compression members from buckling sideways or swaying.
* **Watch Joint Alignment & Thermal Expansion:** Make sure member lines of action meet cleanly at each joint to avoid extra bending stresses, use a roller/sliding support at one end so temperature changes don't build up thermal stress, and keep water out of the hollow aluminum tubes to prevent corrosion.