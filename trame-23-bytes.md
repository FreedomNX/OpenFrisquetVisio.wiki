# Trame 23 bytes - Satellite → Chaudière

Trame standard envoyée par le satellite (thermostat) vers la chaudière.

## Structure

| Byte | Valeur | Description | Commentaire |
|------|--------|-------------|-------------|
| 0 | `0x17` | Nombre de bytes | 23 (0x17) |
| 1 | `0x80` | Adresse destination | Chaudière |
| 2 | `0x08` | Adresse source | Satellite Z1 (0x09=Z2, 0x0A=Z3) |
| 3 | | Request ID | Défini lors de l'association |
| 4 | | Numéro de message | Incrémenté à chaque échange |
| 5 | `0x01` | Type de message | demande=0x01, réponse=0x81 |
| 6 | `0x17` | Type constant | Message standard |
| 7 | `0x03` | Sous-type | |
| 8-15 | | Données | Variables selon contexte |
| 16-17 | | Température intérieure | Entier signé × 10 |
| 18-19 | | Température consigne | Entier signé × 10 |
| 20 | `0x00` | Inconnu | |
| 21 | | **Mode** | Voir table des modes |
| 22-23 | `0x00 0x00` | Padding/Checksum | |

## Encodage des Températures

Les températures sont encodées en **entiers signés 16 bits** (complément à deux), multipliés par 10 :

```cpp
// Décodage
float temp = (int16_t)((byteArr[16] << 8) | byteArr[17]) / 10.0;

// Exemple : 0x00 0xD6 = 214 → 21.4°C
// Exemple : 0xFF 0xB2 = -78 → -7.8°C (température négative)
```

## Modes de Fonctionnement (Octet 21)

> ⚠️ **Mise à jour 2024-2025** : Clarification des valeurs de mode

| Valeur | Mode | Description |
|--------|------|-------------|
| `0x00` | **Réduit** | Mode économie (nuit) |
| `0x03` | **Confort** | Mode normal (jour) |
| `0x04` | **Hors Gel** | Température minimale (~7°C) |
| `0x08` | **Auto** | Selon programmation horaire |

### Décodage Bitfield (Octet 21)

L'octet 21 peut être interprété comme un bitfield :

| Bit | Signification |
|-----|---------------|
| 0 | IN (intérieur ?) |
| 1 | OUT (extérieur ?) |
| 2-3 | Inconnu |
| 4 | Hors Gel actif |
| 5 | Mode Auto actif |
| 6-7 | Inconnu |

Exemple : `0x20` = `00100000` = bit 5 actif = Mode Auto

## Séquence de Démarrage

> **Nouveau (2025)** : Découverte par @Spanky

Lors du démarrage du satellite, la séquence est :

1. **3 trames type 0x17** avec numéro de séquence incrémenté de **+1** (pas +2)
2. **1 trame type 0x43** (handshake)
3. **Cycle normal** : trames toutes les 10 minutes, incrémentation **+2**

```
Démarrage :
  Trame 1 : seq=0x10, type=0x17
  Trame 2 : seq=0x11, type=0x17  (+1)
  Trame 3 : seq=0x12, type=0x17  (+1)
  Trame 4 : seq=0x13, type=0x43  (handshake)
  
Fonctionnement normal :
  Trame 5 : seq=0x14, type=0x17
  Trame 6 : seq=0x16, type=0x17  (+2)
  Trame 7 : seq=0x18, type=0x17  (+2)
  ...
```

## Exemple de Trame

```
17 80 08 6E 10 01 17 03 00 01 A0 2F 00 04 08 00 D0 00 CD 00 01 01 C3
│  │  │  │  │  │  │  │                       │     │     │
│  │  │  │  │  │  │  └── Sous-type           │     │     └── Mode + flags
│  │  │  │  │  │  └── Type standard (0x17)   │     └── Consigne: 20.5°C
│  │  │  │  │  └── Demande (0x01)            └── Temp int: 20.8°C
│  │  │  │  └── Numéro séquence
│  │  │  └── Request ID
│  │  └── Source: Satellite Z1
│  └── Destination: Chaudière
└── Longueur: 23 bytes
```

---

*Mis à jour : Janvier 2026 - Sources : @Burn, @Freedom, @Spanky*
