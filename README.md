# OpsPulse Core

A practice project for continuous integration with Jenkins.

The `Jenkinsfile` defines a declarative pipeline that:

1. Checks the Node.js and npm versions on the agent
2. Installs dependencies (`npm install`)
3. Runs the Jest test suite (`npm test`)
4. Reports success or failure in the `post` block

The app itself is deliberately tiny (`index.js` with a unit test in `index.test.js`), so the focus stays on the pipeline. `script.sh` is a health-check script for running inside a Docker container.

## Run the tests locally

```bash
npm install
npm test
```
