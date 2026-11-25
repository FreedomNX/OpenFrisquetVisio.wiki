# Utiliser une sonde extérieure

Vous pouvez conserver la sonde Frisquet existante, en émuler une à partir d’une valeur MQTT ou utiliser un capteur filaire DS18B20. Ces choix se trouvent dans **Paramètres → Chaudière → Sonde extérieure**.

## Vous avez déjà une sonde Frisquet

Choisissez **Sonde Frisquet existante**. La sonde continue à fonctionner avec la chaudière ou son module hydraulique. Il n’y a pas d’association à refaire depuis la passerelle.

Ce mode **ne décode pas directement les trames radio de la sonde extérieure**, qu’elle utilise `0x20`, `0x25` ou `0x26`. La température peut être disponible indirectement par les lectures du Connect actif ou les échanges observés du Connect physique.

Si ce choix a été perdu après une ancienne mise à jour, sélectionnez-le et enregistrez à nouveau. Le firmware ne peut pas déduire automatiquement cette préférence d’une ancienne configuration qui ne la conservait pas.

## Vous fournissez la température depuis Home Assistant ou MQTT

1. Choisissez **Sonde virtuelle**, enregistrez et attendez le redémarrage.
2. Faites l’[association de la sonde](https://github.com/FreedomNX/OpenFrisquetVisio/wiki/Associations) avec la chaudière.
3. Renseignez l’entité numérique **Température extérieure** dans Home Assistant, ou publiez par exemple `7.7` sur :

```text
frisquet/sondeExterieure/temperatureExterieure/set
```

Adaptez `frisquet` si votre topic de base est différent. Une automatisation doit envoyer une valeur numérique valide, pas le texte `unknown` ou `unavailable`.

## Vous utilisez un DS18B20

Suivez le [câblage de la page Installation](https://github.com/FreedomNX/OpenFrisquetVisio/wiki/Installation), puis choisissez **Capteur DS18B20**, enregistrez et associez la sonde. La présence physique du capteur ne suffit pas à activer ce mode.

Le capteur est lu pour alimenter l’émulation extérieure. Il ne fournit pas la température ambiante des satellites virtuels.

## Quand la température est-elle envoyée ?

L’émulation actuelle utilise l’identifiant **`0x20`**. Avec l’heure chaudière connue, son créneau revient toutes les dix minutes, à partir de **HH:M9:49** : par exemple `10:09:49`, `10:19:49`, `10:29:49`.

Le planificateur dispose d’une courte fenêtre jusqu’à la seconde `58` pour lancer l’opération. L’instant exact reçu peut varier avec l’occupation radio ; ce n’est pas une promesse d’émission à la milliseconde près. Avant synchronisation de l’heure chaudière, le planificateur s’appuie sur le temps écoulé depuis le démarrage.

La température est arrondie au dixième et limitée entre **−30 et 80 °C**. Sans association ou sans température connue, aucun envoi de température n’est effectué.

Les identifiants physiques `0x25` et `0x26` observés sur certaines installations ne sont pas des identifiants alternatifs sélectionnables pour la sonde virtuelle actuelle.
