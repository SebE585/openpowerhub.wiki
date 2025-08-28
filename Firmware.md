# Firmware – OpenPowerHub

## Cibles supportées
- **ESP32** (Wi-Fi, MQTT, WebUI embarquée, OTA)
- **RP2040** (basique, pour version low-cost sans Wi-Fi)

## Organisation
- [`firmware/esp32`](../tree/main/firmware/esp32)
- [`firmware/rp2040`](../tree/main/firmware/rp2040)

## Fonctionnalités prévues
- Lecture des capteurs INA226 (courant/tension rails 5 V et 12 V)
- Commande des sorties protégées (MOSFET/eFuse)
- Monitoring ventilateur (PWM, tachymètre)
- API Web et MQTT pour intégration Home Assistant

## Roadmap firmware
- v0.1 : Lecture I²C + UART debug
- v0.2 : Serveur Web basique (status rails)
- v0.3 : MQTT + OTA
- v1.0 : Release stable