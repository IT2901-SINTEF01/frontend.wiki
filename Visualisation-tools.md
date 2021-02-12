## Visualisation tools
This page describes the different visualisation tools used on the frontend. The tools are divided into main and backup. 

### Main: [Visx](https://github.com/airbnb/visx)
Visx will be used as the main library to create our own custom reusable chart library. It is created by Airbnb and V.1.0 was released september 22nd 2020. Visx was formerly known as vx and has been used in production at Airbnb for 3 years.  
Visx is a collection of reusable low-level visualisation components. This gives us the freedom to create our own chart library which is designed for our application. The very popular low-level visualisation tool [D3](https://github.com/d3/d3) was also considered, but visx was chosen since it solves the challenges where D3 and React both want to own DOM manipulation by only using D3 for the math and React for the DOM. It is created for React and uses the same standard APIs. 

[Documentation](https://airbnb.io/visx/docs)
[Gallery](https://airbnb.io/visx/gallery)

### Backup: [Recharts](https://github.com/recharts/recharts)
Recharts will be used as a backup and a supplement for Visx. Designing our own library in visx will be time-consuming since we have to build each component ourselves. We will try to create some great custom components with Visx, but supplement with Recharts when we don't have time or find it to challenging. Recharts is a composable high-level charting library built on React components. This makes it super easy to implement but harder to customise to the application. 

[Documentation](https://recharts.org/en-US/guide)