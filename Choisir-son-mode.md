# Choisir son mode de fonctionnement

Commencez par faire l’inventaire : avez-vous une box Frisquet Connect ? Quels satellites d’ambiance souhaitez-vous garder ? Une sonde extérieure est-elle déjà associée ? Vous pourrez ensuite régler chaque module séparément dans **Paramètres → Chaudière**.

## La box Connect

| Votre situation | Choix dans le portail | Résultat |
| --- | --- | --- |
| Vous gardez votre box Connect | **Connect physique — écoute passive** | La passerelle observe les échanges de la box ; les données arrivent au rythme de ses lectures. |
| Vous voulez remplacer la box Connect | **Connect virtuel** | La passerelle s’associe à la chaudière, lit ses informations et peut transmettre les commandes prises en charge. |
| Vous utilisez seulement les satellites ou la sonde virtuelle | **Désactivé** | Pas d’émulation ni d’écoute du Connect. Les autres modules restent configurables. |

Le Connect virtuel utilise l’identité radio de la box. Ne le faites pas fonctionner en parallèle d’une box physique active.

**Le choix Connect passif ne rend pas toute la passerelle silencieuse.** Une sonde virtuelle, un satellite virtuel ou l’écrasement de consigne d’un satellite physique peuvent encore émettre. Pour une installation en écoute seule, désactivez ces fonctions et conservez les équipements physiques.

## Les zones de chauffage

Chaque zone Z1, Z2 ou Z3 possède son propre réglage.

| Choix | Ce qu’il faut prévoir |
| --- | --- |
| **Désactivée** | La zone n’est pas utilisée par la passerelle. |
| **Satellite physique** | Gardez le satellite déjà associé. La passerelle observe ses échanges ; avec un Connect actif, les informations et commandes de la zone passent par le Connect. |
| **Satellite virtuel** | La passerelle remplace le satellite de cette zone. Il faut l’associer et lui fournir une température ambiante depuis Home Assistant ou MQTT. |

L’écoute des satellites physiques couvre les trois zones, y compris sans Connect actif. La température ambiante, la consigne et le mode dépendent des trames effectivement reçues. Une valeur peut donc manquer jusqu’au prochain échange utile.

Sans Connect actif, un satellite physique ne devient pas automatiquement pilotable : l’écrasement de consigne est une fonction distincte. Elle émet par radio et la modification n’est pas nécessairement reflétée sur l’écran du satellite d’origine.

## La sonde extérieure

| Choix | Source de température |
| --- | --- |
| **Désactivée** | Pas de sonde gérée par la passerelle. |
| **Sonde Frisquet existante** | La sonde physique reste gérée par la chaudière ou son module hydraulique. Aucune sonde n’est émulée. |
| **Sonde virtuelle** | Vous fournissez une valeur via Home Assistant ou MQTT ; la passerelle l’envoie à la chaudière. |
| **Capteur DS18B20** | La passerelle mesure la température sur son capteur filaire et l’envoie comme une sonde virtuelle. |

Le mode **Sonde Frisquet existante** n’écoute pas directement les trames des sondes `0x20`, `0x25` ou `0x26`. Une température extérieure peut toutefois être obtenue dans les données du Connect. Voir la page [Sonde extérieure](https://github.com/FreedomNX/OpenFrisquetVisio/wiki/Sonde-exterieure).

## Trois exemples pour se repérer

**Vous gardez toute l’installation et voulez la surveiller.** Choisissez Connect physique en écoute passive si une box est présente, satellites physiques pour les zones utilisées et sonde Frisquet existante si vous en avez une. Récupérez le NetworkID ; n’associez pas une nouvelle box virtuelle.

**Vous remplacez la box, mais gardez les satellites.** Choisissez Connect virtuel et satellites physiques. Associez le Connect virtuel après avoir arrêté la box d’origine.

**Vous remplacez un satellite par un capteur Home Assistant.** Activez le satellite virtuel de la bonne zone, associez-le, fournissez sa température ambiante et définissez sa consigne. Le Connect n’est pas nécessaire pour cette seule émulation.

Après avoir choisi les modes, cliquez sur **Enregistrer et redémarrer** avant de passer aux [associations](https://github.com/FreedomNX/OpenFrisquetVisio/wiki/Associations).
