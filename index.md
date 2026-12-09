---
layout: home
title: Home
---

## About me

[I study environmental engineering,**CONT. ] [Currently, I am looking for a summer internship.]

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
