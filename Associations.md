# Associer les modules et récupérer le NetworkID

Toutes ces opérations se font dans **Paramètres → Chaudière** du portail. Les associations ne se lancent plus depuis Home Assistant.

Avant de commencer, sélectionnez vos modes, cliquez sur **Enregistrer et redémarrer**, puis revenez sur le portail à l’adresse IP de la passerelle.

## Comprendre les identifiants

Le **NetworkID** est l’identifiant radio de votre installation, sur quatre octets, par exemple `AA:BB:CC:DD`. Il permet d’écouter le bon réseau. Il ne remplace pas l’association d’un appareil virtuel.

L’**identifiant chaudière**, généralement `0x80` ou `0x84`, est détecté et mémorisé automatiquement. Vous n’avez pas à modifier une constante ni à recompiler pour le choisir.

Un **identifiant d’association** est attribué à chaque module associé. Récupérer uniquement le NetworkID n’en crée pas un pour le Connect ou le satellite virtuel.

## Garder les équipements existants : récupérer le NetworkID

Si vous connaissez déjà le NetworkID, renseignez-le et enregistrez. Sinon :

1. Sur la chaudière, ouvrez une association Connect, son remplacement, ou **Remplacer Satellite Z1**, selon les menus disponibles.
2. Dans le portail, cliquez sur **Récupérer**, à côté du NetworkID.
3. Attendez que le NetworkID soit affiché.
4. **Annulez l’opération sur la chaudière.** Ne terminez pas le remplacement de votre appareil existant.

La passerelle écoute l’annonce sans confirmer d’association. Ce parcours convient au Connect passif et aux satellites physiques conservés. Il n’est pas nécessaire de réassocier ces équipements.

## Remplacer une box Connect

1. Vérifiez que **Connect virtuel** est enregistré et que la box physique n’est plus active.
2. Sur la chaudière, lancez l’association Frisquet Connect, généralement dans **Partenaire → Ajouter**. Les intitulés dépendent du modèle.
3. Quand la chaudière attend le nouvel appareil, cliquez sur **Associer le Connect** dans le portail.
4. Attendez le résultat, puis l’arrivée des premières données.

Si les paramètres d’une zone restent inconnus, modifier une consigne sur son satellite physique peut provoquer l’échange attendu.

Pour conserver une box existante, choisissez plutôt **Connect physique — écoute passive** et récupérez le NetworkID. N’associez pas un second Connect.

## Remplacer un satellite d’ambiance

1. Enregistrez **Satellite virtuel** pour la zone concernée.
2. Sur la chaudière, lancez l’association ou le remplacement du satellite de cette même zone.
3. Cliquez sur **Associer Z1**, **Associer Z2** ou **Associer Z3** dans le portail.
4. Après association, fournissez la température ambiante et définissez une consigne.

La température se renseigne dans **Température ambiante ZN** de Home Assistant ou par MQTT sur `frisquet/zN/temperatureAmbiante/set`, avec une valeur telle que `20.5`. Remplacez `N` par le numéro de zone. La plage acceptée va de 0 à 50 °C.

Le satellite virtuel ne possède pas de mesure d’ambiance intégrée. Le mode Auto demande aussi un programme connu et une heure chaudière synchronisée.

## Associer une sonde extérieure virtuelle

1. Enregistrez **Sonde virtuelle** ou **Capteur DS18B20**.
2. Lancez l’association de la sonde extérieure sur la chaudière.
3. Cliquez sur **Associer la sonde** dans le portail.
4. Vérifiez qu’une température est disponible. En mode MQTT, vous devez la fournir vous-même.

Cette association concerne la sonde émulée en `0x20`. Le choix **Sonde Frisquet existante** conserve votre sonde et ne demande pas cette procédure.

Si une association échoue, quittez la procédure sur la chaudière, vérifiez le mode enregistré et recommencez. Un NetworkID affiché ne prouve pas à lui seul que le module virtuel est associé. La page [Dépannage](https://github.com/FreedomNX/OpenFrisquetVisio/wiki/Depannage) rassemble les vérifications utiles.
