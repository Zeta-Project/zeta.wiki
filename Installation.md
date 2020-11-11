## Setup

Check out this repository. It needs to be located in an folder called **zeta**

To setup Zeta for development mode. You need:
*  [Java 11 jdk](https://openjdk.java.net/install/)
*  [sbt Version >= 1.1.6](https://www.scala-sbt.org/download.html)
*  [Docker](https://docs.docker.com/get-docker/)
*  [IntelliJ Ultimate Edition.](https://www.jetbrains.com/idea/download/) This is [free for students.](https://www.jetbrains.com/student/)
*  [MongoDB <= 3.x](https://www.mongodb.com/download-center/community)
*  [NodeJs.](https://nodejs.org/en/download/) 
*  yarn: `npm install -g yarn`
under Windows you can use the [yarn installer](https://classic.yarnpkg.com/en/docs/install/#windows-stable). 

You need to setup 3 things:

1.  **MongoDB:**
    * to start, call in commandline: `mongod(.exe) --dbpath "*full path to where i want my dockerfiles to be stored*"`.
    * you can also create a batch/shell script containing this command. In windows you should replace `mongod` with the full path to mongod in double quotes. It also helps to add a `pause` / `read` at the end to catch possible errors if MongoDB shuts down unexpectedly.
2. **Frontend:**
    * ~If you are working under windows. Execute all frontend commands in MINGW (comes with git).~
    * make sure yarn is installed.
    * clone the y-files repositories at the same level as your zeta repo. It should look like this:
      ```bash
        .
        ├── yFiles-dev-key
        ├── yFiles-for-html
        │   ├── impl
        │   └── typings
        └── zeta
            ├── api
            ├── frontend
            └── mongodb
      ```
    * cd into the frontend directory
    * call: `yarn`
    * to start, call: `yarn serve`
3. **IntelliJ IDEA:**
    * File | Open -> folder Zeta/api
    * VCS | Enable Version Control Integration -> git
    * navigate to build.sbt and enable sbt integration if asked.
    * View | Tool Windows | SBT -> press the "Reload all sbt projects" button
    * Run | Edit Configurations... -> `+` -> Play 2 App
        * Play2 Module = `zeta-api`
          make sure it is plain `zeta-api` without a number. If there is not plain `zeta-api`, wait for Indexing.
        * Environment variables -> `...`
            * name = `ZETA_DEPLOYMENT`  value = `development`
    * Run the new Configuration

## Error Handling
### Run
* Use Java SDK 11 (via File -> Project Structure -> Project -> Project SDK)
* Exclude Target Sources in Project Structure (via File -> Project Structure -> Modules)
![Exclude Target](https://github.com/Zeta-Project/zeta/blob/dev/api/wiki/exclude_target.PNG)
![Exclude Target Result](https://github.com/Zeta-Project/zeta/blob/dev/api/wiki/exclude_target_result.PNG)
* Use Scala SDK 2.12.12 (via File -> Project Structure -> Global Libraries)
* afterwards press: `File | Invalidate Caches/ Restart ...` . Then try to run Play2 again.
If you get the error message: `Unrecognized option: -J-Xmx4G` remove the `-J-` from the `.sbtopts` file
* View | Tool Windows | SBT -> press the "Reload all sbt projects" button

### Build
* Use `sbt compile` in a terminal or `compile` in the sbt shell

## Start

To start Zeta in development mode, you need to start 3 things.

1. **MongoDB:**
    Execute your script **or** call in commandline: `mongod(.exe) --dbpath "*full path to where i want my dockerfiles to be stored*"`.
2. **Webapp:**
    In commandline navigate to Zeta/webapp/. Now call: `yarn run dev`
3. **IntelliJ IDEA:**
   Make sure that all sbt packages are loaded and indexing is complete. This may take some time. Feel free to grab a snack or coffee while waiting. 
   Start the Play2 configuration you created. If you are getting an error in zeta/api/server/server.sbt file caused by ZetaBuild, try to delete the two folders:
   * `zeta/api/project/project`
   * `zeta/api/project/target`

   afterwards press: `File | Invalidate Caches/ Restart ...` . Then try to run Play2 again.


If you change something in the code. You just need to press refresh and IntelliJ will recompile the project.

**If you intend to change anything in the webapp. Remove it from the webapp and add it into the play app**

***

***
