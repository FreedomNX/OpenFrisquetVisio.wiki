# Trame 17 bytes - Sonde/Satellite → Chaudière

Trame d'envoi de données depuis la sonde extérieure ou le satellite vers la chaudière.

## Structure Satellite

| Byte | Valeur | Description | Commentaire |
|------|--------|-------------|-------------|
| 0 | `0x11` | Nombre de bytes | 17 |
| 1 | `0x80` | Adresse destination | Chaudière |
| 2 | `0x20` | Adresse source | Satellite |
| 3 | | Request ID | Défini lors de l'association |
| 4 | | Numéro de message | Incrémenté à chaque échange |
| 5 | `0x01` | Type de message | demande=0x01, réponse=0x81 |
| 6 | `0x17` | Type constant | |
| 7 | `0xA0` | Sous-type constant | |
| 8 | | Unknown2 | 1 octet |
| 9-10 | | Message Static Part | 2 octets |
| 11-12 | | Température | Entier signé 16 bits |
| 13-14 | | Consigne | Entier signé 16 bits |
| 15 | | Mode (bitfield) | Voir détail ci-dessous |
| 16-17 | | Signature | 2 octets |

### Bitfield Mode (Octet 15)

| Bits | Signification |
|------|---------------|
| 0-2 | Unknown mode 1 (3 bits) |
| 3 | **Hors Gel** (1 bit) |
| 4-5 | Unknown mode 2 (2 bits) |
| 6 | **Dérogation** (1 bit) |
| 7 | **Soleil** / Mode jour (1 bit) |

## Structure Sonde Extérieure

| Byte | Valeur | Description | Commentaire |
|------|--------|-------------|-------------|
| 0 | `0x11` | Nombre de bytes | 17 |
| 1 | `0x80` | Adresse destination | Chaudière |
| 2 | `0x20` ou `0x14` | Adresse source | Sonde |
| 3 | | Request ID | Défini lors de l'association |
| 4 | | Numéro de message | Incrémenté à chaque échange |
| 5 | `0x01` | Type de message | demande=0x01 |
| 6 | `0x17` | Type constant | |
| 7-15 | | Données | Variables |
| 16 | `0x00` | Signe température | `0x00`=positif, autre=négatif |
| 17 | | **Température** | Valeur × 10 |

### Encodage Température Sonde

```cpp
// Octet 16 : signe (0x00 = positif)
// Octet 17 : valeur absolue × 10

// Exemple positif : 0x00 0xBF = 191 → 19.1°C
// Exemple négatif : 0xFF 0x32 → -5.0°C (hypothèse, à confirmer)

float temp;
if (byteArr[16] == 0x00) {
    temp = byteArr[17] / 10.0;
} else {
    // Température négative - format exact à confirmer
    temp = -((256 - byteArr[17]) / 10.0);
}
```

> ⚠️ **Note** : Le format exact des températures négatives n'est pas confirmé. Des tests hivernaux sont nécessaires.

## Timing

- **Émission normale** : Toutes les **10 minutes**
- **Changement de consigne** : Émission **immédiate**

## Exemple Sonde

```
11 80 20 6E 10 01 17 9C 54 00 04 A0 29 00 01 02 00 BF
│  │  │  │  │  │  │  └──────────────────────┘ │  └── Temp: 19.1°C
│  │  │  │  │  │  │  Données variables        └── Signe: positif
│  │  │  │  │  │  └── Type standard
│  │  │  │  │  └── Demande
│  │  │  │  └── Numéro séquence
│  │  │  └── Request ID
│  │  └── Source: Sonde
│  └── Destination: Chaudière
└── Longueur: 17 bytes
```

---

*Source : @Burn, @mgre*
