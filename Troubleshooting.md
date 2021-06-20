### Ubuntu 18.10+ ~~and Java(FX) 8~~

To start zeta dev environment Java 11 is necessary.
In case of Ubuntu 18.10+ you have to add ubuntu bionic repository first:

```sh
sudo apt-add-repository "deb http://de.archive.ubuntu.com/ubuntu/ bionic universe"
```

### IntelliJ sbt project “api” import

Watch “project” module is sources root. In some cases IntelliJ definite the server module to it. Here can help to delete all /target folder in api project, detach the sbt project in “sbt view” and import sbt project again (maybe first restart IntelliJ and follow the suggestion to import).
