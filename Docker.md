# Docker
Docker on virtualisointialusta sovellusvirtualisointiin. Sitä käytetään yleensä Linux-alijärjestelmän kautta. Sitä voi ajaa myös Hyper-V:n tai VirtualBox:n avulla. Järjestelmässä se on asennettu Linux Mint- koneeseen www3.systemmaintenance.intra
Asennusohje: https://computingforgeeks.com/install-docker-docker-compose-on-linux-mint/

## Docker-komennot
Docker-virtualisointi tehdään yleensä **Docker image**:n avulla. Sen voi luoda itse ohjelmointiympäristössä tai ladata valmiin sovelluksen sopivasta repositorioista. YLeiseen käyttöön tarkoittetuja image-tiedostoja voi ladata **dockerhub**:sta Dockeria varten on tehty joukko graafisia käyttöliittymiä,mutta yleensä lataus ja docker-kontin luominen tehdään komentoriviltä.

Tärkeimmät komennot löytyvät seuraavasta kuvasta![Docker](https://raw.githubusercontent.com/sangam14/dockercheatsheets/master/dockercheatsheet8.png)

## Trillium Notes
Trillium Notes -palvelinta käytetään docker-kontin kautta. Trillium käyttää porttia '8080' , joka on jo Tomcat-plavelimen käytössä. Portti uudelleen ohjataa porttiin '9000'. 

### Asennus 
Trillium Notes -palvelimen image asennetaaan komennolla 'docker pull zadam/trilium'.
Siitä luodaan kontti komennolla docker run - p 9000:8080 trillium 