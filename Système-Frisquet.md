# Comprendre les échanges avec le système Frisquet

Cette page donne les repères utiles pour lire les journaux et le code. Pour installer une passerelle, commencez plutôt par [Installation](https://github.com/FreedomNX/OpenFrisquetVisio/wiki/Installation) et [Choisir son mode](https://github.com/FreedomNX/OpenFrisquetVisio/wiki/Choisir-son-mode).

Le protocole est documenté à partir du code et d’observations sur des installations. Un comportement rencontré sur une chaudière ne prouve pas qu’il est identique sur tous les modèles et toutes les versions.

## Qui communique avec qui ?

La chaudière échange avec une box Connect, les satellites d’ambiance et la sonde extérieure. OpenFrisquetVisio peut observer certains de ces échanges ou prendre la place d’un équipement selon les modes choisis.

| Équipement | Identifiant radio utilisé ou observé |
| --- | --- |
| Chaudière | `0x80` ou `0x84`, détecté automatiquement |
| Connect | `0x7E` |
| Satellites Z1, Z2, Z3 | `0x08`, `0x09`, `0x0A` |
| Sonde extérieure émulée par le projet | `0x20` |
| Autres sondes extérieures physiques observées | Notamment `0x25` et `0x26`, selon l’installation |

Ces identifiants ne sont ni le NetworkID sur quatre octets, ni l’identifiant d’association propre à un module.

Le Connect peut faire transiter des demandes destinées aux zones par la chaudière. Toutes les informations d’une zone ne sont donc pas contenues dans les seules trames directement échangées avec son satellite.

## La radio

Le firmware utilise **FSK à 868,96 MHz**, avec un débit de **25 kbit/s**. Malgré le nom commercial « LoRa » des cartes, les échanges Frisquet de ce projet ne sont pas du LoRaWAN.

Les Heltec pris en charge utilisent un SX1262, le TTGO LoRa32 V2.1 un SX1276. Le NetworkID est utilisé comme mot de synchronisation pour sélectionner le réseau. Les réglages complets et les différences de traitement CRC sont définis dans [FrisquetRadio](https://github.com/FreedomNX/OpenFrisquetVisio/blob/main/src/Frisquet/FrisquetRadio.cpp).

## Lire une trame

L’en-tête comporte six octets :

| Position, à partir de zéro | Champ |
| --- | --- |
| 0 | Destinataire |
| 1 | Expéditeur |
| 2 | Identifiant d’association |
| 3 | Identifiant de message |
| 4 | Champ de réception et d’accusé de réception |
| 5 | Type de message |

Le bit `0x80` du champ de réception distingue les réponses acquittées. Pour rapprocher une réponse de sa requête, il faut tenir compte de l’ensemble des identifiants et du type attendu, pas seulement des adresses des appareils.

Les mots sur deux octets sont encodés avec l’octet de poids fort en premier. Le sens de la longueur dépend de la commande ; ne supposez pas que toute longueur mémoire correspond directement au même nombre d’octets de charge utile.

| Type | Usage courant |
| --- | --- |
| `0x03` | Lecture mémoire |
| `0x10` | Écriture |
| `0x17` | Échange combinant lecture et écriture |
| `0x41` | Association |

Une réponse de refus, par exemple en `0x83`, n’est pas une mesure valide. Une trame courte peut aussi être un simple acquittement : l’absence d’un bloc de configuration complet n’en fait pas systématiquement une trame incorrecte.

## Exemple : température extérieure

La sonde émulée envoie un échange `0x17` avec une lecture en `0x9C54` et une écriture de température en **`0xA029`**. La température est représentée au dixième de degré. L’adresse d’un champ mémoire et l’identité radio de l’appareil sont deux notions distinctes.

Dans des captures de sondes physiques `0x25` ou `0x26`, on peut retrouver cette même écriture en `0xA029`. Cela ne signifie pas que le firmware émule ces deux identifiants ou écoute directement leurs températures. Voir les limites actuelles dans [Sonde extérieure](https://github.com/FreedomNX/OpenFrisquetVisio/wiki/Sonde-exterieure).

## Le rythme des échanges

Les satellites virtuels utilisent des fenêtres périodiques distinctes sur un cycle de dix minutes. La sonde extérieure virtuelle est placée en fin de cycle, à partir de **HH:M9:49**. Le planificateur utilise l’heure chaudière lorsqu’elle est connue, puis gère les possibilités d’envoi dans la fenêtre disponible.

Les changements manuels, les reprises après échec et les lectures du Connect n’ont pas tous le même calendrier. On ne peut pas déduire une règle universelle à partir d’une seule paire de trames ni appliquer automatiquement le rythme d’une sonde physique à l’émulation.

L’heure utilisée par les modules vient de la chaudière. Les horaires ne doivent pas être interprétés comme des créneaux UTC ni comme une synchronisation NTP de la passerelle.

## Où vérifier un détail ?

Les comportements des modules sont dans [src/Frisquet](https://github.com/FreedomNX/OpenFrisquetVisio/tree/main/src/Frisquet). La couche radio définit la construction et la validation des échanges ; le planificateur fixe les fenêtres d’envoi. Pour proposer une nouvelle interprétation, accompagnez-la de trames horodatées, du modèle de chaudière et du contexte : lecture, changement de consigne, association ou fonctionnement normal.

Les anciens horaires et hypothèses sur les satellites ne constituent pas des garanties générales de compatibilité. Les versions matérielles et logicielles doivent être précisées dans les retours de terrain.
