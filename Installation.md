# Installer la passerelle

Pour une nouvelle carte, commencez par un téléversement USB avec PlatformIO. Il prépare aussi le démarrage et les partitions ; les mises à jour suivantes pourront se faire depuis le portail web.

## Choisir la bonne carte

| Carte | Environnement PlatformIO | Radio | DATA du DS18B20 |
| --- | --- | --- | --- |
| Heltec WiFi LoRa 32 V3 | `heltec_wifi_lora_32_V3` | SX1262 | GPIO 33 |
| Heltec WiFi LoRa 32 V4 | `heltec_wifi_lora_32_V4` | SX1262 | GPIO 33 |
| Heltec WiFi LoRa 32 V4.3 | `heltec_wifi_lora_32_V4_3` | SX1262 avec amplificateur KCT8103L | GPIO 33 |
| LilyGo / TTGO LoRa32 V2.1, version 868 MHz | `ttgo_lora32_v21` | SX1276 | GPIO 13 |

Choisissez l’environnement correspondant exactement à votre matériel. Les autres cartes LilyGo ne sont pas couvertes par ce seul nom de marque. La variante TTGO est prise en charge dans le code et la compilation ; les retours d’association sur le terrain restent à compléter.

L’écran intégré est actuellement géré sur le **Heltec V3**. Cela ne signifie pas que les écrans des autres cartes sont pris en charge.

Prévoyez un câble USB capable de transférer des données et l’antenne adaptée à la carte et à la bande 868 MHz.

## Premier flash avec PlatformIO

1. Installez PlatformIO dans VS Code, puis ouvrez le dossier du [projet](https://github.com/FreedomNX/OpenFrisquetVisio).
2. Branchez la carte en USB. Repérez son port avec `pio device list` ou depuis PlatformIO : `COM3` sous Windows, par exemple, ou un port `/dev/cu.…`, `/dev/ttyUSB…` ou `/dev/ttyACM…` selon le système.
3. Dans `platformio.ini`, repérez la section de votre environnement. Conservez ses options de carte, de compilation et de partitions. Ajoutez ou remplacez seulement les trois options ci-dessous pour utiliser l’USB.

```ini
upload_protocol = esptool
upload_port = COM3
upload_flags =
```

Remplacez `COM3` par votre port réel. La ligne `upload_flags =` doit rester vide : elle annule les options OTA héritées de la configuration commune. La configuration TTGO utilise déjà le protocole USB ; renseignez son port si nécessaire.

4. Lancez la tâche **Upload** de l’environnement choisi. Depuis un terminal PlatformIO, l’équivalent pour un V3 est :

```bash
pio run -e heltec_wifi_lora_32_V3 -t upload
```

5. Attendez la fin du téléversement et le redémarrage. Ouvrez au besoin le moniteur série à **115200 bauds**.

PlatformIO écrit le bootloader, la table de partitions, `boot_app0` et l’application. **Il n’y a pas de manipulation particulière à faire pour le multipartitionnement, ni de tâche `uploadfs` à lancer.** Les pages web sont intégrées au firmware. Le stockage local est initialisé par le firmware lorsqu’il est vierge.

Les environnements V4 et V4.3 définissent leur table de partitions 16 Mo dans le projet. Conservez cette option.

## Et les fichiers des releases ?

Les fichiers `firmware-<environnement>.bin` publiés dans les [releases](https://github.com/FreedomNX/OpenFrisquetVisio/releases) contiennent l’application. Ils conviennent à une [mise à jour OTA](https://github.com/FreedomNX/OpenFrisquetVisio/wiki/Mises-a-jour) après le premier flash.

**N’écrivez pas ce seul fichier à l’adresse `0x0` sur une carte vierge.** Ce n’est pas une image complète d’usine. Pour un premier flash avec un outil externe, il faut fournir tous les éléments et leurs bonnes adresses. La commande d’upload détaillée de PlatformIO, pour la carte et la version du framework utilisées, donne les valeurs à reprendre. Le parcours PlatformIO ci-dessus évite cette manipulation manuelle.

Un effacement complet n’est pas une étape normale d’installation ou de mise à jour. Sur une carte déjà configurée, il supprime les paramètres, les associations et les archives locales.

## Ajouter une sonde DS18B20, si vous en avez besoin

Faites le câblage carte hors tension :

| DS18B20 | Connexion |
| --- | --- |
| VDD | 3,3 V |
| GND | Masse commune |
| DATA | GPIO 33 sur Heltec ; GPIO 13 sur le TTGO pris en charge |
| Résistance de 4,7 kΩ | Entre DATA et 3,3 V |

Vérifiez le brochage de votre capteur : la couleur des fils ne suffit pas à l’identifier. Dans le portail, sélectionnez ensuite **Capteur DS18B20** pour la sonde extérieure. Brancher le capteur ne l’active pas automatiquement. Il sert ici à mesurer la température extérieure, pas l’ambiance d’une zone.

La carte est prête ? Passez à la [première configuration](https://github.com/FreedomNX/OpenFrisquetVisio/wiki/Configuration). Si aucun port USB n’apparaît ou si le flash échoue, consultez le [dépannage](https://github.com/FreedomNX/OpenFrisquetVisio/wiki/Depannage).
