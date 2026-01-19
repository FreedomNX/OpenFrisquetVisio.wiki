# Boiler Payload - Messages de la Chaudière

Types de messages envoyés par la chaudière (adresse source `0x80`).

## Types de Payload

| Type | Taille | Description |
|------|--------|-------------|
| ChaudiereAssociationBroadcast | 11 bytes | Diffusion pour association |
| ChaudiereSondeResponseMessage | 15 bytes | Réponse à la sonde extérieure |
| ChaudiereSetTemperatureMessageResponse | 49 bytes | Réponse complète au satellite |
| ChaudiereToSatelliteUnknownMessageResponse | 55 bytes | Message étendu (rare) |
| ChaudiereUnknownMessage | Variable | Messages non identifiés |

---

## ChaudiereAssociationBroadcast (11 bytes)

Diffusé lors de l'activation du mode association.

| Champ | Type | Description |
|-------|------|-------------|
| unknown | u8 | Octet inconnu |
| network_id | [u8; 4] | Network ID à partager |

```
Exemple : 00 80 33 D8 02 41 04 NN NN NN NN
                               └─────────┘
                                Network ID
```

---

## ChaudiereSondeResponseMessage (15 bytes)

Réponse envoyée à la sonde extérieure après réception de sa température.

| Champ | Type | Description |
|-------|------|-------------|
| unknown_start | u8 | Octet d'en-tête |
| year | u8 | Année (ex: 23 = 2023) |
| month | u8 | Mois |
| day | u8 | Jour |
| hour | u8 | Heure |
| minute | u8 | Minute |
| second | u8 | Seconde |
| data | Vec<u8> | Données additionnelles |

Voir [trame-15-bytes](trame-15-bytes) pour le détail.

---

## ChaudiereSetTemperatureMessageResponse (49 bytes)

Réponse complète envoyée au satellite avec toutes les informations système.

| Champ | Type | Description |
|-------|------|-------------|
| unknown_start | [u8; 2] | En-tête |
| **temperature_exterieure** | i16 | Température ext. × 10 |
| unknown | u8 | |
| year | u8 | Année |
| month | u8 | Mois |
| day | u8 | Jour |
| hour | u8 | Heure |
| minute | u8 | Minute |
| second | u8 | Seconde |
| unknown_1 | [u8; 3] | |
| **temperature** | i16 | Temp. intérieure × 10 |
| **consigne** | i16 | Consigne × 10 |
| unknown_2 | [u8; 2] | |
| signature | [u8; 3] | |
| static_part_2 | [u8; 20] | Données étendues |

### Champs Additionnels Découverts (2024-2025)

| Offset | Champ | Type |
|--------|-------|------|
| 28-29 | Température ECS | i16 (× 10) |
| 30-31 | Température corps de chauffe | i16 (× 10) |
| 32-33 | Pression circuit | u16 (× 100, en bar) |
| 38-41 | Consommation chauffage | u32 |
| 42-45 | Consommation ECS | u32 |

Voir [trame-49-bytes](trame-49-bytes) pour le détail complet.

---

## ChaudiereToSatelliteUnknownMessageResponse (55 bytes)

Message étendu observé dans certaines configurations. Structure partiellement identifiée.

| Champ | Type | Description |
|-------|------|-------------|
| data | Vec<u8> | Contenu variable |

---

## Décodage en Rust

Extrait de [frisquet-commander](https://github.com/mgrenonville/frisquet-commander) :

```rust
#[derive(Debug)]
pub enum ChaudierePayload {
    ChaudiereAssociationBroadcast { 
        unknown: u8, 
        network_id: [u8; 4] 
    },
    ChaudiereSondeResponseMessage { 
        unknown_start: u8, 
        year: u8, 
        month: u8, 
        day: u8, 
        hour: u8, 
        minute: u8, 
        second: u8, 
        data: Vec<u8> 
    },
    ChaudiereSetTemperatureMessageResponse { 
        unknown_start: [u8; 2], 
        temperature_exterieure: i16, 
        unknown: u8, 
        year: u8, 
        month: u8, 
        day: u8, 
        hour: u8, 
        minute: u8, 
        second: u8, 
        unknown_1: [u8; 3], 
        temperature: i16, 
        consigne: i16, 
        unknown_2: [u8; 2], 
        signature: [u8; 3], 
        static_part_2: [u8; 20] 
    },
    ChaudiereUnknownMessage { 
        data: Vec<u8> 
    },
}
```

---

*Source : @Burn, @mgre*
