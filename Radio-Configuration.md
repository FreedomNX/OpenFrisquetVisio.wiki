# Configuration Radio

## Paramètres Découverts

Les chaudières Frisquet Visio utilisent une modulation **FSK** (Frequency Shift Keying) sur la bande 868 MHz.

### Configuration RadioLib pour SX1262

```cpp
#include <RadioLib.h>

SX1262 radio = new Module(SS, DIO0, RST_LoRa, BUSY_LoRa);

void setupRadio() {
    // Initialisation FSK
    int state = radio.beginFSK();
    
    // Paramètres radio
    state = radio.setFrequency(868.96);      // Fréquence : 868.96 MHz
    state = radio.setBitRate(25.0);          // Bitrate : 25 kbps
    state = radio.setFrequencyDeviation(50.0); // Déviation : 50 kHz (ou 25 kHz selon sources)
    state = radio.setRxBandwidth(250.0);     // Bande passante RX : 250 kHz
    state = radio.setPreambleLength(4);      // Préambule : 4 symboles
    
    // Mot de synchronisation (Network ID)
    uint8_t network_id[] = {0xNN, 0xNN, 0xNN, 0xNN};
    state = radio.setSyncWord(network_id, 4);
    
    // Pas de CRC hardware (géré par le protocole)
    state = radio.setCRC(false);
}
```

### Paramètres Détaillés

| Paramètre | Valeur | Notes |
|-----------|--------|-------|
| **Fréquence** | 868.96 MHz | Bande ISM Europe |
| **Modulation** | FSK | Pas de LoRa |
| **Bitrate** | 25 kbps | |
| **Déviation** | 50 kHz | Certaines sources indiquent 25 kHz |
| **Bande passante RX** | 250 kHz | Pour une bonne réception |
| **Préambule** | 4 symboles | Minimum pour détection |
| **Sync Word** | 4 octets | = Network ID |
| **CRC** | Désactivé | Checksum applicatif |

### Chipsets Compatibles

| Chipset | Carte | Compatibilité | Notes |
|---------|-------|---------------|-------|
| **SX1262** | Heltec WiFi LoRa 32 V3 | ✅ Recommandé | FSK natif, bien supporté |
| **SX1276/78** | Heltec V2, TTGO | ⚠️ Limité | FSK possible mais moins stable |
| **RF69** | Adafruit Feather | ✅ Fonctionnel | Équivalent SX1231 |
| **CC1101** | YardStick One | ✅ Testé | Utilisé pour sniffing |
| **SX1211** | Module Frisquet | ✅ Original | Chipset natif des équipements Frisquet |

### Vérification avec SDR

Pour vérifier la présence du signal Frisquet :

```bash
# Avec gqrx ou autre SDR
# Fréquence : 868.96 MHz
# Mode : FM (pour visualiser FSK)
# Bande passante : ~100 kHz
```

Le signal apparaît comme des "bursts" espacés de ~10 minutes (émission satellite).

### Notes Importantes

1. **Déviation FSK** : Les sources varient entre 25 kHz et 50 kHz. Tester les deux si réception difficile.

2. **Sync Word = Network ID** : Le mot de synchronisation radio EST le Network ID de la chaudière. Utiliser `0xFFFFFFFF` pour écouter tous les réseaux.

3. **Pas de Manchester/Whitening** : Contrairement à d'autres protocoles 868 MHz, Frisquet n'utilise pas d'encodage Manchester ni de data whitening.

4. **Timing** : Le satellite émet environ toutes les **10 minutes**. Être patient lors des tests !

---

*Source : Analyse de @mgre, @dgeppert et @Burn sur le forum HACF*
