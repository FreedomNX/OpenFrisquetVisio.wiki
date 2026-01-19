# Procédures d'Association

## Principe Général

L'association permet à un nouvel appareil de rejoindre le réseau Frisquet. Durant cette phase :

1. La chaudière diffuse son **Network ID** sur le réseau broadcast `0xFFFFFFFF`
2. L'appareil répond avec son identifiant
3. La chaudière confirme et les deux mémorisent le Network ID

> ⚠️ **Important** : Une association ratée peut "bloquer" un slot. Voir [Troubleshooting](Troubleshooting) pour les solutions.

---

## Association Sonde Extérieure

### Prérequis

- ESP configuré avec Network ID `0xFFFFFFFF` (broadcast)
- Chaudière en mode association sonde

### Séquence

```
┌─────────────┐                    ┌─────────────┐
│  Chaudière  │                    │    ESP      │
└──────┬──────┘                    └──────┬──────┘
       │                                  │
       │  1. Broadcast Association        │
       │  (Network ID dans payload)       │
       │ ─────────────────────────────────>
       │                                  │
       │  2. Réponse avec ID Sonde        │
       │  (0x14 ou 0x20)                  │
       │ <─────────────────────────────────
       │                                  │
       │  3. Confirmation + Network ID    │
       │                                  │
       │ ─────────────────────────────────>
       │                                  │
       │  4. Sonde sauvegarde Network ID  │
       │     en mémoire NVS               │
       │                                  │
```

### Étapes Détaillées

#### 1. Activer le mode association sur la chaudière

Selon le modèle, via le menu du panneau de commande.

#### 2. Configurer l'ESP en écoute broadcast

```cpp
uint8_t broadcast_id[] = {0xFF, 0xFF, 0xFF, 0xFF};
radio.setSyncWord(broadcast_id, 4);
```

#### 3. Attendre la trame d'association

```
RECEIVED [11] : 00 80 33 D8 02 41 04 NN NN NN NN
                                      └─────────┘
                                       Network ID
```

#### 4. Répondre avec l'identifiant sonde

```cpp
// Envoyer trame SondeAssociationAnnounceMessage
// Source = 0x14 ou 0x20 (sonde)
// Destination = 0x80 (chaudière)
```

#### 5. Sauvegarder le Network ID

```cpp
#include <Preferences.h>

Preferences prefs;
prefs.begin("frisquet", false);
prefs.putBytes("network_id", network_id, 4);
prefs.end();
```

### Code de Référence (Rust)

Extrait de [frisquet-commander](https://github.com/mgrenonville/frisquet-commander) par @mgre :

```rust
fn startAssociation(cli: &Client, rx: &Receiver<Option<Message>>) {
    publish(&cli, &SetNetworkId { network_id: "ffffffff".to_string() });
    println!("Setting network_id to ffffffff");
    publish(&cli, &Listen {});
    println!("Waiting broadcast networkId message");

    if let (metadata, FrisquetData::Chaudiere(data)) = awaitMessage(rx) {
        publish(&cli, &Sleep {});
        println!("Received a message {data:?}");

        if let ChaudierePayload::ChaudiereAssociationBroadcast { unknown, network_id } = data {
            // Répondre et sauvegarder le network_id
        }
    }
}
```

---

## Association Frisquet Connect

### Prérequis

- ESP configuré avec Network ID `0xFFFFFFFF`
- Chaudière compatible Connect (post-2015)
- Chaudière en mode association Connect

### Séquence

```
┌─────────────┐                    ┌─────────────┐
│  Chaudière  │                    │    ESP      │
└──────┬──────┘                    └──────┬──────┘
       │                                  │
       │  1. Mode association activé      │
       │                                  │
       │  2. ESP envoie identification    │
       │  (Source = 0x7E)                 │
       │ <─────────────────────────────────
       │                                  │
       │  3. Chaudière répond Network ID  │
       │                                  │
       │ ─────────────────────────────────>
       │                                  │
       │  4. Échange synchronisation      │
       │     (3 trames type 0x17)         │
       │ <────────────────────────────────>
       │                                  │
       │  5. Trame handshake (0x43)       │
       │ <────────────────────────────────>
       │                                  │
```

### Notes

- L'émulation Connect permet de **conserver le satellite physique** et d'intervenir en surcharge
- Le Connect utilise des trames de 63 octets
- Fonctionnalités : températures consigne, modes ECS, programmation horaire

---

## Récupération du Network ID sans Association

Si vous connaissez déjà le Network ID (ex: lu sur un autre appareil), vous pouvez l'utiliser directement :

```cpp
uint8_t known_network_id[] = {0xNN, 0xNN, 0xNN, 0xNN};
radio.setSyncWord(known_network_id, 4);

// Sauvegarder en NVS
Preferences prefs;
prefs.begin("frisquet", false);
prefs.putBytes("network_id", known_network_id, 4);
prefs.end();
```

---

## Problèmes Connus

### Association échouée → Slot bloqué

Symptôme : La chaudière ne répond plus à la trame finale d'association.

Solutions :
1. Reset valeurs d'usine (ne supprime pas les appareils)
2. Supprimer la sonde via le menu avancé (voir guide SAV)
3. Attendre quelques heures et réessayer

### Timeout d'association

La chaudière a un timeout d'association. Si pas de réponse dans les ~30 secondes, elle quitte le mode association.

---

*Source : @mgre, @dgeppert, @0xd33d33*
