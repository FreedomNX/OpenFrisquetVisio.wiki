# Matériel et Câblage

## Matériel Requis

### Carte ESP32

| Modèle | Chipset Radio | Prix | Recommandation |
|--------|---------------|------|----------------|
| **Heltec WiFi LoRa 32 V3** | SX1262 | ~25-35€ | ✅ **Recommandé** |
| Heltec WiFi LoRa 32 V2 | SX1276 | ~20-25€ | ⚠️ FSK limité |
| TTGO LoRa32 | SX1276 | ~15-20€ | ⚠️ FSK limité |
| Adafruit Feather M0 + RFM69 | SX1231 | ~40€ | ✅ Fonctionnel |

> ⚠️ **Important** : Le chipset **SX1262** est recommandé car il supporte nativement le mode FSK à 868.96 MHz avec les paramètres Frisquet.

### Où Acheter

- **Amazon** : [Heltec WiFi LoRa 32 V3](https://www.amazon.fr/dp/B07QXQ1QHY) (~25-30€)
- **AliExpress** : ~15-20€ (délai 2-4 semaines)
- **Banggood** : ~20-25€

### Sonde Température DS18B20 (Optionnel)

| Composant | Référence | Prix |
|-----------|-----------|------|
| Sonde DS18B20 | Étanche, câble 1m | ~3€ |
| Résistance | 4.7kΩ (pull-up) | ~0.10€ |

> 💡 La sonde physique est optionnelle si vous utilisez une température virtuelle via MQTT (météo HA).

---

## Schéma de Câblage

### Heltec WiFi LoRa 32 V3 seul

```
┌─────────────────────────────────────────┐
│         Heltec WiFi LoRa 32 V3          │
│                                         │
│  [USB-C]  ─── Alimentation + Flash      │
│                                         │
│  [Antenne SMA] ─── Antenne 868 MHz      │
│                                         │
│  (Radio SX1262 intégré)                 │
└─────────────────────────────────────────┘
```

### Avec Sonde DS18B20

```
                    ┌─────────────────────┐
                    │  Heltec LoRa V3     │
                    │                     │
   DS18B20          │   GPIO33 ──────────┬┤
  ┌──────┐          │                    ││
  │ GND  │──────────│── GND              ││
  │ VCC  │──────────│── 3.3V ────────────┼┤
  │ DATA │──────────│── GPIO33           ││
  └──────┘          │                    ││
                    └────────────────────┘│
                              │           │
                              │  4.7kΩ    │
                              └───/\/\/───┘
                               (Pull-up)
```

### Connexions DS18B20

| DS18B20 | Heltec V3 | Notes |
|---------|-----------|-------|
| GND (noir) | GND | Masse |
| VCC (rouge) | 3.3V | Alimentation |
| DATA (jaune) | GPIO33 | Données OneWire |

> ⚠️ **Résistance pull-up** : La résistance de 4.7kΩ entre DATA et VCC est **obligatoire** pour le bon fonctionnement du OneWire.

---

## Configuration GPIO

### Heltec WiFi LoRa 32 V3

| Fonction | GPIO | Notes |
|----------|------|-------|
| Radio SS (NSS) | GPIO8 | Chip Select SX1262 |
| Radio DIO0 | GPIO14 | Interrupt |
| Radio RST | GPIO12 | Reset |
| Radio BUSY | GPIO13 | Busy indicator |
| **DS18B20** | **GPIO33** | OneWire Data |
| LED intégrée | GPIO35 | Indicateur |
| OLED SDA | GPIO17 | Écran I2C |
| OLED SCL | GPIO18 | Écran I2C |

### Code d'Initialisation

```cpp
// Définitions pour Heltec V3
#define SS          8
#define DIO0        14
#define RST_LoRa    12
#define BUSY_LoRa   13
#define ONE_WIRE_BUS 33

#include <RadioLib.h>
#include <OneWire.h>
#include <DallasTemperature.h>

SX1262 radio = new Module(SS, DIO0, RST_LoRa, BUSY_LoRa);
OneWire oneWire(ONE_WIRE_BUS);
DallasTemperature sensors(&oneWire);
```

---

## Antenne 868 MHz

### Antenne Fournie

Le Heltec V3 est généralement livré avec une antenne 868 MHz (connecteur SMA ou IPEX).

### Recommandations

1. **Toujours connecter l'antenne** avant d'alimenter la carte
2. Orienter l'antenne **verticalement** pour une meilleure portée
3. Éloigner l'antenne des surfaces métalliques

### Antennes Alternatives

| Type | Gain | Usage |
|------|------|-------|
| Whip (tige) | 2-3 dBi | Standard, incluse |
| PCB | 0-1 dBi | Compact, intégré |
| Yagi | 6-10 dBi | Longue portée, directionnel |

---

## Boîtier

### Recommandations

- Utiliser un boîtier **non métallique** (plastique, ABS)
- Prévoir une sortie pour l'antenne ou utiliser une antenne externe
- Si boîtier étanche, prévoir la ventilation

### Modèles 3D

Des boîtiers imprimables 3D sont disponibles sur Thingiverse pour le Heltec V3 :
- Rechercher "Heltec LoRa 32 V3 case"

---

## Alimentation

### Options

| Source | Tension | Notes |
|--------|---------|-------|
| USB-C | 5V | Standard, recommandé |
| Pin VIN | 5-12V | Régulé en interne |
| Batterie LiPo | 3.7V | Connecteur JST |

### Consommation

| Mode | Courant |
|------|---------|
| Actif (TX) | ~120 mA |
| Actif (RX) | ~20 mA |
| Deep Sleep | ~10 µA |

---

## Installation Physique

### Position Recommandée

1. **Proche de la chaudière** (< 10m idéalement)
2. **Pas dans un boîtier métallique** (atténuation signal)
3. **Antenne visible** (pas cachée derrière un mur épais)

### Test de Portée

Avant installation définitive :
1. Flasher le code de test réception
2. Placer l'ESP à l'emplacement prévu
3. Vérifier la réception des trames du satellite
4. Contrôler le RSSI (> -90 dBm recommandé)

---

## Checklist Installation

- [ ] Heltec V3 avec SX1262
- [ ] Antenne 868 MHz connectée
- [ ] (Optionnel) DS18B20 + résistance 4.7kΩ
- [ ] Alimentation USB-C
- [ ] WiFi configuré
- [ ] Broker MQTT accessible
- [ ] Network ID récupéré
- [ ] Test de réception OK
- [ ] Boîtier adapté

---

*Mis à jour : Janvier 2026*
