# Mettre à jour le firmware

Après le premier flash USB, le plus simple est d’utiliser le portail. Consultez d’abord les notes de la [release](https://github.com/FreedomNX/OpenFrisquetVisio/releases) et choisissez le fichier correspondant à votre carte.

## Depuis le portail

1. Téléchargez `firmware-<environnement>.bin` dans la release souhaitée. Par exemple, un Heltec V3 utilise `firmware-heltec_wifi_lora_32_V3.bin`.
2. Ouvrez **Paramètres → Système → Mise à jour du firmware**.
3. Sélectionnez le fichier et lancez le téléversement.
4. Laissez la carte alimentée jusqu’à la fin et au redémarrage.
5. Reconnectez-vous au portail et vérifiez la version affichée en bas de page.

Une mise à jour normale conserve les paramètres, associations et archives locales. Le redémarrage ferme la session du portail : devoir se reconnecter est normal.

## Comprendre la limite de l’OTA

L’OTA remplace **l’application**. Elle suppose qu’un premier flash USB a installé le bootloader et une table de partitions compatible.

Elle ne change pas la table de partitions. Si une version nécessite un nouveau partitionnement, repassez par [l’USB avec PlatformIO](https://github.com/FreedomNX/OpenFrisquetVisio/wiki/Installation) et suivez les notes de migration. Exportez les archives avant une opération susceptible de toucher au stockage.

N’utilisez pas un binaire prévu pour une autre carte, même si son nom est proche. Les environnements V4 et V4.3 ont notamment des réglages radio différents.

## Depuis un terminal, avec ArduinoOTA

ArduinoOTA utilise le port `3232` et le mot de passe du portail. Pour un téléversement manuel, téléchargez le script officiel [espota.py](https://github.com/espressif/arduino-esp32/blob/master/tools/espota.py) avec **Download raw file**. Une version récente permet la saisie du mot de passe :

```bash
python3 /chemin/vers/espota.py -i 192.168.1.50 -f firmware-heltec_wifi_lora_32_V3.bin
```

Remplacez le chemin, l’IP et le nom du fichier. Les anciennes versions du script embarquées par PlatformIO ne proposent pas forcément cette saisie ; utilisez alors le portail ou le script récent.

Si vous utilisez `pio run -t upload`, vérifiez le protocole et l’adresse dans votre configuration : le projet contient une adresse de développement, qui ne correspond pas automatiquement à la vôtre.

## Si la mise à jour ne passe pas

Vérifiez l’adresse IP, la connexion Wi-Fi, le mot de passe et le fichier choisi. Pour une carte inaccessible ou qui ne démarre plus, reprenez le téléversement USB. N’effacez pas toute la flash comme premier réflexe.

Les changements de version se trouvent dans les notes des releases et le [changelog](https://github.com/FreedomNX/OpenFrisquetVisio/blob/main/CHANGELOG.md). Une modification de ce wiki ne compile ni ne publie de nouveau firmware.
