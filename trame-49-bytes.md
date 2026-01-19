# Trame 49 bytes - Chaudière → Satellite

Trame de réponse complète envoyée par la chaudière au satellite.

## Structure

> ⚠️ **Mise à jour 2024-2025** : Nombreux champs identifiés par @Freedom et @haribo77

Les températures sont encodées en **entiers signés 16 bits** (complément à deux), multipliés par 10.

| Byte | Valeur | Description | Commentaire |
|------|--------|-------------|-------------|
| 0 | `0x31` | Nombre de bytes | 49 (0x31) |
| 1 | `0x08` | Adresse destination | Satellite Z1 |
| 2 | `0x80` | Adresse source | Chaudière |
| 3 | | Request ID | Échange chaudière/Satellite |
| 4 | | Numéro de message | Incrémenté de 4 à chaque échange |
| 5 | `0x81` | Type de message | Réponse (0x01=demande, 0x81=réponse) |
| 6 | `0x17` | Type constant | Message standard |
| 7 | `0xA0` ou `0x2A` | Sous-type | A0=vers Satellite, 2A=réponse chaudière |
| **8-9** | | **Température extérieure** | × 10, signé ⚠️ **Nouveau** |
| 10-11 | `0x00 0x00` | Inconnu | |
| **12-17** | | **Date/Heure système** | YY MM DD HH MM SS |
| 18-19 | | Inconnu | |
| **20-21** | | **Température intérieure** | × 10 |
| **22-23** | | **Température consigne** | × 10 |
| 24-25 | | Inconnu | |
| 26-27 | | Inconnu | |
| **28-29** | | **Température ECS** | × 10 ⚠️ **Nouveau** |
| **30-31** | | **Température corps de chauffe** | × 10 ⚠️ **Nouveau** |
| **32-33** | | **Pression circuit** | × 100 (en bar) ⚠️ **Nouveau** |
| 34-37 | | Inconnu | |
| **38-41** | | **Consommation chauffage** | Compteur kWh ⚠️ **Nouveau** |
| **42-45** | | **Consommation ECS** | Compteur kWh ⚠️ **Nouveau** |
| 46-48 | | Données zones 2, 3 | Si multi-zones |

## Champs Découverts (2024-2025)

### Température Extérieure (Octets 8-9)

```cpp
// Exemple : 0x00 0x61 = 97 → 9.7°C
// Exemple : 0xFF 0xB2 = -78 → -7.8°C
int16_t temp_ext_raw = (byteArr[8] << 8) | byteArr[9];
float temp_ext = temp_ext_raw / 10.0;
```

### Date/Heure Système (Octets 12-17)

```cpp
// Format : YY MM DD HH MM SS
uint8_t year   = byteArr[12];  // ex: 23 = 2023
uint8_t month  = byteArr[13];
uint8_t day    = byteArr[14];
uint8_t hour   = byteArr[15];
uint8_t minute = byteArr[16];
uint8_t second = byteArr[17];
```

### Pression Circuit (Octets 32-33)

```cpp
// Pression en bar × 100
// Exemple : 0x00 0x96 = 150 → 1.50 bar
uint16_t pression_raw = (byteArr[32] << 8) | byteArr[33];
float pression_bar = pression_raw / 100.0;
```

### Consommations (Octets 38-45)

```cpp
// Compteurs 32 bits (4 octets chacun)
uint32_t conso_chauffage = (byteArr[38] << 24) | (byteArr[39] << 16) | 
                           (byteArr[40] << 8)  | byteArr[41];
uint32_t conso_ecs = (byteArr[42] << 24) | (byteArr[43] << 16) | 
                     (byteArr[44] << 8)  | byteArr[45];
```

## Exemple de Trame Complète

```
31 08 80 6E 10 81 17 2A 00 61 00 00 23 12 10 12 40 12 00 00 00 D6 00 AF ...
│  │  │  │  │  │  │  │  └─────┘     └──────────────────┘     └────┘└────┘
│  │  │  │  │  │  │  │  Temp ext    Date/Heure (YY MM DD    Temp   Consigne
│  │  │  │  │  │  │  │  9.7°C       HH MM SS)               int    17.5°C
│  │  │  │  │  │  │  └── Sous-type réponse                  21.4°C
│  │  │  │  │  │  └── Type standard
│  │  │  │  │  └── Réponse (0x81)
│  │  │  │  └── Numéro séquence
│  │  │  └── Request ID
│  │  └── Source: Chaudière
│  └── Destination: Satellite Z1
└── Longueur: 49 bytes
```

## Champs Encore Inconnus

Les octets suivants restent à identifier :
- 10-11, 18-19, 24-27, 34-37, 46-48

Si vous identifiez ces champs, merci de contribuer !

---

*Mis à jour : Janvier 2026 - Sources : @Burn (structure initiale), @Freedom, @haribo77 (nouveaux champs)*
