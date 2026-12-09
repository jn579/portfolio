---
layout: project
title: Pedestrian Bridge Design
description: Advanced CAD Project
technologies:
  - Autodesk Fusion
featured: false   # change to true to always show this project on your home page
image: /assets/images/radio-machine-cad.jpg
imagealt: Line-art CAD drawing of a vintage tabletop radio, with four vacuum tubes and a tuning coil mounted above the dial and speaker grilles
---

> 📄 **Example page.** Replace all of it with your own project. The Latin text below is
> filler, here to show what a finished page looks like.

For a class, we were asked to CAD a complex object. This design was...Lorem ipsum dolor sit amet, consectetur adipiscing elit. Ut nec accumsan leo. Pellentesque ornare orci enim, vitae vestibulum nibh rutrum in. Donec pharetra risus nec ipsum fringilla, et mattis tortor auctor. Duis tortor ante, posuere ut odio a, scelerisque interdum purus. Aenean faucibus luctus est, sed bibendum tellus. 
| Member(s) | Length $L$ (m) | Internal Force $F$ (kN) | Sense |
| :--- | :---: | :---: | :---: |
| $HA, NG$ | $2.800$ | $0.00$ | Zero-force |
| $HI, MN$ | $2.000$ | $0.00$ | Zero-force |
| $KD$ | $2.000$ | $0.00$ | Zero-force |
| $AI, GM$ | $3.441$ | $-8.96$ | Compression |
| $IJ, LM$ | $2.000$ | $-9.52$ | Compression |
| $JK, KL$ | $2.000$ | $-11.25$ | Compression |
| $JC, LE$ | $2.100$ | $-1.73$ | Compression |
| $AB, FG$ | $2.040$ | $+5.31$ | Tension |
| $BC, EF$ | $2.022$ | $+5.27$ | Tension |
| $CD, DE$ | $2.002$ | $+9.54$ | Tension |
| $IB, MF$ | $2.400$ | $+2.76$ | Tension |
| $IC, ME$ | $2.900$ | $+6.26$ | Tension |
| $JD, LD$ | $2.828$ | $+2.44$ | Tension |

<div style="max-width: 800px;">
  <canvas id="forceChart"></canvas>
</div>

<script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
<script>
  const ctx = document.getElementById('forceChart');

new Chart(ctx, {
    type: 'bar',
    data: {
        labels: ['AT-GM', 'IJ-LM', 'JK-KL', 'JC-LE', 'AB-FG', 'BC-EF'],
        datasets: [{
            label: 'Internal Force (kN)',
            data: [-8.96, -9.52, -11.25, -1.73, 5.31, 5.27],
            backgroundColor: [
                '#e74c3c',
                '#e74c3c',
                '#e74c3c',
                '#e74c3c',
                '#3498db',
                '#3498db'
            ],
            borderWidth: 1
        }]
    },
    options: {
        responsive: true,
        plugins: {
            title: {
                display: true,
                text: 'Truss Member Internal Forces'
            },
            legend: {
                display: false
            }
        },
        scales: {
            y: {
                title: {
                    display: true,
                    text: 'Force (kN)'
                }
            }
        }
    }
});
</script>
