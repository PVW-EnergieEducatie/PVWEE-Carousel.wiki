
## Docker Desktop/Engine
Via Docker kun je makkelijk de applicatie deployen,<br> zorg daarom dat je op je machine [Docker Desktop (Windows)](https://www.docker.com/get-started/) of [Docker Engine (Linux)](https://docs.docker.com/engine/install/debian/#install-docker-engine) hebt staat.

De package kan je [hier](https://github.com/PVW-EnergieEducatie/PVWEE-Carousel/pkgs/container/pvwee-carousel) terug vinden.

## Docker compose
Maak een map aan, Bv. `PVWEE-Carousel`<br>
Maak daarin een file `docker-compose.yml` aan en plak de volgende code <br>
**Vergeet niet de MQTT_URL IP te vervangen door je machine's public IP**
```yml
version: '3.1'
services:  
  carousel:
    depends_on:
      - mqtt
    container_name: carousel
    image: ghcr.io/pvw-energieeducatie/pvwee-carousel:latest
    ports:
      - 8085:8085
    environment:
      - MQTT_URL=ws://<PUBLIC-IP>:8885 # REPLACE IP

  mqtt:
    hostname: mqtt
    image: eclipse-mosquitto
    restart: always
    ports:
      - 8885:8885
    volumes:
     - ./mosquitto.conf:/mosquitto/config/mosquitto.conf

```
### Extra configuratie (optional)
Indien je de port van de website wilt veranderen, dan verander je de linker port van `8885:8885` in `docker-compose.yml` naar de gewenste port, bv `8889:8885`

## Mosquitto
Maak daarna ook nog een `mosquitto.conf` file aan in dezelfde folder<br>
```conf
listener 8885
allow_anonymous true
connection_messages true
protocol websockets
```
Als de MQTT PORT 8885 al in gebruik is op het netwerk dan kan je deze veranderen door `listener` aan te passen, maar dan moet je de PORT ook aanpassen in de `docker.compose.yml`

## Deploy
Daarna moet je gwn de volgende command uitvoeren in je terminal (terwijl je in de aangemaakte map staat)
```bash
$ docker compose up -d
```