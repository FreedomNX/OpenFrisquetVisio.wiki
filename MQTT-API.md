# API MQTT

Documentation des topics MQTT pour l'intégration Home Assistant.

## MQTT Discovery

Le projet HeltecFrisquetHA utilise le **MQTT Discovery** de Home Assistant pour créer automatiquement les entités.

### Préfixe de Découverte

```
homeassistant/<type>/<device_id>/<entity>/config
```

### Exemple de Configuration Discovery

```json
{
  "name": "Frisquet Temperature Interieure",
  "unique_id": "frisquet_temp_int",
  "state_topic": "frisquet/sensor/temperature_interieure/state",
  "unit_of_measurement": "°C",
  "device_class": "temperature",
  "device": {
    "identifiers": ["frisquet_esp32"],
    "name": "Frisquet ESP32",
    "model": "HeltecFrisquetHA",
    "manufacturer": "DIY"
  }
}
```

---

## Topics de Données (State)

### Capteurs de Température

| Topic | Description | Unité |
|-------|-------------|-------|
| `frisquet/sensor/temperature_interieure/state` | Température ambiante | °C |
| `frisquet/sensor/temperature_exterieure/state` | Température extérieure | °C |
| `frisquet/sensor/temperature_consigne/state` | Température de consigne | °C |
| `frisquet/sensor/temperature_ecs/state` | Température ECS | °C |
| `frisquet/sensor/temperature_corps_chauffe/state` | Corps de chauffe | °C |

### Autres Capteurs

| Topic | Description | Unité |
|-------|-------------|-------|
| `frisquet/sensor/pression/state` | Pression circuit | bar |
| `frisquet/sensor/consommation_chauffage/state` | Compteur chauffage | kWh |
| `frisquet/sensor/consommation_ecs/state` | Compteur ECS | kWh |

### Diagnostics

| Topic | Description |
|-------|-------------|
| `frisquet/sensor/rssi/state` | Force du signal radio (dBm) |
| `frisquet/sensor/snr/state` | Rapport signal/bruit (dB) |
| `frisquet/diagnostic/crc_errors` | Compteur erreurs CRC |
| `frisquet/diagnostic/last_rx` | Timestamp dernière réception |

---

## Topics de Commande

### Température de Consigne

```
Topic: frisquet/climate/zone1/temperature/set
Payload: 20.5
```

### Mode de Fonctionnement

```
Topic: frisquet/select/mode/set
Payload: "confort" | "reduit" | "hors_gel" | "auto"
```

### Mode ECS (si Connect émulé)

```
Topic: frisquet/select/mode_ecs/set
Payload: "max" | "eco" | "eco_plus" | "stop"
```

### Température Extérieure Virtuelle

Pour utiliser une température météo au lieu du DS18B20 :

```
Topic: homeassistant/sensor/frisquet/tempExterieure/set
Payload: 12.5
```

Exemple d'automatisation HA :

```yaml
alias: "Température extérieure MQTT"
description: "Push Netatmo external temp to MQTT for Frisquet"
trigger:
  - platform: time_pattern
    minutes: "/5"
action:
  - service: mqtt.publish
    data:
      topic: "homeassistant/sensor/frisquet/tempExterieure/set"
      payload: "{{ states('sensor.netatmo_outdoor_temperature') }}"
      qos: "1"
      retain: true
mode: single
```

---

## Topics de Contrôle

### Association

```
Topic: frisquet/button/association_sonde/press
Payload: (vide)
```

```
Topic: frisquet/button/association_connect/press
Payload: (vide)
```

### Reset

```
Topic: frisquet/button/reset_nvs/press
Payload: (vide)
```

### Boost (si implémenté)

```
Topic: frisquet/button/boost/press
Payload: (vide)
```

---

## Entité Climate

Le projet expose une entité `climate` native pour HA :

```yaml
climate:
  - platform: mqtt
    name: "Chauffage Frisquet Z1"
    unique_id: "frisquet_climate_z1"
    
    modes:
      - "auto"
      - "heat"
      - "off"
    
    current_temperature_topic: "frisquet/sensor/temperature_interieure/state"
    temperature_command_topic: "frisquet/climate/zone1/temperature/set"
    temperature_state_topic: "frisquet/sensor/temperature_consigne/state"
    
    mode_command_topic: "frisquet/select/mode/set"
    mode_state_topic: "frisquet/select/mode/state"
    
    min_temp: 7
    max_temp: 28
    temp_step: 0.5
```

### Carte Lovelace

```yaml
type: thermostat
entity: climate.chauffage_frisquet_z1
name: Chauffage Zone 1
```

---

## Payload Brut (Debug)

Pour le debug, le payload brut peut être publié :

```
Topic: frisquet/debug/rx
Payload: "31 08 80 6E 10 81 17 2A 00 61 00 00 23..."
```

```
Topic: frisquet/debug/tx
Payload: "17 80 08 6E 10 01 17 03..."
```

---

## Configuration MQTT

### Exemple config.h

```cpp
// Configuration MQTT
const char* mqttServer = "192.168.1.100";
const int mqttPort = 1883;
const char* mqttUsername = "mqtt_user";
const char* mqttPassword = "mqtt_password";
const char* mqttClientId = "frisquet_esp32";

// Topics de base
const char* MQTT_BASE_TOPIC = "frisquet";
const char* MQTT_DISCOVERY_PREFIX = "homeassistant";
```

### Connexion avec Credentials

```cpp
#include <PubSubClient.h>

WiFiClient espClient;
PubSubClient mqttClient(espClient);

void connectMQTT() {
    while (!mqttClient.connected()) {
        if (mqttClient.connect(mqttClientId, mqttUsername, mqttPassword)) {
            // Souscrire aux topics de commande
            mqttClient.subscribe("frisquet/+/+/set");
            mqttClient.subscribe("frisquet/button/+/press");
        } else {
            delay(5000);
        }
    }
}
```

---

*Mis à jour : Janvier 2026 - Basé sur HeltecFrisquetHA*
