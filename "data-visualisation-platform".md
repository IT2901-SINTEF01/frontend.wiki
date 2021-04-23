## "data-visualisation-platform"
This page will give an introduction to the different components one can import from our [NPM package](https://www.npmjs.com/package/data-visualisation-platform).

### Visualiser Provider
```JSX
import { VisualiserProvider } from 'data-visualisation-platform';
```
For the charts to get data from our backend they have to be children of the Visualiser Provider. We would recommend just wrapping the root component, so that all charts use the same provider. 

#### Example 

```JSX
import { VisualiserProvider } from 'data-visualisation-platform';

const App: React.FC = () => {
    return (
        <VisualiserProvider>
            <Charts />
        </VisualiserProvider>
    );
};
```

### MetApi
```JSX
import { MetApi } from 'data-visualisation-platform';
```
This component lets you choose different visualisations for weather data from meteorologisk institutt. You can choose between using a line chart (MetApi.Line) or a threshold chart (MetApi.Threshold).

#### Example
```JSX
import { MetApi } from 'data-visualisation-platform';

<MetApi.Line width={600} height={200} lat={63} lon={10} />
<MetApi.Threshold width={600} height={200} yLabel={'Weather'} lat={63} lon={10} />
```

### SsbBefolkning
```JSX
import { SsbBefolkning } from 'data-visualisation-platform';
```
This component lets you choose different visualisations for population data from SSB. You can choose between using a line chart (SsbBefolkning.Line) or a threshold chart (SsbBefolkning.Threshold).

#### Example
```JSX
import { SsbBefolkning } from 'data-visualisation-platform';

<SsbBefolkning.Line width={1000} height={500} strokeColor={'#E9967A'} municipalities={['K-3024']} />
<SsbBefolkning.Threshold width={600} height={200} yLabel={'Population'} aboveThresholdColor={'#00BFFF'} municipalities={['K-3024']} />
```

### Props

#### Chart specific 

Line:
* _width_ (Mandatory): Width of component in px
* _height_ (Mandatory): Height of component in px
* _yLabel_: Label for the y-axis
* _strokeColor_: Color of the line
* _markerColor_: Color of the graph points
* _title_: Title of the graph

Threshold:
* _width_ (Mandatory): Width of component in px
* _height_ (Mandatory): Height of component in px
* _yLabel_: Label for the y-axis
* _thresholdValue_: Where the threshold should be sat
* _aboveThresholdColor_: Color above the threshold line
* _belowThresholdColor_: Color below the threshold line
* _strokeColor_: Color of the line


#### Data source specific
MetApi: 
* _lat_ (Mandatory): Define latitude of weather data in number type (for example 63)
* _lon_ (Mandatory): Define longitude of weather data in number type (for example 10)

Ssb: 
* _municipalities_ (Mandatory): List of municipalites numbers (for example ['K-3024'])


### How can a contributer update the package
1. Make sure you are logged in to npm: `npm adduser`
2. Increase the [version tag](https://docs.npmjs.com/about-semantic-versioning) in `package.json`
3. Make sure everything works
4. `yarn build-rollup`
5. `npm publish`
