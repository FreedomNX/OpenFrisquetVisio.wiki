# Identifiants des Appareils

## Network ID

Le **Network ID** est un identifiant de 4 octets partagé entre tous les appareils associés à une même chaudière. Il sert de mot de synchronisation radio (Sync Word).

### Récupération du Network ID

Lors de la phase d'association, la chaudière diffuse son Network ID :

```
RECEIVED [11] : 00 80 33 D8 02 41 04 NN NN NN NN
                                      └─────────┘
                                       Network ID
```

### Utilisation

```cpp
// Dans le code Arduino
uint8_t network_id[] = {0xNN, 0xNN, 0xNN, 0xNN};
radio.setSyncWord(network_id, 4);
```

Pour écouter **tous** les réseaux (mode promiscuous) :
```cpp
uint8_t network_id[] = {0xFF, 0xFF, 0xFF, 0xFF};
```

---

## Device ID (Adresses)

Chaque appareil du réseau Frisquet possède une adresse unique sur 1 octet.

### Table des Adresses

| Adresse | Appareil | Description |
|---------|----------|-------------|
| `0x80` | **Chaudière** | Panneau de commande principal |
| `0x08` | **Satellite Zone 1** | Thermostat d'ambiance Z1 |
| `0x09` | **Satellite Zone 2** | Thermostat d'ambiance Z2 |
| `0x0A` | **Satellite Zone 3** | Thermostat d'ambiance Z3 |
| `0x14` | **Sonde extérieure** | Capteur température extérieure (0x14 = 20 décimal) |
| `0x20` | **Sonde** (alt) | Adresse alternative sonde |
| `0x7E` | **Frisquet Connect** | Module cloud officiel |

### Format des Adresses dans les Trames

```
Octet 0 : Longueur (ou Destination selon format)
Octet 1 : Adresse Destination
Octet 2 : Adresse Source
```

Exemple de trame Satellite → Chaudière :
```
17 80 08 ...
   │  └── Source : 0x08 (Satellite Z1)
   └───── Destination : 0x80 (Chaudière)
```

Exemple de trame Chaudière → Satellite :
```
31 08 80 ...
   │  └── Source : 0x80 (Chaudière)
   └───── Destination : 0x08 (Satellite Z1)
```

### Émulation d'Appareils

Pour émuler un appareil, utiliser son adresse en source :

| Émulation | Adresse Source | Notes |
|-----------|---------------|-------|
| Sonde extérieure | `0x14` ou `0x20` | Le plus simple à implémenter |
| Satellite Z1 | `0x08` | Remplace le thermostat physique |
| Frisquet Connect | `0x7E` | Accès aux fonctions étendues |

> ⚠️ **Attention** : Émuler un satellite nécessite de **retirer les piles** du satellite physique pour éviter les conflits.

---

## Request ID

Le **Request ID** est un identifiant d'échange défini lors de la phase d'association. Il permet d'apparier les demandes et réponses.

Position : Généralement à l'octet 3 des trames.

```
17 80 08 6E ...
         └── Request ID
```

---

*Source : Analyse de @Burn et @mgre*
