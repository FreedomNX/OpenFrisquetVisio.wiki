# Trame 63 bytes - Format Frisquet Connect

Format étendu utilisé pour la communication avec le module Frisquet Connect (0x7E).

## Structure Satellite → Chaudière (via Connect)

| Bytes | Valeur | Description |
|-------|--------|-------------|
| 1 | `0x80` | Destination : Chaudière |
| 2 | `0x08` | Source : Satellite Z1 |
| 3 | | Request ID |
| 4 | | Numéro de message (incrémenté) |
| 5 | `0x7E` | Destination finale : Connect |
| 6 | `0x17` | Type de message |
| 7-10 | | Données statiques (ex: `A1540015`) |
| 11-14 | | Données statiques (ex: `A1540018`) |
| 15 | `0x30` | Nombre de données (48 = 0x30) |
| 16 | | **Température Confort** | × 2 (ex: 0x9B = 155 → 20.5°C × 2 ≈ 41°C ??) |
| 17 | | **Température Réduit** | × 2 |
| 18 | | **Température Hors Gel** | × 2 |
| 19-20 | | **Mode de chauffage** | ex: `05 25` |
| 21 | `0x00` | Padding |
| 22-27 | | **Programmation Dimanche** |
| 28-33 | | **Programmation Lundi** |
| 34-39 | | **Programmation Mardi** |
| 40-45 | | **Programmation Mercredi** |
| 46-51 | | **Programmation Jeudi** |
| 52-57 | | **Programmation Vendredi** |
| 58-63 | | **Programmation Samedi** |

## Encodage des Températures de Consigne

Les températures de consigne semblent être encodées différemment :

```cpp
// Hypothèse : valeur / 7.5 ou autre facteur
// 0x9B (155) → 20.5°C → facteur ≈ 7.56
// 0x7D (125) → 17.5°C → facteur ≈ 7.14
// À confirmer !
```

## Programmation Hebdomadaire

Chaque jour est encodé sur **6 octets = 48 bits**, soit **0.5 heure par bit**.

### Décodage

Les octets sont lus en **LSB first** (Least Significant Bit first).

```
Exemple Lundi : 03 00 06 00 80 FF
Lecture LSB first de chaque octet :

Octet 1 : 03 = 00000011 → bits 0-1 actifs → 00h00-01h00
Octet 2 : 00 = 00000000 → rien
Octet 3 : 06 = 00000110 → bits 1-2 actifs → 08h30-09h30
Octet 4 : 00 = 00000000 → rien  
Octet 5 : 80 = 10000000 → bit 7 actif → 19h30-20h00
Octet 6 : FF = 11111111 → tous bits → 20h00-00h00
```

### Visualisation

```
Heure :  0  1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23
         |--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|
Octet 1: XX XX -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
Octet 2: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
Octet 3: -- -- -- -- -- -- -- -- XX XX -- -- -- -- -- -- -- -- -- -- -- -- -- --
Octet 4: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
Octet 5: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- XX -- -- -- --
Octet 6: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- XX XX XX XX

XX = Mode Confort, -- = Mode Réduit
```

### Programmation Type

```
Dimanche  : 0700E0FFFFFF → Confort toute la journée
Lundi     : 0300060080FF → Confort 0h-1h + 8h30-9h30 + 19h30-minuit
Samedi    : 0700E0FFFFFF → Confort toute la journée
```

## Trame Connect → Chaudière (Changement Température)

| Bytes | Valeur | Description |
|-------|--------|-------------|
| 1 | `0x80` | Destination : Chaudière |
| 2 | `0x7E` | Source : Connect |
| 3 | | Request ID |
| 4 | | Numéro de message |
| 5 | `0x08` | Destinataire final : Satellite Z1 |
| 6 | `0x17` | Type |
| 7-10 | | Données statiques |
| 11-14 | | Données statiques |
| 15 | `0x30` | Nombre de bytes restants |
| 16 | `0x8C` | Température Confort |
| 17 | `0x78` | Température Réduit |
| 18 | `0x46` | Température Hors Gel |
| 19-20 | `05 25` | Mode de chauffage |
| 21 | `0x00` | Padding |
| 22-63 | | Programmation (7 jours × 6 octets) |

## Exemple Complet

```
80 08 1A F8 7E 17 A1 54 00 15 A1 54 00 18 30 9B 7D 64 05 25 00 ...
│  │  │  │  │  │  └──────────────────────┘ │  │  │  │  └────┘
│  │  │  │  │  │  Données statiques        │  │  │  │  Mode
│  │  │  │  │  │                           │  │  │  └── H.Gel (15°C)
│  │  │  │  │  │                           │  │  └── Réduit (17.5°C)
│  │  │  │  │  │                           │  └── Confort (20.5°C)
│  │  │  │  │  │                           └── 48 données
│  │  │  │  │  └── Type message
│  │  │  │  └── Destinataire final: Connect
│  │  │  └── Numéro séquence
│  │  └── Request ID
│  └── Source: Satellite
└── Destination: Chaudière
```

---

*Source : @Burn, @0xd33d33, @jnilo - Analyse Connect*
