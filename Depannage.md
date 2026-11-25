# Dépannage

Commencez par relever la version affichée en bas du portail, le modèle exact de la carte et les modes enregistrés. Beaucoup de valeurs absentes s’expliquent par un mode différent de celui attendu ou par un échange radio qui n’a pas encore eu lieu.

## Je n’arrive pas à flasher la carte

Si aucun port série n’apparaît, essayez un câble USB de données et un autre port. Vérifiez le pilote USB correspondant à votre modèle. Si le port apparaît mais que la connexion échoue, consultez la procédure de démarrage en mode téléchargement de cette carte.

Dans PlatformIO, vérifiez le bon environnement, `upload_protocol = esptool`, le port USB réel et `upload_flags =` vide. Fermez les autres programmes qui utilisent le port série. Suivez le parcours [Installation](https://github.com/FreedomNX/OpenFrisquetVisio/wiki/Installation) plutôt qu’un flash du seul binaire de release à `0x0`.

## Le portail a disparu après l’enregistrement

La carte a probablement rejoint votre Wi-Fi. Cherchez son IP dans votre routeur, sur l’écran du V3 ou dans le moniteur série à 115200 bauds. L’adresse `192.168.4.1` est celle du point d’accès de configuration, pas nécessairement celle du réseau domestique.

Si les paramètres Wi-Fi sont incorrects, attendez le point d’accès de secours, après environ cinq minutes d’échec. Vérifiez aussi que votre réseau utilise la bande 2,4 GHz.

## Je suis connecté au portail, mais je n’ai pas de données chaudière

Vérifiez dans cet ordre :

1. Le mode correspond-il aux équipements réellement présents ? Une écoute Connect passive suppose une box physique active.
2. Le NetworkID est-il celui de cette installation ?
3. Le module virtuel a-t-il été réellement associé ? Récupérer le NetworkID ne suffit pas.
4. Les journaux montrent-ils des réceptions radio valides ?
5. La donnée attendue fait-elle partie des échanges reçus ? En passif, la passerelle ne déclenche pas une lecture pour la compléter.

Pour une zone physique, changer une consigne sur le satellite peut provoquer l’échange nécessaire. Les trois zones peuvent être observées ; elles ne se remplissent pas forcément toutes au même instant.

Une sonde extérieure physique n’est pas directement décodée en mode **Sonde Frisquet existante**. Consultez la [page dédiée](https://github.com/FreedomNX/OpenFrisquetVisio/wiki/Sonde-exterieure) si vous attendiez des valeurs à chaque trame de cette sonde.

## Home Assistant ne découvre rien

Vérifiez que Home Assistant et la passerelle utilisent le même broker et que la connexion MQTT réussit dans les journaux. Contrôlez les identifiants et le topic de découverte `homeassistant`.

Si l’appareil existe mais devient indisponible, observez son topic de disponibilité. S’il est en ligne mais qu’une seule entité est inconnue, cherchez plutôt la mesure ou la fonction manquante. Une fonction non gérée par votre chaudière peut rester indisponible.

## Une consigne ou un programme ne s’applique pas

Vérifiez que le mode permet le pilotage. Avec Connect actif, attendez les paramètres de zone puis consultez **Suivi de commande ZN**. La commande peut attendre une fenêtre radio ou sa confirmation.

Pour un satellite virtuel, vérifiez la température ambiante fournie, la consigne et l’association. Pour Auto, vérifiez également la semaine et l’heure chaudière. Enregistrer un programme ne sélectionne pas Auto.

## L’historique de consommation est vide ou incomplet

L’archive commence avec les relevés collectés par cette fonction. Elle ne reconstitue pas le passé. La date doit être connue et confirmée ; les lectures de la première heure après minuit sont écartées. En passif, les lectures utiles doivent aussi être captées. Voir [Consommations](https://github.com/FreedomNX/OpenFrisquetVisio/wiki/Consommations).

Un tiret signifie « donnée absente », pas zéro. En cas d’erreur de stockage ou de téléchargement CSV, consultez les journaux et réessayez ; n’effacez pas la mémoire sans avoir cherché à préserver l’archive.

## Consulter les journaux et les outils radio

Les journaux se trouvent dans **Paramètres → Système → Diagnostic**. Les outils avancés de trames radio et de mémoire demandent l’activation du mode développeur, puis un enregistrement et un redémarrage.

Les lectures et scans mémoire nécessitent un Connect actif associé ou, à défaut, un satellite Z1 virtuel associé. Un satellite Z1 physique ne peut pas servir d’identité pour ces lectures. En Connect passif, l’envoi manuel d’une trame avec l’expéditeur Connect `7E` est refusé. Le mode développeur ne rend pas les autres envois manuels inoffensifs : réservez-les à un diagnostic dont vous comprenez l’effet.

Le RSSI exprime le niveau reçu en dBm ; une valeur plus négative correspond à un signal plus faible. Une trame visible dans les traces ne signifie pas forcément qu’elle est valide et décodée. Le traitement des erreurs CRC diffère aussi entre SX1262 et SX1276.

## Demander de l’aide

Dans une [issue](https://github.com/FreedomNX/OpenFrisquetVisio/issues), indiquez :

- la carte et la version du firmware ;
- les modes Connect, satellites et sonde sélectionnés ;
- le résultat attendu et ce que vous observez ;
- un court extrait de journaux horodatés autour du problème ;
- les étapes permettant de le reproduire.

Relisez les captures avant de les publier : retirez les mots de passe et les informations personnelles. Un extrait ciblé est plus utile qu’un journal de plusieurs jours sans indication de l’incident.
