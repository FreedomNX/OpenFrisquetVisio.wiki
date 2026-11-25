# Première configuration

La configuration courante se fait dans le portail web. Vous n’avez pas besoin de modifier des fichiers C++ pour renseigner le Wi-Fi, le broker MQTT ou les modules utilisés.

## Se connecter à une carte neuve

1. Alimentez la carte et connectez-vous au réseau Wi-Fi **`OpenFrisquetVisio-Setup`**.
2. Utilisez le mot de passe Wi-Fi **`frisquetconfig`**.
3. Ouvrez **http://192.168.4.1** dans votre navigateur.
4. Connectez-vous au portail avec le mot de passe **`admin`**, sans nom d’utilisateur.

Le mot de passe du point d’accès et celui du portail sont deux mots de passe différents.

## Renseigner les paramètres

Dans **Paramètres**, parcourez les quatre onglets :

| Onglet | À renseigner |
| --- | --- |
| **Wi-Fi** | Votre réseau domestique 2,4 GHz et son mot de passe. |
| **MQTT** | Adresse du broker, port, identifiants éventuels et topic de base. Le port habituel est `1883` et le topic de base proposé est `frisquet`. |
| **Chaudière** | Modes Connect, zones et sonde extérieure. Voir [Choisir son mode](https://github.com/FreedomNX/OpenFrisquetVisio/wiki/Choisir-son-mode). |
| **Système** | Mot de passe du portail, apparence et options propres à votre carte. |

Le broker MQTT est un service à installer ou à utiliser sur votre réseau, par exemple Mosquitto. Il n’est pas fourni par l’ESP32. Les adresses IP présentes dans `platformio.ini` sont des exemples de développement, pas celles de votre installation.

Cliquez sur **Enregistrer et redémarrer**. La passerelle quitte son point d’accès pour rejoindre votre réseau. Retrouvez sa nouvelle adresse IP dans les clients de votre routeur, sur l’écran du Heltec V3 ou dans le moniteur série à 115200 bauds.

Pour les boutons d’association, utilisez toujours les modes déjà enregistrés : un choix visible dans le formulaire n’est pas encore appliqué tant que la passerelle n’a pas redémarré.

## Gérer les mots de passe

Changez le mot de passe `admin` dans **Système → Accès au portail**. Il protège aussi les téléversements ArduinoOTA.

Les mots de passe Wi-Fi et MQTT enregistrés ne sont pas réaffichés. Un champ vide conserve le mot de passe actuel ; la case **Effacer le mot de passe enregistré** permet de le supprimer. Pour le portail, laisser les deux champs de nouveau mot de passe vides conserve également le mot de passe existant.

Une session du portail expire après 12 heures, au redémarrage ou après un changement de mot de passe. Les pages de paramètres et de programmation gardent les modifications non enregistrées et proposent de vous reconnecter dans un nouvel onglet.

## Si le Wi-Fi ne revient pas

Quand un réseau enregistré reste inaccessible, la passerelle ouvre son point d’accès de secours après environ **5 minutes**, puis redémarre après environ **10 minutes** d’échec. Cherchez à nouveau `OpenFrisquetVisio-Setup` pour corriger les paramètres.

Une connexion Wi-Fi ne suffit pas à obtenir des données chaudière : terminez la [récupération du NetworkID ou les associations](https://github.com/FreedomNX/OpenFrisquetVisio/wiki/Associations), puis vérifiez [MQTT et Home Assistant](https://github.com/FreedomNX/OpenFrisquetVisio/wiki/Home-Assistant).
