# Compréhension du système Frisquet

Cette page regroupe les informations connues sur le fonctionnement du système Frisquet d'origine.

## Observations connues

- Le satellite d'ambiance **envoie sa consigne toutes les 10 minutes**.
- **Chaque nuit à 4h**, la chaudière envoie une trame de **synchronisation**.
- Le satellite **non-Connect** n'écoute que lorsqu'il envoie une trame.
- Le satellite **Connect** écoute périodiquement pour limiter l'usage des piles (hypothèse : environ **1 fois par minute**).
- Compatibilité Connect : un satellite est **compatible** si la version est **>= 14.05.00** (indiquée dans le compartiment à piles).

## Configuration radio (SX1262)

Cette section décrit la configuration radio utilisée par le module.

### Matériel

- Module **SX1262** obligatoire (Heltec ESP32 WiFi LoRa 32 V3).

### Configuration radio (actuelle)

Le module est configuré en **FSK** avec les paramètres suivants :

- **Mode** : FSK (`beginFSK`)
- **Fréquence** : 868.96 MHz
- **Bitrate** : 25.0 kbps
- **Frequency Deviation** : 50.0 kHz
- **RX Bandwidth** : 250.0 kHz
- **Preamble Length** : 4

### NetworkID / Sync word

- **NetworkID** : identifiant radio au format `AA:BB:CC:DD`.
- Utilisé comme **sync word** via `setSyncWord(...)` pour isoler le réseau.

### CRC / autres options

- Le CRC, le whitening et d'autres options FSK ne sont pas explicitement configurés ici
  (valeurs par défaut de la lib).

### Modes de réception / émission

- Le module écoute en continu les trames de la chaudière.
- En **mode Connect actif**, le module envoie des requêtes (`READ`, `INIT`) et traite les réponses.
- En **mode Connect passif**, le module n'émet pas et se contente d'écouter les réponses de la chaudière.

### Trames principales (résumé)

- **READ (0x03)** : lecture mémoire chaudière.
- **INIT (0x17)** : envoi de paramètres / consignes.
- **ASSOCIATION (0x41)** : association d'un module (Connect, Sonde, Satellite).

### Format des trames radio

#### Header (composition)

Le header est commun aux trames et contient :

- `idDestinataire`
- `idExpediteur`
- `idAssociation`
- `idMessage` (identifiant du message, s'incrémente à chaque envoi)
- `idReception` (destination finale; bit 0x80 = accusé de réception)
- `type`

#### Header (octets)

Tableau (6 octets) :

| Byte | Champ          | Taille | Exemple |
|------|----------------|--------|---------|
| 0    | idDestinataire | 1      | 0x80    |
| 1    | idExpediteur   | 1      | 0x7E    |
| 2    | idAssociation  | 1      | 0xAA    |
| 3    | idMessage      | 1      | 0x03    |
| 4    | idReception    | 1      | 0x01    |
| 5    | type           | 1      | 0x03    |

Note : `idReception` peut indiquer la destination finale. Exemple : le Connect envoie une trame à la chaudière avec `idReception = ID_ZONE_1` pour qu'elle soit routée vers le satellite Z1. Le satellite répond à la chaudière, qui renvoie ensuite au Connect (effet "hub"/routage par la chaudière).

#### Encodage des mots (fword)

Les champs "fword" (2 octets) sont en big-endian :

| Byte | Description |
|------|-------------|
| 0    | MSB         |
| 1    | LSB         |

Exemple : 0x7A18 -> `0x7A 0x18`.

#### Types de trames

- **0x03** : lecture (READ)
- **0x10** : écriture
- **0x17** : lecture + écriture (INIT)
- **0x41** : association

#### Trame READ (0x03) - requête

Structure : `header (6) + adresseMemoire (2) + tailleMemoire (2)`

| Byte | Champ              | Taille | Exemple |
|------|--------------------|--------|---------|
| 0-5  | Header             | 6      | 80 7E AA 03 01 03 |
| 6    | adresseMemoire MSB | 1      | 0x7A    |
| 7    | adresseMemoire LSB | 1      | 0x18    |
| 8    | tailleMemoire MSB  | 1      | 0x00    |
| 9    | tailleMemoire LSB  | 1      | 0x1C    |

Exemple complet (lecture 0x7A18, taille 0x001C) :
`80 7E AA 03 01 03 7A 18 00 1C`

#### Trame READ (0x03) - réponse

Structure : `header (6) + longueur (1) + donnees (N)`

| Byte | Champ       | Taille | Exemple |
|------|-------------|--------|---------|
| 0-5  | Header      | 6      | 7E 80 AA 03 81 03 |
| 6    | Longueur    | 1      | 0x02    |
| 7..  | Données     | N      | 0x12 0x34 |

Exemple (2 octets de données) :
`7E 80 AA 03 81 03 02 12 34`

#### Trame INIT (0x17) - lecture + écriture

Structure : `header (6) + adrLect (2) + lenLect (2) + adrEcr (2) + lenEcr (2) + lenData (1) + data (N)`

| Byte | Champ               | Taille | Exemple |
|------|---------------------|--------|---------|
| 0-5  | Header              | 6      | 80 7E AA 10 01 17 |
| 6-7  | adrLect (MSB/LSB)   | 2      | 0x79 0xE0 |
| 8-9  | lenLect (MSB/LSB)   | 2      | 0x00 0x1C |
| 10-11| adrEcr (MSB/LSB)    | 2      | 0xA0 0x2F |
| 12-13| lenEcr (MSB/LSB)    | 2      | 0x00 0x04 |
| 14   | lenData             | 1      | 0x04    |
| 15.. | data                | N      | 0x00 0x00 0x00 0x00 |

#### Trame écriture (0x10)

Structure : `header (6) + adrEcr (2) + lenEcr (2) + lenData (1) + data (N)`  

| Byte | Champ               | Taille | Exemple |
|------|---------------------|--------|---------|
| 0-5  | Header              | 6      | 80 7E AA 05 01 10 |
| 6-7  | adrEcr (MSB/LSB)    | 2      | 0xA0 0x2F |
| 8-9  | lenEcr (MSB/LSB)    | 2      | 0x00 0x04 |
| 10   | lenData             | 1      | 0x04    |
| 11.. | data                | N      | 0x00 0x00 0x00 0x00 |

#### Trame d'association (0x41)

Structure : `header (6) + lenData (1) + networkID (4)`  

| Byte | Champ       | Taille | Exemple |
|------|-------------|--------|---------|
| 0-5  | Header      | 6      | 7E 80 00 01 01 41 |
| 6    | lenData     | 1      | 0x04    |
| 7-10 | NetworkID   | 4      | 0xAA 0xBB 0xCC 0xDD |

### Outils de diagnostic

- Page **Trames radio** dans le portail pour visualiser et envoyer des trames.
- Logs niveau **RADIO** pour observer les échanges.

### Remarques

- Le NetworkID doit correspondre à celui de la chaudière pour communiquer.
- Si le module n'est pas associé, certaines requêtes sont ignorées.

## Notes

- Ces informations sont basées sur des observations terrain.
- Elles pourront évoluer avec de nouvelles captures de trames.
