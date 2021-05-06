## Visualisation tools
This page describes the different visualisation tools used on the frontend. We have decided to go for one library as the primary choice and have selected a backup library if needed.

### Main: [visx](https://github.com/airbnb/visx)
visx will be used as the main library to create our own custom reusable chart library. It is created by Airbnb, and v1.0 was released on September 22nd 2020. visx was formerly known as vx and has been used in production at Airbnb for three years.  
visx is a collection of reusable low-level visualisation components. This gives us the freedom to create our own chart library, which is designed for our application. The prevalent low-level visualisation tool [D3](https://github.com/d3/d3) was also considered. Still, visx was chosen since it solves the challenges where D3 and React both want to own DOM manipulation by only using D3 for the math and React for the DOM. It is created for React and uses the same standard APIs. 

[Documentation](https://airbnb.io/visx/docs)
[Gallery](https://airbnb.io/visx/gallery)

### Backup: [Plolty.js](https://plotly.com/javascript/)
Plotly.js is a high-level, declarative charting library built on top of D3 \cite{plotly}. This means that the library contained pre-built visualisations which will reduce the development time, but limits the ability of designing custom charts. Visualisations created with Plotly.js can be embedded in React applications with a Plotly.js React [component](https://plotly.com/javascript/react/). It also supports features like, exporting to PNG and inspecting data over time by zooming and panning, which automatically resolved two of the user stories. 


[Documentation](https://plotly.com/javascript/)
