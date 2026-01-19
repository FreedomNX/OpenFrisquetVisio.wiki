# Wiki Protocole Frisquet Visio

> **Basé sur** : [Wiki original de @Burnallover](https://github.com/Burnallover/frisquet-mqtt/wiki) (Décembre 2023)
> 
> **Mis à jour** : Janvier 2026 avec les contributions du [forum HACF](https://forum.hacf.fr/t/pilotage-chaudiere-frisquet-eco-radio-system-visio-suite/67032)

Ce wiki documente le protocole radio des chaudières **Frisquet Eco Radio System Visio** (post-2012) pour permettre leur intégration avec Home Assistant.

## 📚 Sommaire

### Protocole Radio
- [Configuration Radio](Radio-Configuration) - Paramètres SX1262/SX1211
- [Identifiants Appareils](Device-IDs) - Network ID et Device ID

### Format des Trames
- [Trame 15 bytes](trame-15-bytes) - Chaudière → Sonde (réponse)
- [Trame 17 bytes](trame-17-bytes) - Sonde/Satellite → Chaudière
- [Trame 23 bytes](trame-23-bytes) - Satellite → Chaudière (standard)
- [Trame 49 bytes](trame-49-bytes) - Chaudière → Satellite (réponse complète)
- [Trame 63 bytes](trame-63-bytes) - Format Frisquet Connect

### Payloads par Appareil
- [Boiler Payload](boiler-payload) - Messages de la chaudière
- [Satellite Payload](Satellite-payload) - Messages du satellite
- [Outdoor Sonde Payload](outdoor-sonde-payload) - Messages de la sonde extérieure

### Guides Pratiques
- [Association](Association) - Procédures d'appairage
- [Hardware Setup](Hardware-Setup) - Matériel et câblage
- [MQTT API](MQTT-API) - Topics et intégration Home Assistant
- [Troubleshooting](Troubleshooting) - Dépannage

---

## 🚀 Démarrage Rapide

### Matériel Requis

| Composant | Référence | Prix approx. |
|-----------|-----------|--------------|
| Carte ESP32 | **Heltec WiFi LoRa 32 V3** | ~25-35€ |
| Sonde température | DS18B20 (optionnel) | ~3€ |
| Résistance | 4.7kΩ (pour DS18B20) | ~0.10€ |

> ⚠️ **Important** : Le chipset **SX1262** est obligatoire. Les versions avec SX1276/SX1278 (LoRa) ne fonctionnent pas en FSK sur 868.96 MHz.

### Code de Test (Réception)

```cpp
#include <Arduino.h>
#include <RadioLib.h>

SX1262 radio = new Module(SS, DIO0, RST_LoRa, BUSY_LoRa); 

void setup() {
    Serial.begin(115200);
    int state = radio.beginFSK();
    state = radio.setFrequency(868.96);
    state = radio.setBitRate(25.0);
    state = radio.setFrequencyDeviation(50.0);
    state = radio.setRxBandwidth(250.0);
    state = radio.setPreambleLength(4);
    uint8_t network_id[] = {0xFF, 0xFF, 0xFF, 0xFF};
    state = radio.setSyncWord(network_id, sizeof(network_id));
}

void loop() {
    byte byteArr[RADIOLIB_SX126X_MAX_PACKET_LENGTH];
    int state = radio.receive(byteArr, 0);
    if (state == RADIOLIB_ERR_NONE) {
        int len = radio.getPacketLength();
        Serial.printf("RECEIVED [%2d] : ", len);
        for (int i = 0; i < len; i++) 
            Serial.printf("%02X ", byteArr[i]);
        Serial.println("");
    }
}
```

### Récupération du Network ID

1. Flasher le code ci-dessus sur le Heltec
2. Retirer le module Visio de la chaudière et le réajuster
3. Observer les trames reçues :

```
RECEIVED [11] : 00 80 33 D8 02 41 04 NN NN NN NN 
RECEIVED [11] : 00 80 1A 04 02 41 04 NN NN NN NN 
RECEIVED [14] : 80 08 1A 04 82 41 03 23 12 06 01 27 00 02
```

Les octets `NN NN NN NN` correspondent au **Network ID** de votre chaudière.

---

## 📖 Projets de Référence

| Projet | Auteur | Description |
|--------|--------|-------------|
| [HeltecFrisquetHA](https://github.com/FreedomNX/HeltecFrisquetHA) | @FreedomNX | Solution complète Connect + Sonde |
| [frisquet-mqtt](https://github.com/Burnallover/frisquet-mqtt) | @Burnallover | Émulation sonde extérieure |
| [frisquet-esphome](https://github.com/philippemezzadri/frisquet-esphome) | @corti23 | Chaudières ERS pré-2012 |

---

## 🙏 Crédits

Ce travail est le fruit de la communauté [HACF](https://forum.hacf.fr) :

- **@mgre** - Reverse engineering initial du protocole Visio
- **@Burn** - Documentation des trames et premier code fonctionnel
- **@Freedom** - Projet HeltecFrisquetHA complet
- **@0xd33d33** - Implémentation Frisquet Connect
- **@jnilo** - Mise à jour du Wiki de @Burn
- **@dgeppert** - Tests avec RF69 et intégration PyScript
- **@corti23** - Solution ESPHome pour anciennes chaudières
- **@Spanky, @haribo77, @Gib, @FabAng** - Contributions et tests

---

*Dernière mise à jour : Janvier 2026*

