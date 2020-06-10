## Setup

Check out this repository. It needs to be located in an folder called **zeta**

To setup Zeta for development mode. You need:
*  [Java 11 jdk](https://openjdk.java.net/install/)
*  [sbt Version >= 1.1.6](https://www.scala-sbt.org/download.html)
*  [Docker](https://docs.docker.com/get-docker/)
*  [IntelliJ Ultimate Edition.](https://www.jetbrains.com/idea/download/) This is [free for students.](https://www.jetbrains.com/student/)
*  [MongoDB.](https://www.mongodb.com/download-center/community)
*  [NodeJs.](https://nodejs.org/en/download/) 
*  yarn: `npm install -g yarn`
under Windows you can use the [yarn installer](https://classic.yarnpkg.com/en/docs/install/#windows-stable). 

You need to setup 3 things:

1.  **MongoDB:**
    * to start, call in commandline: `mongod(.exe) --dbpath "*full path to where i want my dockerfiles to be stored*"`.
    * you can also create a batch/shell script containing this command. In windows you should replace `mongod` with the full path to mongod in double quotes. It also helps to add a `pause` / `read` at the end to catch possible errors if MongoDB shuts down unexpectedly.
2. **Webapp:**
    * If you are working under windows. Execute all webapp commands in MINGW (comes with git).
    * make sure yarn is installed.
    * place a folder with a valid yFiles version in the same folder as the cloned zeta-folder.
      Rename the folder to `yfiles-for-html`
      your folder structure should now be like:
        * `<your-path>/yfiles-for-html`
        * `<your-path>/zeta`
    * open `<your-path>/zeta/webapp/package.jason`
    * change the value of `"yfiles"` to `"../../yfiles-for-html"` 
    * cd into the webapp directory
    * call: `yarn`
    * call: `./node_modules/.bin/bower install --allow-root`
    * to start, call: `yarn start`
3. **IntelliJ IDEA:**
    * File | Open -> folder Zeta/api
    * VCS | Enable Version Control Integration -> git
    * navigate to build.sbt and enable sbt integration if asked.
    * View | Tool Windows | SBT -> press the blue refresh button
    * Run | Edit Configurations... -> `+` -> Play 2 App
        * Play2 Module = `api`
          make sure it is plain `api` without a number. If there is not plain `api`, wait for Indexing.
        * Environment variables -> `...`
            * name = `ZETA_DEPLOYMENT`  value = `development`
    * Run the new Configuration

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

   afterwards press: `File | Invalidate Caches/ Restart ...` . Than try to run Play2 again.


If you change something in the code. You just need to press refresh and IntelliJ will recompile the project.

**If you intend to change anything in the webapp. Remove it from the webapp and add it into the play app**
