You can install and run Zeta fully automized via Docker Compose.

***
Actually there are two debian-based server instances provided from HTWG Konstanz:
* http://zeta-dev.syslab.in.htwg-konstanz.de/
* http://zeta.syslab.in.htwg-konstanz.de/

These servers are reachable over HTWG Konstanz VPN only.

***

A distinction is made between the initial step and the update step.

### Install

1. Prerequisites
```sh
apt-get update
apt-get install apt-transport-https ca-certificates curl gnupg2 software-properties-common
```

2. Add Docker repository and install
```sh
curl -fsSL https://download.docker.com/linux/debian/gpg | apt-key add -
add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/debian $(lsb_release -cs) stable"
apt-get update
apt-get install docker-ce docker-ce-cli containerd.io
```

3. Install/Copy docker-compose
```sh
curl -L "https://github.com/docker/compose/releases/download/1.24.0/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
chmod +x /usr/local/bin/docker-compose
```

4. Checkout Zeta repository
```sh
cd /opt/
git clone https://github.com/Zeta-Project/zeta.git
```

5. Build and start all containers ([more information!](https://github.com/Zeta-Project/zeta/blob/dev/docker-compose.yml)).
Follow the instruction from [here](https://github.com/Zeta-Project/zeta/wiki/Docker#getting-started) before you build the container.
```sh
cd /opt/zeta/
docker-compose up -d api   #-d stands for detach, so run containers in background. But you have to wait some time till webapp is reachable although the starting in console is done.
```

### Update

1. Shutdown
```sh
cd /opt/zeta/
docker-compose down
```

2. Update repo
```sh
cd /opt/zeta/
git pull
```

3. Remove old Docker image (zeta-sbt:1.0.6)
```sh
docker rmi zeta-sbt:1.0.6
```

4. Build & Start
```sh
cd /opt/zeta/
docker-compose up -d api   #-d stands for detach, so run containers in background. But you have to wait some time till webapp is reachable although the starting in console is done.
```