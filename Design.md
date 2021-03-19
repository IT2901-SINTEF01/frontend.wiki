## Design
This page contains information about everything related to the design of the product.

### Interaction Design
This section contains information about the basic foundation on which the entire application design is built upon.

#### Dashboard
The application is based around the concept of a dashboard, where the user will fill an empty "canvas" with selected data found within the _Data Explorer_ 

_Dashboard:_

<img width="1000" alt="Screenshot 2021-02-25 at 18 16 51" src="https://user-images.githubusercontent.com/44232876/109197427-42d8b000-779d-11eb-9221-65b8964b4afb.png"> 

#### Data Explorer
The Data Explorer section of the application is where the user finds and selects data to be visualised on the dashboard. 

_Data Explorer:_

<img width="1000" alt="Screenshot 2021-02-25 at 18 16 11" src="https://user-images.githubusercontent.com/44232876/109197483-5421bc80-779d-11eb-8e1b-3172a300d6cc.png">

#### Visualisation Editor
The Visualisation Editor is shown if the user presses one of the visualisation-components. This can be done either from the dashboard or from the Data Explorer. Here, the user can modify the component to suit specific needs and eventually add/remove the component from the current dashboard. 

_Visualisation Editor:_

<img width="1000" alt="Screenshot 2021-02-25 at 18 17 07" src="https://user-images.githubusercontent.com/44232876/109197526-64399c00-779d-11eb-8ceb-ff0315b792cf.png">

#### Components
The primary components that can be added to the dashboard can be set to three different sizes: small, medium and large. The data visualised, such as a graph or diagram, will be three different sizes based on the component's size. For example, a small component will only be able to hold a small graph. A medium component can hold a medium-sized graph without text or a small-sized graph with custom text. A large component can either hold a large-sized graph without text or a medium-sized graph with custom text. 

_Primary component system:_

<img width="892" alt="Screenshot 2021-02-25 at 18 18 08" src="https://user-images.githubusercontent.com/44232876/109197109-e5446380-779c-11eb-96b7-1e6877edbdfb.png">

In addition, large components have the ability to be expanded. This means the component takes up two-thirds of the dashboard upon expansion. 

_Example of large component expansion:_

<img width="1000" alt="Screenshot 2021-02-25 at 18 17 19" src="https://user-images.githubusercontent.com/44232876/109197208-01e09b80-779d-11eb-91ab-0e48f70b1088.png">

#### Empty States
The user will be greeted with an empty dashboard upon entering the application for the first time. There will be an informational message on how to get started whenever the dashboard is empty. 

_Empty state of Dashboard:_

<img width="1000" alt="Screenshot 2021-02-25 at 18 15 31" src="https://user-images.githubusercontent.com/44232876/109197359-29cfff00-779d-11eb-9267-c6b57cfbce62.png">

#### Errors and loading
All components and pages show a loading-spinner while loading external data. If there are issues regarding data retrieval, components and pages will generate an error message. A card informing users of what kind of issue is causing the failure will also show in the top right-hand corner.  Note that in the examples below, only component-loading and component-errors are presented. The same designs are used on entire pages as well.


_Component with loading-spinner:_

<img width="801" alt="Screenshot 2021-03-05 at 19 36 41" src="https://user-images.githubusercontent.com/44232876/110159089-84dfa280-7dea-11eb-9c4c-9c6b742c7f30.png">


_Component with an error message:_

<img width="801" alt="Screenshot 2021-03-05 at 19 37 00" src="https://user-images.githubusercontent.com/44232876/110159093-85783900-7dea-11eb-8a60-620c952044f0.png">

_A simple page informing users of a URL-path issue:_ 

<img width="809" alt="Screenshot 2021-03-05 at 19 17 58" src="https://user-images.githubusercontent.com/44232876/110159092-85783900-7dea-11eb-88d8-4f6b645b9823.png">

#### Dark Mode
The application will support dark mode at a later stage of development. This will be toggled within application settings (settings can be found under the hamburger menu located in the dashboard).

_Example of the dashboard with dark mode toggled on:_

<img width="862" alt="Screenshot 2021-03-05 at 19 43 56" src="https://user-images.githubusercontent.com/44232876/110159645-45fe1c80-7deb-11eb-826e-ef48d9c563fc.png">

### Figma file setup
The prototype is based on components that can be found on the _components_ page. The main prototype design is located under the _main_ page.

#### Naming convention
All elements, components, frames and pages should be named similarly: 
* the first letter should be capitalised.
* every extension should be marked with a space, followed by _/_, followed by a space.
* if the name needs an extension appended to the end, such as "with text"/"without text" this should be added with a _-_.

_Example:_ Dashboard / Empty state / On hover - without text

#### Component set up
All elements, components, frames and pages should aim to be as neat and concise as possible. This should be done by grouping where necessary, and naming groups in accordance with the naming convention. 

_Example of an orderly structured component:_

<img width="358" alt="Screenshot 2021-03-19 at 11 39 52" src="https://user-images.githubusercontent.com/44232876/111769917-11d63180-88aa-11eb-8ead-5f7d22981ce2.png">

### Links
All links related to the design and product prototype:

[Figma files](https://www.figma.com/files/project/23984950/Data-Visualisation-Tool)