---
layout: project
title: Pedestrian Bridge Design
description: 
featured: false   # change to true to always show this project on your home page
image: /assets/images/Front Cover.jpg
imagealt: Azure Magazine HighLine Bridge
---

> 📄 **Example page.** Replace all of it with your own project. The Latin text below is
> filler, here to show what a finished page looks like.

## Executive Summary


To provide the Ithaca community with a safe, lightweight pedestrian crossing across a 12.0 m gorge, this project develops and verifies a symmetric, planar pin-jointed truss bridge designed to support a 30 kN distributed pedestrian load (15 kN per longitudinal truss) while minimizing structural mass.

Using an **inverted (sagging) bottom-chord truss configuration** spanning six 2.0 m bays, tapering from 2.8 m high at the pin-and-roller supports to 2.0 m at midspan, the final design optimizes member sizing with **6061-T6 aluminum hollow square tubing** (60 × 60 × 4 mm for primary compression members and 35 × 35 × 3 mm for tension, vertical, and zero-force members).

Accounting for both pedestrian tributary loads and structural self-weight, the final two-truss system achieves a total structural truss mass of **160.2 kg** (80.1 kg per truss), maintains a minimum factor of safety of **2.90** against Euler buckling (≥ 2.0 required), and limits maximum midspan vertical deflection to **6.34 mm** (≤ 25.0 mm allowable).

## Geometry & Initial Sketches
<img src="{{ '/assets/images/my_design.png' | relative_url }}" alt="My design sketch">
<img src="{{ '/assets/images/pratt.png' | relative_url }}" alt="Pratt truss sketch">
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

**Selection Conclusion:** Although Candidate B experiences a slightly higher midspan chord force (11.25 kN vs. 9.38 kN) due to its shallower 2.0 m midspan depth, it remains well within stress and deflection limits (6.34 mm ≤ 25.0 mm) while reducing total structural mass by **23.8 kg**. Candidate B was therefore selected for full verification.

## Free Body Diagrams

## Member-Force Analysis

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
</p>

<table>
  <thead>
    <tr>
      <th>Parameter</th>
      <th>Iteration 1 (Baseline)</th>
      <th>Iteration 2 (Uniform Tube)</th>
      <th>Iteration 3 (Optimized Two-Size)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>Material</strong></td>
      <td>ASTM-A36 Steel</td>
      <td>Aluminum 6061-T6</td>
      <td>Aluminum 6061-T6</td>
    </tr>
    <tr>
      <td><strong>Cross-Section(s)</strong></td>
      <td>Solid square 25 &times; 25 mm (all)</td>
      <td>Hollow square 60 &times; 60 &times; 4 mm (all)</td>
      <td>Group A: 60 &times; 60 &times; 4 mm<br>Group B: 35 &times; 35 &times; 3 mm</td>
    </tr>
    <tr>
      <td><strong>Single Truss Mass</strong></td>
      <td>280.4 kg</td>
      <td>138.7 kg</td>
      <td><strong>80.1 kg</strong></td>
    </tr>
    <tr>
      <td><strong>Total Bridge Truss Mass (2 Trusses)</strong></td>
      <td>560.8 kg</td>
      <td>277.4 kg</td>
      <td><strong>160.2 kg</strong></td>
    </tr>
    <tr>
      <td><strong>Min Factor of Safety (w/ Self-Weight)</strong></td>
      <td>0.61 (Buckling fail on AI)</td>
      <td>2.80 (Buckling on AI)</td>
      <td><strong>2.90</strong> (Buckling on AI)</td>
    </tr>
    <tr>
      <td><strong>Max Midspan Deflection (&Delta;<sub>D</sub>)</strong></td>
      <td>N/A (buckles prior to full load)</td>
      <td>4.30 mm</td>
      <td><strong>6.34 mm</strong> (&le; 25 mm)</td>
    </tr>
    <tr>
      <td><strong>Design Status</strong></td>
      <td><strong>FAIL</strong> (Buckling &amp; heavy)</td>
      <td><strong>PASS</strong> (Over-designed tension bars)</td>
      <td><strong>PASS (Selected Final Design)</strong></td>
    </tr>
  </tbody>
