## Testing

This page gives an overview of what testing framework we have chosen, where you can find the tests and how to run them.

### Framework

We have decided to go for [Cypress](https://www.cypress.io/) as our testing framework. Cypress is one of the most versatile frameworks on the market, as it allows for End-to-End tests, Integrations tests and Unit tests. It is also very well documented.

### Where are the tests?
The tests will reside in the ```cypress``` folder in the source directory.

### How can I run them?
You first have to start the frontend with
```bash
yarn start
```
Then you can run the tests with 
```bash
yarn test
```
