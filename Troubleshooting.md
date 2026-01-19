# Guide de Dépannage

## Problèmes Courants

### 🔴 Perte de Synchronisation après ~5 jours

**Symptôme** : L'ESP ne reçoit plus de réponses de la chaudière après plusieurs jours de fonctionnement.

**Causes possibles** :
- Drift de l'horloge interne ESP vs chaudière
- Accumulation d'erreurs dans le compteur de séquence
- Problème de la librairie radio (buffer overflow)

**Solutions** :

1. **Reset automatique par watchdog** :
```cpp
#include <esp_task_wdt.h>

void setup() {
    esp_task_wdt_init(30, true);  // 30 secondes timeout
    esp_task_wdt_add(NULL);
}

void loop() {
    esp_task_wdt_reset();
    // ... code principal
}
```

2. **Reset périodique programmé** :
```cpp
// Redémarrer tous les 4 jours
if (millis() > 4 * 24 * 60 * 60 * 1000UL) {
    ESP.restart();
}
```

3. **Synchronisation avec l'horloge chaudière** :
Utiliser la date/heure reçue dans les trames 49 bytes pour ajuster l'horloge ESP.

---

### 🔴 Pas de Réception de Trames

**Symptôme** : Aucune trame reçue, même en mode broadcast.

**Vérifications** :

1. **Antenne connectée** :
   - L'antenne 868 MHz doit être vissée
   - Sans antenne, portée < 1 mètre

2. **Paramètres radio** :
```cpp
// Vérifier ces valeurs
radio.setFrequency(868.96);      // Pas 868.0 !
radio.setBitRate(25.0);
radio.setFrequencyDeviation(50.0);  // ou 25.0
radio.setRxBandwidth(250.0);
```

3. **Network ID** :
```cpp
// Pour debug, utiliser broadcast
uint8_t broadcast[] = {0xFF, 0xFF, 0xFF, 0xFF};
radio.setSyncWord(broadcast, 4);
```

4. **Timing** :
   - Le satellite émet toutes les **10 minutes**
   - Être patient lors des premiers tests !

---

### 🔴 OTA Échoue (Timeout)

**Symptôme** : La mise à jour OTA échoue avec un timeout.

**Cause** : Le timeout par défaut est trop court.

**Solution** :
```cpp
// Dans platformio.ini
upload_flags = 
    --timeout=25000  ; 25 secondes, pas 25ms !

// Ou dans le code
ArduinoOTA.setTimeout(25000);
```

---

### 🔴 Température Affichée Incorrecte

**Symptôme** : La température remontée dans HA ne correspond pas à la réalité.

**Vérifications** :

1. **Encodage signé** :
```cpp
// Les températures sont des int16_t signés !
int16_t temp_raw = (byteArr[high] << 8) | byteArr[low];
float temp = temp_raw / 10.0;  // Diviser par 10
```

2. **Endianness** :
   - Vérifier si Big Endian ou Little Endian selon le champ
   - Généralement Big Endian (MSB first)

3. **Offset de calibration** :
   - Le satellite Frisquet a un étalonnage interne
   - Comparer avec un thermomètre de référence

---

### 🔴 Conflit avec le Satellite Physique

**Symptôme** : Messages erratiques, chaudière en défaut.

**Cause** : Deux appareils avec la même adresse émettent simultanément.

**Solution** :
> ⚠️ **Retirer les piles du satellite physique** avant d'utiliser l'ESP en mode satellite.

Alternative (mode Connect) :
- Émuler le Connect (0x7E) au lieu du Satellite (0x08)
- Permet de conserver le satellite ET l'ESP

---

### 🔴 Chaudière en Défaut "Sonde Défaillante"

**Symptôme** : La chaudière affiche une erreur de sonde extérieure.

**Cause** : Pas de trame reçue depuis > 20 minutes.

**Solutions** :

1. Vérifier que l'ESP émet bien toutes les 10 minutes
2. Rapprocher l'ESP de la chaudière
3. Vérifier l'orientation de l'antenne

```cpp
// Vérifier l'émission
void sendTemperature() {
    // ... construction trame
    int state = radio.transmit(buffer, len);
    if (state == RADIOLIB_ERR_NONE) {
        Serial.println("TX OK");
    } else {
        Serial.printf("TX Error: %d\n", state);
    }
}
```

---

### 🔴 Association Impossible

**Symptôme** : La chaudière répond au début mais jamais la trame finale.

**Causes possibles** :
- Slot d'association "bloqué" par une tentative précédente
- Timing incorrect dans la réponse
- Trame mal formée

**Solutions** :

1. **Supprimer la sonde via menu chaudière** :
   - Accéder au menu avancé (voir notice SAV)
   - Supprimer l'appareil sonde/Connect

2. **Reset valeurs d'usine** :
   - Ne supprime PAS les appareils associés
   - Réinitialise uniquement les paramètres

3. **Attendre 24h** :
   - Certains timeouts internes peuvent se réinitialiser

4. **Vérifier le timing de réponse** :
   - Répondre dans les 500ms après réception
   - Pas trop vite (> 50ms)

---

## Outils de Debug

### Logging RSSI/SNR

```cpp
void checkSignalQuality() {
    float rssi = radio.getRSSI();
    float snr = radio.getSNR();
    
    Serial.printf("RSSI: %.1f dBm, SNR: %.1f dB\n", rssi, snr);
    
    // Publier sur MQTT pour monitoring
    mqttClient.publish("frisquet/diagnostic/rssi", String(rssi).c_str());
    mqttClient.publish("frisquet/diagnostic/snr", String(snr).c_str());
}
```

### Seuils de Qualité

| RSSI | Qualité |
|------|---------|
| > -70 dBm | Excellent |
| -70 à -85 dBm | Bon |
| -85 à -100 dBm | Acceptable |
| < -100 dBm | Mauvais |

### Compteur d'Erreurs CRC

```cpp
uint32_t crcErrors = 0;

void onReceive() {
    int state = radio.receive(buffer, 0);
    if (state == RADIOLIB_ERR_CRC_MISMATCH) {
        crcErrors++;
        mqttClient.publish("frisquet/diagnostic/crc_errors", String(crcErrors).c_str());
    }
}
```

---

## Ressources

- [Forum HACF - Topic Principal](https://forum.hacf.fr/t/pilotage-chaudiere-frisquet-eco-radio-system-visio/19814)
- [Forum HACF - Suite](https://forum.hacf.fr/t/pilotage-chaudiere-frisquet-eco-radio-system-visio-suite/67032)
- [Guide Maintenance SAV Frisquet](https://appli.berrand-sarl.fr/wp-content/uploads/2021/03/sav-cahier-2020_1593777192.pdf)

---

*Mis à jour : Janvier 2026*