</table>

<details>
  <summary><strong>Click to view full Iteration 1, 2, and 3 calculations</strong></summary>

  <h4>Iteration 1: Solid ASTM-A36 Steel Bars (25 mm &times; 25 mm)</h4>
  <ul>
    <li><strong>Material &amp; Section Properties:</strong> &rho; = 7861 kg/m<sup>3</sup>, &sigma;<sub>y</sub> = 248.2 MPa, E = 200.0 GPa; A = (0.025 m)<sup>2</sup> = 6.25 &times; 10<sup>&minus;4</sup> m<sup>2</sup>, I = (0.025 m)<sup>4</sup> / 12 = 3.255 &times; 10<sup>&minus;8</sup> m<sup>4</sup>.</li>
    <li><strong>Single-Truss Mass:</strong> m<sub>1</sub> = 7861 &times; (6.25 &times; 10<sup>&minus;4</sup>) &times; 57.07 = <strong>280.4 kg</strong> (560.8 kg total).</li>
    <li><strong>Euler Buckling Check on Diagonal AI (L = 3.441 m, F<sub>AI</sub> = 8.96 kN external):</strong><br>
      P<sub>cr,AI</sub> = (&pi;<sup>2</sup> E I) / L<sup>2</sup> = [&pi;<sup>2</sup> (200.0 &times; 10<sup>9</sup>)(3.255 &times; 10<sup>&minus;8</sup>)] / (3.441)<sup>2</sup> = <strong>5.43 kN</strong>.<br>
      FS<sub>buckling</sub> = 5.43 / 8.96 = <strong>0.61 &lt; 2.0 (FAIL)</strong>. Solid bars place too much mass near the neutral axis and buckle under light compression.
    </li>
  </ul>

  <h4>Iteration 2: Uniform Hollow Aluminum 6061-T6 Tubes (60 &times; 60 &times; 4 mm)</h4>
  <ul>
    <li><strong>Material &amp; Section Properties:</strong> &rho; = 2713 kg/m<sup>3</sup>, &sigma;<sub>y</sub> = 241.3 MPa (&sigma;<sub>allow</sub> = 120.7 MPa for FS = 2.0), E = 69.64 GPa; A = 0.060<sup>2</sup> &minus; 0.052<sup>2</sup> = 8.96 &times; 10<sup>&minus;4</sup> m<sup>2</sup>, I = (0.060<sup>4</sup> &minus; 0.052<sup>4</sup>) / 12 = 4.707 &times; 10<sup>&minus;7</sup> m<sup>4</sup>, EA = 62,397 kN.</li>
    <li><strong>Mass &amp; Self-Weight:</strong> m<sub>1</sub> = 2713 &times; (8.96 &times; 10<sup>&minus;4</sup>) &times; 57.07 = <strong>138.7 kg</strong> (277.4 kg total); W<sub>1</sub> = 1.361 kN (+9.07% load scale factor).</li>
    <li><strong>Verification (with Self-Weight):</strong>
      <ul>
        <li><em>Max Compression Yield (JK, KL):</em> F = 11.25 &times; 1.0907 = 12.27 kN &rArr; &sigma; = 13.69 MPa &rArr; FS<sub>yield</sub> = <strong>17.6 &ge; 2.0 (PASS)</strong>.</li>
        <li><em>Critical Euler Buckling (AI, GM):</em> P<sub>cr,AI</sub> = [&pi;<sup>2</sup> (69.64 &times; 10<sup>9</sup>)(4.707 &times; 10<sup>&minus;7</sup>)] / (3.441)<sup>2</sup> = <strong>27.32 kN</strong> vs. F = 8.96 &times; 1.0907 = 9.77 kN &rArr; FS<sub>buckling</sub> = <strong>2.80 &ge; 2.0 (PASS)</strong>.</li>
        <li><em>Midspan Deflection (&Delta;<sub>D</sub>):</em> &Delta;<sub>D,ext</sub> = 245.70 / 62,397 = 3.94 mm &rArr; &Delta;<sub>D,final</sub> = 3.94 &times; 1.0907 = <strong>4.30 mm &le; 25 mm (PASS)</strong>.</li>
      </ul>
    </li>
  </ul>

  <h4>Iteration 3: Optimized Two-Size Aluminum 6061-T6 Design (Selected)</h4>
  <ul>
    <li><strong>Member Grouping:</strong>
      <ul>
        <li><em>Group A (60 &times; 60 &times; 4 mm):</em> 6 primary compression members (AI, GM, IJ, LM, JK, KL), total length L<sub>A</sub> = 14.882 m, A<sub>A</sub> = 8.96 &times; 10<sup>&minus;4</sup> m<sup>2</sup>, I<sub>A</sub> = 4.707 &times; 10<sup>&minus;7</sup> m<sup>4</sup>, EA<sub>A</sub> = 62,397 kN.</li>
        <li><em>Group B (35 &times; 35 &times; 3 mm):</em> 19 tension, short compression, and zero-force members, total length L<sub>B</sub> = 42.184 m, A<sub>B</sub> = 0.035<sup>2</sup> &minus; 0.029<sup>2</sup> = 3.84 &times; 10<sup>&minus;4</sup> m<sup>2</sup>, I<sub>B</sub> = (0.035<sup>4</sup> &minus; 0.029<sup>4</sup>) / 12 = 6.611 &times; 10<sup>&minus;8</sup> m<sup>4</sup>, EA<sub>B</sub> = 26,742 kN.</li>
      </ul>
    </li>
    <li><strong>Mass &amp; Self-Weight Scaling:</strong>
      <ul>
        <li>m<sub>1</sub> = 2713 &times; [(8.96 &times; 10<sup>&minus;4</sup>)(14.882) + (3.84 &times; 10<sup>&minus;4</sup>)(42.184)] = <strong>80.1 kg/truss</strong> (<strong>160.2 kg</strong> total, a 42.2% reduction from Iteration 2).</li>
        <li>W<sub>1</sub> = 80.1 &times; 9.81 = 0.786 kN (0.0655 kN/m) &rArr; +0.0655 kN at ends (1.316 kN total) and +0.1310 kN at interior nodes (2.631 kN total) &rArr; load scale factor = 2.631 / 2.500 = <strong>1.0524</strong>.</li>
      </ul>
    </li>
    <li><strong>Verification (with Self-Weight):</strong>
      <ul>
        <li><em>Group A Critical Buckling (AI, GM):</em> F<sub>AI,final</sub> = 8.961 &times; 1.0524 = 9.43 kN vs. P<sub>cr,AI</sub> = 27.32 kN &rArr; FS<sub>buckling</sub> = <strong>2.90 &ge; 2.0 (PASS)</strong>.</li>
        <li><em>Group B Compression Buckling (JC, LE, L = 2.100 m):</em> F<sub>JC,final</sub> = 1.726 &times; 1.0524 = 1.82 kN vs. P<sub>cr,JC</sub> = [&pi;<sup>2</sup>(69.64 &times; 10<sup>9</sup>)(6.611 &times; 10<sup>&minus;8</sup>)] / (2.100)<sup>2</sup> = 10.30 kN &rArr; FS<sub>buckling</sub> = <strong>5.66 &ge; 2.0 (PASS)</strong>.</li>
        <li><em>Group B Max Tension Yield (CD, DE):</em> F<sub>CD,final</sub> = 9.536 &times; 1.0524 = 10.04 kN &rArr; &sigma;<sub>CD</sub> = 26.14 MPa &rArr; FS<sub>yield</sub> = 241.3 / 26.14 = <strong>9.23 &ge; 2.0 (PASS)</strong>.</li>
        <li><em>Virtual Work Deflection (&Delta;<sub>D</sub>):</em> &Delta;<sub>D,ext</sub> = (147.99 / 62,397) + (97.71 / 26,742) = 2.372 mm + 3.654 mm = 6.03 mm &rArr; &Delta;<sub>D,final</sub> = 6.03 &times; 1.0524 = <strong>6.34 mm &le; 25.0 mm (PASS)</strong>.</li>
      </ul>
    </li>
  </ul>
</details>


## Final Drawing & Recommendations

