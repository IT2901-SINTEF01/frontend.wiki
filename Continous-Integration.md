## Continous Integration

This page will give a general overview of how we have set up our CI. The CI configuration file can by found at [.github/worksflows/ci.yml](https://github.com/IT2901-SINTEF01/frontend/blob/master/.github/workflows/ci.yml).

### Workflows

We have decided to go for having just one workflow, this can help reduce the time it takes to run all the jobs. We have named the workflow ```Verify build``` and it's purpose is to check if the project builds, and then run the test suite. The workflow is also configured to run everytime you push a set of commits to GitHub. 

We have also decided to use [Sider](https://sider.review/) for linting, because it gives us a good interface to review our errors and it saves us a lot of time which we would had used for setting up a linter in Github Actions. You can find the Sider configuration in [sider.yml](https://github.com/IT2901-SINTEF01/frontend/blob/master/sider.yml).

### Jobs

The project consists of two jobs ```build-project```, and ```run-tests```. We also utilise caching so that we do not have install the Node.js dependencies or Cypress on each job run if we haven't changed them. 