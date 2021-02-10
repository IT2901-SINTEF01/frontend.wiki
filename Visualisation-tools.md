## Visualisation tools [DOING]
This page describes the different visualisation tools used on the frontend. The tools are divided into main and backup. 

### Main: [Visx](https://github.com/airbnb/visx)
Visx will be used as the main library to create our own custom reusable chart library. Visx is a collection of reusable low-level visualization components. This gives us the freedom to create our own chart library which is designed for our application. Visx combines the power of d3 to generate your visualization with the benefits of react for updating the DOM blablabla.

### Backup: [Recharts](https://github.com/recharts/recharts)
Recharts will be used as a backup and a supplement for Visx. Designing our own library in visx will be time consuming since we have build each component ourselves. We will try to create some great custom components with Visx, but supplement with Recharts when we don't have time or find it to challenging. Recharts is a composable high-level charting library built on React components. This makes it super easy to implement but harder to customise to the application. 