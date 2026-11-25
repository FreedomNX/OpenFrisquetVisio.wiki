# Bienvenue sur le wiki OpenFrisquetVisio

OpenFrisquetVisio relie une installation Frisquet à votre réseau local. Un ESP32 échange avec la chaudière par radio, affiche les informations dans son portail web et les transmet à Home Assistant par MQTT.

Vous pouvez garder vos équipements Frisquet, remplacer une box Connect, émuler un satellite d’ambiance ou fournir une température extérieure. Le bon réglage dépend surtout de ce que vous avez déjà installé.

## Par où commencer ?

1. [Choisissez les modules à conserver ou à remplacer](https://github.com/FreedomNX/OpenFrisquetVisio/wiki/Choisir-son-mode).
2. [Préparez la carte et faites le premier flash USB](https://github.com/FreedomNX/OpenFrisquetVisio/wiki/Installation).
3. [Connectez la passerelle au Wi-Fi et à MQTT](https://github.com/FreedomNX/OpenFrisquetVisio/wiki/Configuration).
4. [Récupérez le NetworkID ou associez les modules virtuels](https://github.com/FreedomNX/OpenFrisquetVisio/wiki/Associations).
5. [Retrouvez vos équipements dans Home Assistant](https://github.com/FreedomNX/OpenFrisquetVisio/wiki/Home-Assistant).

Si la passerelle fonctionne déjà, passez directement à la [programmation du chauffage](https://github.com/FreedomNX/OpenFrisquetVisio/wiki/Programmation), à la [sonde extérieure](https://github.com/FreedomNX/OpenFrisquetVisio/wiki/Sonde-exterieure) ou au [suivi des consommations](https://github.com/FreedomNX/OpenFrisquetVisio/wiki/Consommations).

## Ce que vous pourrez consulter

Selon votre chaudière et les modes activés, le portail et Home Assistant affichent les températures, les consignes des trois zones, les modes de chauffage, l’eau chaude sanitaire, la pression, l’activité de la chaudière et les consommations. Les commandes disponibles dépendent elles aussi des modules choisis.

Une information inconnue ne signifie pas forcément une panne : en écoute passive, il faut attendre que l’équipement d’origine échange cette information. Toutes les chaudières n’exposent pas les mêmes mesures.

## Pour la suite

| Votre besoin | La page à ouvrir |
| --- | --- |
| Comprendre actif, passif, physique et virtuel | [Choisir son mode](https://github.com/FreedomNX/OpenFrisquetVisio/wiki/Choisir-son-mode) |
| Installer une nouvelle version | [Mises à jour](https://github.com/FreedomNX/OpenFrisquetVisio/wiki/Mises-a-jour) |
| Utiliser le bouton et l’écran du Heltec V3 | [Écran Heltec V3](https://github.com/FreedomNX/OpenFrisquetVisio/wiki/Ecran-Heltec-V3) |
| Trouver pourquoi une mesure ou une commande manque | [Dépannage](https://github.com/FreedomNX/OpenFrisquetVisio/wiki/Depannage) |
| Comprendre les échanges radio | [Système Frisquet](https://github.com/FreedomNX/OpenFrisquetVisio/wiki/Système-Frisquet) |
| Compiler et contribuer au projet | [Développement](https://github.com/FreedomNX/OpenFrisquetVisio/wiki/Developpement) |

OpenFrisquetVisio est un projet indépendant, sans affiliation avec Frisquet. Les observations du protocole radio évoluent avec les retours d’utilisation.
