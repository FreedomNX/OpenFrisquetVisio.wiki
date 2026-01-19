# Outdoor Sonde Payload - Messages de la Sonde Extérieure

Types de messages envoyés par la sonde extérieure (adresse source `0x14` ou `0x20`).

## Types de Payload

| Type | Taille | Description |
|------|--------|-------------|
| SondeTemperatureMessage | 17 bytes | Envoi périodique température |
| SondeAssociationAnnounceMessage | 6 bytes | Annonce pour association |
| SondeInitMessage | 8 bytes | Initialisation après association |
| SondeUnknownMessage | Variable | Messages non identifiés |

---

## SondeTemperatureMessage (17 bytes)

Message principal envoyé toutes les **10 minutes** pour transmettre la température extérieure.

| Champ | Type | Description |
|-------|------|-------------|
| data | [u8; 9] | Données d'en-tête |
| temperature | i16 | Température × 10 (signé) |

### Encodage Température

```cpp
// Les 2 derniers octets contiennent la température
// Octet 16 : signe/MSB
// Octet 17 : valeur/LSB

// Température positive (ex: 19.1°C)
// Octet 16 = 0x00, Octet 17 = 0xBF (191)
float temp = byteArr[17] / 10.0;  // = 19.1

// Température négative (ex: -5.0°C) - format à confirmer
// Hypothèse : complément à deux sur 16 bits
int16_t raw = (byteArr[16] << 8) | byteArr[17];
float temp = raw / 10.0;
```

### Comportement Temporel

- **Émission normale** : toutes les 10 minutes
- **Timeout chaudière** : si pas de réception pendant > 20 min → défaut sonde
- **Plage** : -40°C à +50°C environ

---

## SondeAssociationAnnounceMessage (6 bytes)

Envoyé lors de la phase d'association pour s'identifier auprès de la chaudière.

| Champ | Type | Description |
|-------|------|-------------|
| data | Vec<u8> | Données d'identification |

### Séquence d'Association

1. Chaudière en mode association → broadcast sur `0xFFFFFFFF`
2. Sonde reçoit le broadcast et envoie `SondeAssociationAnnounceMessage`
3. Chaudière répond avec confirmation + Network ID
4. Sonde sauvegarde le Network ID

---

## SondeInitMessage (8 bytes)

Message d'initialisation envoyé après une association réussie ou au démarrage.

| Champ | Type | Description |
|-------|------|-------------|
| data | Vec<u8> | Données d'initialisation |

---

## Émulation de Sonde

L'émulation de sonde est le cas d'usage le plus simple et le plus stable.

### Avantages

- Pas besoin de retirer le satellite physique
- La chaudière conserve sa régulation modulante
- Permet d'utiliser une source de température alternative (météo HA)

### Code Arduino Simplifié

```cpp
#include <RadioLib.h>

SX1262 radio = new Module(SS, DIO0, RST_LoRa, BUSY_LoRa);

// Network ID de votre chaudière
uint8_t network_id[] = {0xNN, 0xNN, 0xNN, 0xNN};

// Construction trame température
void sendTemperature(float temp) {
    uint8_t buffer[17];
    
    // En-tête (à adapter selon votre association)
    buffer[0] = 0x11;  // Longueur
    buffer[1] = 0x80;  // Destination: Chaudière
    buffer[2] = 0x14;  // Source: Sonde (ou 0x20)
    buffer[3] = request_id;  // Votre Request ID
    buffer[4] = seq_number++;  // Incrémenté
    buffer[5] = 0x01;  // Type demande
    buffer[6] = 0x17;  // Type message
    // ... octets 7-15 selon votre config
    
    // Température
    int16_t temp_raw = (int16_t)(temp * 10);
    buffer[16] = (temp_raw >> 8) & 0xFF;
    buffer[17] = temp_raw & 0xFF;
    
    radio.transmit(buffer, 17);
}

void loop() {
    static unsigned long lastSend = 0;
    
    // Envoi toutes les 10 minutes
    if (millis() - lastSend > 600000) {
        float temp = readDS18B20();  // ou température MQTT
        sendTemperature(temp);
        lastSend = millis();
    }
}
```

### Mode Virtuel (sans DS18B20)

```cpp
// Recevoir température via MQTT
void mqttCallback(char* topic, byte* payload, unsigned int length) {
    if (strcmp(topic, "frisquet/sonde/temperature/set") == 0) {
        char temp_str[10];
        memcpy(temp_str, payload, length);
        temp_str[length] = '\0';
        virtualTemperature = atof(temp_str);
    }
}

void loop() {
    // Utiliser virtualTemperature au lieu de readDS18B20()
    sendTemperature(virtualTemperature);
}
```

---

## Décodage en Rust

```rust
#[derive(Debug)]
pub enum SondePayload {
    SondeTemperatureMessage { 
        data: [u8; 9], 
        temperature: i16 
    },
    SondeAssociationAnnounceMessage { 
        data: Vec<u8> 
    },
    SondeInitMessage { 
        data: Vec<u8> 
    },
    SondeUnknownMessage { 
        data: Vec<u8> 
    },
}
```

---

*Source : @Burn, @mgre, @Freedom*
