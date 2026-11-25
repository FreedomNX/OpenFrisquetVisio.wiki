# Utiliser Home Assistant et MQTT

OpenFrisquetVisio publie les états et la découverte automatique via MQTT. Home Assistant et la passerelle doivent se connecter au **même broker**.

## Faire apparaître l’appareil

1. Configurez votre broker et l’intégration MQTT de Home Assistant.
2. Dans le portail de la passerelle, renseignez l’adresse du broker et ses identifiants, puis enregistrez.
3. Dans Home Assistant, ouvrez les appareils de l’intégration MQTT et recherchez OpenFrisquetVisio.
4. Vérifiez les entités des zones et modules activés.

Les annonces de découverte utilisent le préfixe `homeassistant`. Les exemples de commandes ci-dessous supposent que le topic de base est resté **`frisquet`** ; adaptez-le si vous l’avez changé.

## Quelles entités attendre ?

Les capteurs disponibles dépendent de la chaudière et des modes : températures, pression, activité, anomalie, consommations, modes ECS et informations des zones. Une entité découverte peut rester inconnue tant que la donnée correspondante n’a pas été reçue.

Pour les zones, le thermostat **Thermostat ZN** regroupe les réglages de chauffage. **Mode actif ZN** et **Régime actif ZN** permettent de suivre le fonctionnement. Le sélecteur **Mode Chauffage ZN** reste également disponible selon la configuration.

| Mode choisi | Comportement |
| --- | --- |
| **Auto** | Suit le programme hebdomadaire Confort/Réduit. |
| **Dérogation Confort** ou **Dérogation Réduit** | Change temporairement de régime dans le fonctionnement Auto. |
| **Confort**, **Réduit** ou **Hors Gel** | Applique le régime permanent choisi. |
| **Boost** | Applique le supplément de consigne configuré, dans la limite prévue par le firmware. |

Home Assistant affiche Auto et ses dérogations en mode HVAC `auto`, les régimes permanents et Boost en `heat`. **Hors Gel conserve une protection ; il ne correspond pas à un arrêt.**

## Une commande peut attendre sa confirmation

Avec le Connect actif, le moment d’envoi dépend des échanges avec les satellites. L’état affiché peut donc conserver la dernière valeur confirmée pendant qu’une modification attend son tour.

Consultez **Suivi de commande ZN**. Le bouton **Réessayer la commande ZN** devient utilisable lorsqu’une commande non confirmée peut être relancée. Évitez d’envoyer plusieurs réglages contradictoires pour faire réagir l’affichage.

Les associations se font dans le portail, pas dans Home Assistant.

## Publier directement une commande MQTT

Le contenu est un texte simple, sans objet JSON autour de la valeur.

| Usage | Topic | Exemple de contenu |
| --- | --- | --- |
| Température d’ambiance d’un satellite virtuel | `frisquet/z1/temperatureAmbiante/set` | `20.5` |
| Consigne de la zone 1 | `frisquet/z1/temperatureConsigne/set` | `21` |
| Mode de la zone 1 | `frisquet/z1/mode/set` | `Confort` |
| Température de la sonde extérieure virtuelle | `frisquet/sondeExterieure/temperatureExterieure/set` | `7.7` |
| Mode ECS, avec Connect actif | `frisquet/chaudiere/modeECS/set` | `Eco` |

Pour les zones 2 et 3, remplacez `z1` par `z2` ou `z3`. Utilisez un point pour les nombres décimaux. Une commande n’est applicable que si le mode du module l’autorise. Pour un essai manuel, publiez sans rétention afin de ne pas rejouer une ancienne commande à une reconnexion.

Si une automatisation fournit une température, filtrez les états `unknown` et `unavailable` à sa source et envoyez seulement des nombres valides. Vérifiez aussi qu’elle continue à alimenter régulièrement la passerelle.

## Disponibilité de la passerelle

Le topic `frisquet/openFrisquetVisio/availability` contient `online` lorsque la passerelle est connectée au broker. Le broker publie son dernier testament `offline` quand il constate sa déconnexion, y compris après une coupure brutale. La détection peut prendre de l’ordre d’une minute et demie, selon la fermeture de la connexion.

Cet état indique la connexion MQTT de la passerelle. Il ne garantit pas que chaque mesure radio est récente. Certaines entités possèdent aussi leur propre condition de disponibilité : une fonction non gérée par la chaudière peut rester indisponible alors que l’ESP32 est en ligne.

Pour le tableau de bord Énergie, consultez les précautions sur les compteurs dans [Consommations](https://github.com/FreedomNX/OpenFrisquetVisio/wiki/Consommations).
