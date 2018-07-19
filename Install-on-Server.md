You can install and run Zeta fully automised via docker-compose.
<br>A distinction is made between the initial step and the update step.

***
This is the prefered way. First you have to install docker with docker-compose:

Note: If you are using Docker on Windows, you must allocate at least 3 to 4 GB of memory to the Docker machine.
***

### Install
1. Install [docker](https://docs.docker.com/engine/installation/linux/) (tested with Docker version 1.12.3]
2. [Manage Docker as a non-root user](https://docs.docker.com/engine/installation/linux/linux-postinstall/)
3. Install [docker-compose](https://docs.docker.com/compose/install/)
4. Checkout this repository on your server system.
5. Build & Start all containers ([more Information!](https://github.com/Zeta-Project/zeta/blob/dev/docker-compose.yml))
```sh
docker-compose up -d api
```

### Update
1. Shutdown
```sh
docker-compose down
```
2. update repo (`git pull`)
3. remove old docker image (zeta-sbt:1.0.6)
```sh
docker rmi zeta-sbt:1.0.6
```
4. Build & Start
```sh
docker-compose up -d api
```