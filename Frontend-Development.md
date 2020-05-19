# General & Frameworks

## Vue.js Framework
Before the integration of Vue.js, the project did not have a framework for Front-end development. As a result, a complex project structure with a lot of dependencies was developed.
Vue.js is a progressive framework for building the user interface. It do not need a complex installation and is designed from the ground up to be incrementally adoptable.
It works with single-file components that put all code from HTML to CSS to Javascript in one file, making the code clearer, leaner and easier to understand.
An other benefit to use this Framework is that YFiles supports the integration of Vue.js.

It is necessary to integrate the Vue-CLI setup. The application is now separated into different single-files components that use Vue events to communicate different interactions.
To start the project, you need to type into the command line in the webpack folder:


 - npm run serve



The core library is focused on the view layer only, and is easy to pick up and integrate with other libraries or existing projects. We start our project in the  [webapp](https://github.com/Zeta-Project/zeta/tree/master/webapp) directory with <npm run serve> to open our local host.


All relevant files can be found in the [webapp](https://github.com/Zeta-Project/zeta/tree/master/webapp) directory.

For the build management we use the Node Package Manager (npm). <br>
All scripts and dependencies can be found in [package.json](https://github.com/Zeta-Project/zeta/blob/master/webapp/package.json).

All scripts / commands can be used either in the console or with an IDE.<br>

Commands can be executed in the console like this:
```
yarn install
yarn test
yarn run dev
yarn start
yarn startRemote
```
![](https://raw.githubusercontent.com/Zeta-Project/zeta/dev/webapp/assets/Zeta-Architecture-yFiles-Concept-Editor-Dev-Environment.png)

For unit tests in the frontend we use [Jest](https://facebook.github.io/jest/), a lightweight framework used by facebook.

## Setup
The following items are required for development.
* A working installation of NPM  [(Installation-Guide)](https://docs.npmjs.com/getting-started/installing-node)
* An IDE that fully supports NPM and Jest. For example, IntelliJ or WebStorm

## Tests & Debugging inside the IDE (WebStorm)
* [Debugging](https://medium.com/@OlegVaraksin/debug-javascript-code-from-webstorm-or-intellij-idea-672edf922f78)
* [Testing (Jest-Config)](https://www.jetbrains.com/help/webstorm/run-debug-configuration-jest.html)


