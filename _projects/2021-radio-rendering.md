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
