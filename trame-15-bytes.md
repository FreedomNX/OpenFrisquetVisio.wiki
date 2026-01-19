# Trame 15 bytes - Chaudière → Sonde

Trame de réponse envoyée par la chaudière à la sonde extérieure.

## Structure

| Byte | Valeur | Description | Commentaire |
|------|--------|-------------|-------------|
| 0 | `0x0F` | Nombre de bytes | 15 |
| 1 | `0x20` | Adresse destination | Sonde extérieure |
| 2 | `0x80` | Adresse source | Chaudière |
| 3 | | Request ID | Défini lors de l'association |
| 4 | | Numéro de message | Accusé de réception |
| 5 | `0x01` | Type de message | demande=0x01, réponse=0x81 |
| 6 | `0x17` | Type constant | Message standard |
| 7-8 | `0xA0 0x2A` | Sous-type | A0=Satellite, 2A=réponse chaudière |
| 8 | | Année | ex: `23` = 2023 |
| 9 | | Mois | ex: `03` = Mars |
| 10 | | Jour | ex: `29` |
| 11 | | Heure | ex: `16` |
| 12 | | Minute | ex: `29` |
| 13 | | Seconde | ex: `48` |
| 14 | | Mode de chauffe | `20`=Réduit, `28`=Confort |
| 15 | | Séquentiel quotidien | Change à minuit |

## Mode de Chauffe (Octet 14)

| Valeur | Mode |
|--------|------|
| `0x20` | Réduit (nuit/économie) |
| `0x28` | Confort (jour) |

## Séquentiel Quotidien (Octet 15)

Cette valeur change tous les jours à minuit. Elle semble servir à :
- Synchroniser les appareils
- Détecter les pertes de communication prolongées

## Exemple

```
0F 20 80 6E 10 81 17 A0 2A 17 0C 1D 10 1D 30 20 05
│  │  │  │  │  │  │  └────┘ └──────────────┘ │  │
│  │  │  │  │  │  │  Sous-type  Date/Heure   │  └── Séq. quotidien
│  │  │  │  │  │  │            23/12/29      └── Mode Réduit
│  │  │  │  │  │  │            16:29:48
│  │  │  │  │  │  └── Type standard
│  │  │  │  │  └── Réponse
│  │  │  │  └── Numéro séquence
│  │  │  └── Request ID
│  │  └── Source: Chaudière
│  └── Destination: Sonde
└── Longueur: 15 bytes
```

---

*Source : @Burn*
