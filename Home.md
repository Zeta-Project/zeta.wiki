
![Zeta Logo](https://github.com/Zeta-Project/zeta/blob/dev/webapp/assets/Zeta_Logo_Text.png)

Zeta is a tool for automatically generating a graphical DSL from a range of textual DSLs. In combination with a suitable meta-model, you render these text definitions for a generator that creates a graphical editor for the web. So it can bee seen as a Model-driven generation of graphical editors with the goal to generate simulations from a graphical DSL.

In this wiki you will find an explanation of how the development system is set up, a few guidelines for development and a description of the relationships between the individual components. The architecture and the technologies used are also described.

***

### Table of Content

##### The first section contains **basic informations** about Zeta.
* **[Wiki Home](https://github.com/Zeta-Project/zeta/wiki)** - _There you are_
* **[Technologys](https://github.com/Zeta-Project/zeta/wiki/Technologies)** - _A collection of a short descriptions of the technologies used_
* **[Zeta Architecture](https://github.com/Zeta-Project/zeta/wiki/Zeta-Architecture)** - _An overview of the architecture of Zeta_

##### Next, the **Developer Guide** describes how set up the System
* **[Development Environment](https://github.com/Zeta-Project/zeta/wiki/Installation)** - _How to setup the local developer mode_
* **[Setup local via Docker](https://github.com/Zeta-Project/zeta/wiki/Docker)** - _How to install and run Zeta fully automised via docker_
* **[Setup on Server via Docker](https://github.com/Zeta-Project/zeta/wiki/Install-on-Server)** - _How to install and run Zeta fully on a Server automised via docker_
* **[Development Guidelines](https://github.com/Zeta-Project/zeta/wiki/Development-Guidlines)** - _Some Rules and Guidelines for Developing_

##### In the futher **Documentation** you can finde a general explanation of how Zeta works and a descriptions of the relationships and the components.
* **[Textual DSLs](https://github.com/Zeta-Project/zeta/wiki/Textual-DSLs)** - _Description of the textual DSLs_
* * **[Style](https://github.com/Zeta-Project/zeta/wiki/Style-DSL)** - _Defines layouts and design features of elements_
* * **[Shape](https://github.com/Zeta-Project/zeta/wiki/Shape-DSL)** - _Required for the definition of forms_
* * **[Diagram](https://github.com/Zeta-Project/zeta/wiki/Diagram-DSL)** - _The very sufficient base DSL_
* * **[Concept](https://github.com/Zeta-Project/zeta/wiki/Concept-DSL)** - _With this DSL the underlying data structure for the later model instance can be defined._
* **[Examples DSL 2.0](https://github.com/Zeta-Project/zeta/wiki/DSL-2.0-Example)** - _Examples that were built from the diagram and the Shape DSL_
* **[Rest API](https://github.com/Zeta-Project/zeta/wiki/REST-API)** - _Explanation of the offerd rest API_
* **[Exporter for Graphical DSL Instance](https://github.com/Zeta-Project/zeta/wiki/Exporter-for-Graphical-DSL-Instance)** - _Description of the data schema of the transfer between back- and frontend_
* **[Generator Transformer](https://github.com/Zeta-Project/zeta/wiki/Generator-Transformer)** - _Description of the Generator Transformer_