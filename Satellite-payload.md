# Satellite Payload - Messages du Satellite

Types de messages envoyés par le satellite/thermostat (adresse source `0x08`, `0x09`, `0x0A` selon la zone).

## Adresses par Zone

| Zone | Adresse |
|------|---------|
| Zone 1 | `0x08` |
| Zone 2 | `0x09` |
| Zone 3 | `0x0A` |

## Types de Payload

| Type | Taille | Description |
|------|--------|-------------|
| SatelliteInitMessage | 17 bytes | Initialisation au démarrage |
| SatelliteInitEmptyMessage | 8 bytes | Init vide |
| SatelliteAssociationAnnounceMessage | 10 bytes | Annonce pour association |
| SatelliteSetTemperatureMessage | 23 bytes | Envoi température + consigne |
| SatelliteUnknownMessage | Variable | Messages non identifiés |

---

## SatelliteSetTemperatureMessage (23 bytes)

Message principal envoyé par le satellite, contenant les températures et le mode.

| Champ | Type | Description |
|-------|------|-------------|
| static_part | [u8; 4] | En-tête statique |
| unknown_1 | [u8; 4] | Données variables |
| temperature | i16 | Temp. intérieure × 10 |
| consigne | i16 | Consigne × 10 |
| mode | u8 | Mode de fonctionnement |
| unknown_2 | [u8; 6] | Padding/données |

### Modes de Fonctionnement

| Valeur | Mode | Description |
|--------|------|-------------|
| `0x00` | **Réduit** | Mode économie (nuit) |
| `0x03` | **Confort** | Mode normal (jour) |
| `0x04` | **Hors Gel** | Température minimale (~7°C) |
| `0x08` | **Auto** | Selon programmation |

Voir [trame-23-bytes](trame-23-bytes) pour le détail complet.

---

## SatelliteInitMessage (17 bytes)

Envoyé au démarrage du satellite ou après une association.

| Champ | Type | Description |
|-------|------|-------------|
| static_part | [u8; 7] | Partie fixe |
| message_part | [u8; 3] | Données message |

---

## SatelliteInitEmptyMessage (8 bytes)

Message d'initialisation minimal.

| Champ | Type | Description |
|-------|------|-------------|
| data | Vec<u8> | Contenu minimal |

---

## SatelliteAssociationAnnounceMessage (10 bytes)

Annonce lors de l'association.

| Champ | Type | Description |
|-------|------|-------------|
| unknown | u8 | Octet d'en-tête |
| version | [u8; 3] | Version firmware ? |

---

## Séquence de Démarrage

> **Découverte 2025** par @Spanky

Lors du démarrage (power-on ou réveil), le satellite exécute :

```
1. Trame type 0x17, seq = N     (+1)
2. Trame type 0x17, seq = N+1   (+1)  
3. Trame type 0x17, seq = N+2   (+1)
4. Trame type 0x43, seq = N+3   (handshake)
5. Cycle normal : type 0x17, seq += 2 toutes les 10 min
```

### Importance du Handshake (0x43)

La trame type `0x43` semble être un "handshake" nécessaire pour que la chaudière considère la communication comme établie.

---

## Comportement Temporel

| Action | Fréquence |
|--------|-----------|
| Émission normale | Toutes les **10 minutes** |
| Changement consigne | **Immédiat** |
| Changement mode | **Immédiat** |
| Timeout chaudière | **20 minutes** sans réponse → défaut |

### Note sur les Cycles d'Écoute

Le satellite physique **n'écoute pas en continu** pour économiser les piles. Il se réveille périodiquement pour :
1. Émettre sa trame
2. Écouter une réponse pendant quelques secondes
3. Retourner en veille

Ceci explique pourquoi les commandes depuis la chaudière peuvent avoir un **délai de réponse variable** (jusqu'à ~1 minute).

---

## Émulation de Satellite

> ⚠️ **Attention** : L'émulation de satellite est plus complexe que l'émulation de sonde.

### Contraintes

1. **Retirer le satellite physique** (enlever les piles) pour éviter les conflits
2. Respecter le timing d'émission (10 min)
3. Implémenter la séquence de démarrage
4. Gérer les acquittements

### Risques

- **Absence d'émission > 20 min** : la chaudière passe en défaut
- **Température erronée** : la régulation s'emballe
- **Boucle de feedback cassée** : surconsommation possible

### Alternative Recommandée

Préférer l'émulation **Connect (0x7E)** qui permet de :
- Conserver le satellite physique comme backup
- Intervenir uniquement en surcharge des consignes
- Moins de risque en cas de panne ESP

---

## Décodage en Rust

```rust
#[derive(Debug)]
pub enum SatellitePayload {
    SatelliteInitMessage { 
        static_part: [u8; 7], 
        message_part: [u8; 3] 
    },
    SatelliteInitEmptyMessage { 
        data: Vec<u8> 
    },
    SatelliteAssociationAnnounceMessage { 
        unknown: u8, 
        version: [u8; 3] 
    },
    SatelliteSetTemperatureMessage {
        // Structure complète 23 bytes
        // Voir trame-23-bytes pour détail
    },
    SatelliteUnknownMessage { 
        data: Vec<u8> 
    },
}
```

---

*Source : @Burn, @mgre, @Spanky, @Freedom*
