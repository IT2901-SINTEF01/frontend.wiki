## Folder Structure

This page will give a general overview of the different main folders in the project.

### Folders 
- [.github](https://github.com/IT2901-SINTEF01/frontend/tree/master/.github)
   - This folder contains the Github Actions workflows and issue templates
- [.storybook](https://github.com/IT2901-SINTEF01/frontend/tree/master/.storybook)
   - Configuration files for Storybook
- [public](https://github.com/IT2901-SINTEF01/frontend/tree/master/public)
   - Contains all the static files for React.
- [src](https://github.com/IT2901-SINTEF01/frontend/tree/master/src)
   - Contains all the React components in the project
- [cypress](https://github.com/IT2901-SINTEF01/frontend/tree/master/cypress)
   - Contains all the cypress test and configuration files

### Atomic design
We have decided to go for an atomic design structure for the components residing inside the [src](https://github.com/IT2901-SINTEF01/frontend/tree/master/src) folder. This means that we split our components into three different categories:
* Atoms:
  * The most basic component, it is not possible to split up an atom into more components. Atoms are entirely self-contained. Examples of what an atom could be are a button, a label or a text input field (or in our project a graph). Atoms can include basic styling, like fonts, colours and animations.
* Molecules:
  * Single atoms flying around are not very useful for us. So we create molecules by bonding atoms together, to create basic components with simple usecases. An example of this could be combining a button, an input field and a label to create a nice searchbar. Molecules are also responsible for passing data down to their atoms. 
* Organisms:
  * An organism is the most complex type of component, consisting of multiple molecules (and/or atoms) to create an entire page. This could be a dashboard or a frontpage.

By using an atomic design we promote reusability and make it a lot easier to keep our stylings consistant.