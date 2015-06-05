#Installing Docker and Docker-Compose

##Docker

In your local or remote machine, as `root` user, run this command, which downloads a script:

`curl -sSL https://get.docker.com/ | sh`

This will install download and install Docker on the machine. 

---
To ensure it works and check your version, type

`$ docker --version`

Where you should see something like

`Docker version 1.6.2, build 7c8fca2 `

as the output. Congratulations, you've installed Docker!

##Docker-Compose

After installing Docker, you may want to install Docker-Compose to run more complex Docker setups faster. Download it, as root, by typing:

` curl -L https://github.com/docker/compose/releases/download/1.2.0/docker-compose-`uname -s`-`uname -m` > /usr/local/bin/docker-compose `

And then ` chmod +x /usr/local/bin/docker-compos `

---
Again, you can check out if it successfully installed by typing

`docker-compose --version`

which should output something like

`docker-compose 1.2.0`



