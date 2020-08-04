# General & Frameworks

## Vue.js Framework
Before the integration of Vue.js, the project did not have a framework for Front-End development. As a result, a complex and non-transparent project structure was established.
Vue.js is a progressive framework for building the User Interface. 
It uses a virtual DOM and works with single-file components that put all code from HTML to CSS to Javascript in one file, making the code clearer, leaner and easier to understand. Dynamic bundling makes it possible to store HTML, JavaScript and CSS in separate files - nevertheless, the principle of a closed component applies here. Normally, all three components are written to one file. Small components have the advantage of being testable, maintainable and easy to extend. These components therefore follow the principle of Separation of Concerns. This principle means that responsibilities are strictly separated. This ensures that the component can be used universally. For further information we recommend looking at the [Vue.js Homepage](https://vuejs.org/).

The advantages and therefore the reason for using Vue.js in this project are listed below:
- Existing interface connection with yFiles
- Good documentation with best-practice examples
- Does not require additional languages such as Typescript or JSX
- Modular and slim design
- Flexibility: Gradual integration of the existing project 
- Good performance
- Tooling (vue-CLi, vue-DevTools for Chrome)
- Large and lively community for problem solving
- Teaching at the HTWG, easier access for follow-up projects

It is necessary to integrate the Vue-CLI setup. The application is now separated into different single-files components that use Vue events to communicate different interactions. The [Installation Guide](https://cli.vuejs.org/guide/installation.html) explains how to set up the Vue-CLI.

The core library is focused on the view layer only, and is easy to pick up and integrate with other libraries or existing projects. We start our project in the  [webapp](https://github.com/Zeta-Project/zeta/tree/dev/webapp) directory with "yarn run serve" to open our local host.


All relevant files can be found in the [webapp](https://github.com/Zeta-Project/zeta/tree/dev/webapp) directory.

For the build management we use yarn. <br>
All scripts and dependencies can be found in [package.json](https://github.com/Zeta-Project/zeta/blob/dev/webapp/package.json).

In This Diagram, you can see the structure of the webapp, it´s dependencies and functions. 

![Dependency diagram](https://user-images.githubusercontent.com/56830738/89215350-cbf18500-d5c8-11ea-9298-f1ca6945c92c.jpg)
## Unit tests
For unit tests in the frontend we use Jest, a lightweight framework used by facebook. yFiles needs its own testing-environment, because regular unit tests with Jest are executed in Node and use JSDOM to simulate a browser environment. Unfortunately, JSDOM is not yet mature enough to work with yFiles therefore we also use a puppeeter environment. Unit tests in this environment can only be executed by stubbing/mocking yFiles.
However, you can run integration/acceptance tests for yFiles components together with Puppeteer and a remote browser. The tests are executed by starting the application and running "yarn run serve-integration tests" followed by "yarn run test:integration".
For testing Vue-components, there is a specific Jest module needed. Vue-Files consist of different kinds of code, such as HTML and JavaScript Code. These two specific testing setups prevent that vue and yFiles can be tested at the same time (for now). yFiles needs a specific environment for testing and vue needs specific jest modules, which causes import and execution error while testing.

## Setup
The following items are required for development.
* A working installation of yarn  [(Installation-Guide)](https://classic.yarnpkg.com/en/docs/cli/install)
* An IDE that fully supports yarn and Jest. For example, IntelliJ or WebStorm

## Tests & Debugging inside the IDE (WebStorm)
* [Debugging](https://medium.com/@OlegVaraksin/debug-javascript-code-from-webstorm-or-intellij-idea-672edf922f78)
* [Testing (Jest-Config)](https://www.jetbrains.com/help/webstorm/run-debug-configuration-jest.html)


