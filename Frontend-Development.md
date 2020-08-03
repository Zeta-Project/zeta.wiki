# General & Frameworks

## Vue.js Framework
Before the integration of Vue.js, the project did not have a framework for Front-End development. As a result, a complex and non-transparent project structure was established.
Vue.js is a progressive framework for building the User Interface. It does not need a complex installation and is designed from the ground up to be incrementally adoptable.
It works with single-file component that put all code from HTML to CSS to Javascript in one file, making the code clearer, leaner and easier to understand.
In addition, YFiles supports the integration of Vue.js.

It is necessary to integrate the Vue-CLI setup. The application is now separated into different single-files components that use Vue events to communicate different interactions.

The core library is focused on the view layer only, and is easy to pick up and integrate with other libraries or existing projects. We start our project in the  [webapp](https://github.com/Zeta-Project/zeta/tree/dev/webapp) directory with "yarn run serve" to open our local host.


All relevant files can be found in the [webapp](https://github.com/Zeta-Project/zeta/tree/dev/webapp) directory.

For the build management we use yarn. <br>
All scripts and dependencies can be found in [package.json](https://github.com/Zeta-Project/zeta/blob/dev/webapp/package.json).

In This Diagram, you can see the structure of the webapp, it´s dependencies and function. 

![](https://raw.githubusercontent.com/Zeta-Project/zeta/dev/webapp/assets/Zeta-Architecture-yFiles-Concept-Editor-Dev-Environment.png)
![](https://user-images.githubusercontent.com/56830738/89215350-cbf18500-d5c8-11ea-9298-f1ca6945c92c.jpg)
## Unit tests
For unit tests in the frontend we use [Jest](https://facebook.github.io/jest/), a lightweight framework used by facebook.

## Setup
The following items are required for development.
* A working installation of yarn  [(Installation-Guide)](https://classic.yarnpkg.com/en/docs/cli/install)
* An IDE that fully supports yarn and Jest. For example, IntelliJ or WebStorm

## Tests & Debugging inside the IDE (WebStorm)
* [Debugging](https://medium.com/@OlegVaraksin/debug-javascript-code-from-webstorm-or-intellij-idea-672edf922f78)
* [Testing (Jest-Config)](https://www.jetbrains.com/help/webstorm/run-debug-configuration-jest.html)


