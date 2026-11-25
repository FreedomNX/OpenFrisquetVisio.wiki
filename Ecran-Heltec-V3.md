# Utiliser l’écran du Heltec V3

L’écran intégré du Heltec V3 permet de vérifier l’état de la passerelle sans ouvrir le portail. Cette fonction n’est pas actuellement étendue aux écrans des autres cartes.

Les pages présentent l’accueil, les zones utilisées, la chaudière et le réseau. Vous pouvez notamment y retrouver l’adresse IP et l’ancienneté de la dernière réception radio valide. Une valeur inconnue s’affiche sous forme de tirets.

## Les boutons

| Geste sur PRG | Action |
| --- | --- |
| Appui lorsque l’écran est éteint | Réveiller l’écran. |
| Appui court | Passer à la page suivante. |
| Double appui | Revenir à l’accueil. |
| Appui long, environ deux secondes | Activer ou arrêter le défilement automatique. |

Le bouton **RST** redémarre la carte. Les boutons de l’écran ne modifient pas la consigne de chauffage.

L’appui court attend brièvement pour laisser la possibilité d’un double appui. Une opération radio peut également retarder sa prise en compte.

## Les réglages

Dans **Paramètres → Système → Écran Heltec V3**, vous pouvez activer l’écran, régler sa luminosité, retourner l’affichage de 180°, choisir la veille et le défilement automatique. Enregistrez et attendez le redémarrage pour appliquer ces paramètres.

Le défilement automatique change de page toutes les huit secondes. Son activation par le bouton reste temporaire ; pour la conserver au redémarrage, utilisez les paramètres.

Une durée de veille de `0` garde l’écran allumé. L’extinction de l’écran ne coupe ni le Wi-Fi, ni MQTT, ni la radio.

L’âge d’une réception radio ne renseigne pas à lui seul sur la fraîcheur de toutes les mesures. Si une donnée semble ancienne, vérifiez aussi le mode et les échanges correspondants dans le portail.
