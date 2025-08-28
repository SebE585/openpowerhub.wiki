# Hardware – OpenPowerHub

## Schémas KiCad
- **oph-12v-fuse-sw** : distribution 12 V protégée (fusibles, TVS, sorties OUT1–4)
- **oph-5v-usb-c** : distribution 5 V vers USB-C avec résistances Rp et eFuses
- **oph-ctrl** : carte contrôleur (ESP32/RP2040 + INA226 + PWM fan)

👉 Fichiers : [`hardware/`](../tree/main/hardware)

## BOM (Bill of Materials)
Le BOM complet est disponible ici : [docs/BOM.md](../blob/main/docs/BOM.md)

## Notes
- Utilisation exclusive de **libs standard KiCad** (Power, Device, Connector).
- Annotation des références (`R1`, `J1`, `F1…`) à effectuer dans KiCad.
- Footprints recommandés : voir le BOM.