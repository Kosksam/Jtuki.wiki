# Docker
Docker on virtualisointialusta sovellusvirtualisointiin. Sitä käytetään yleensä Linux-alijärjestelmän kautta. Sitä voi ajaa myös Hyper-V:n tai VirtualBox:n avulla. Järjestelmässä se on asennettu Linux Mint- koneeseen www3.systemmaintenance.intra
Asennusohje: https://computingforgeeks.com/install-docker-docker-compose-on-linux-mint/

## Docker-komennot
Docker-virtualisointi tehdään yleensä **Docker image**:n avulla. Sen voi luoda itse ohjelmointiympäristössä tai ladata valmiin sovelluksen sopivasta repositorioista. YLeiseen käyttöön tarkoittetuja image-tiedostoja voi ladata **dockerhub**:sta Dockeria varten on tehty joukko graafisia käyttöliittymiä,mutta yleensä lataus ja docker-kontin luominen tehdään komentoriviltä.

sudo apt update
sudo apt -y install apt-transport-https ca-certificates curl software-properties-common
sudo apt -y remove docker docker-engine docker.io containerd runc

curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg

echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu jammy stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

$ cat /etc/apt/sources.list.d/docker.list
deb [arch=amd64 signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu jammy stable

$ sudo apt update
Hit:1 http://security.ubuntu.com/ubuntu jammy-security InRelease
Get:2 https://download.docker.com/linux/ubuntu jammy InRelease [48.9 kB]
Get:3 https://download.docker.com/linux/ubuntu jammy/stable amd64 Packages [7,756 B]
Hit:4 http://archive.ubuntu.com/ubuntu jammy InRelease
Ign:5 http://packages.linuxmint.com vanessa InRelease
Hit:6 http://archive.ubuntu.com/ubuntu jammy-updates InRelease
Hit:7 http://packages.linuxmint.com vanessa Release
Hit:8 http://archive.ubuntu.com/ubuntu jammy-backports InRelease
Fetched 56.6 kB in 1s (112 kB/s)
Reading package lists... Done
Building dependency tree... Done
Reading state information... Done

sudo apt update
sudo apt install docker-ce docker-ce-cli containerd.io docker-compose-plugin

sudo usermod -aG docker $USER
newgrp docker

$ docker version

$ docker run --rm -it  --name test alpine:latest /bin/sh

/ # cat /etc/os-release
/ # exit





Tärkeimmät komennot löytyvät seuraavasta kuvasta![Docker](https://raw.githubusercontent.com/sangam14/dockercheatsheets/master/dockercheatsheet8.png)

## Trillium Notes
Trillium Notes -palvelinta käytetään docker-kontin kautta. Trillium käyttää porttia '8080' , joka on jo Tomcat-plavelimen käytössä. Portti uudelleen ohjataa porttiin '9000'. 

### Asennus 
Trillium Notes -palvelimen image asennetaaan komennolla 'docker pull zadam/trilium'.
Siitä luodaan kontti komennolla docker run - p 9000:8080 trillium 