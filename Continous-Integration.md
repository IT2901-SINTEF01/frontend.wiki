## Continous Integration

This page will give a general overview of how we have set up our CI. The CI configuration file can by found at [.github/worksflows/ci.yml](https://github.com/IT2901-SINTEF01/frontend/blob/master/.github/workflows/ci.yml).

### Workflowshttps://github.com/IT2901-SINTEF01/frontend/wiki/_new

We have decided to go for having just one workflow, this can help reduce the time it takes to run all the jobs. We have named the workflow ```Verify build``` and it's purpose is to check if the project builds, use ESLint and Prettier to lint the code, and then run the test suite. The workflow is also configured to run everytime you push a set of commits to GitHub.

### Jobs

The project consists of three jobs ```build-project```, ```run-linters``` and ```run-tests```. We also utilise caching so that we do not have install the Node.js dependencies on each job run if we haven't changed them. 