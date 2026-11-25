# Programmer le chauffage

La page **Programmation** du portail permet de préparer la semaine pour chaque zone. Elle est accessible depuis le tableau de bord et à l’adresse `/programming` de la passerelle.

## Peut-on modifier toutes les zones ?

| Configuration | Modification du programme |
| --- | --- |
| Satellite virtuel | Oui ; le programme est enregistré sur la passerelle. |
| Connect virtuel actif, associé, avec paramètres de zone reçus | Oui ; le programme est transmis à l’installation. |
| Connect physique en écoute passive | Lecture seule. |
| Satellite physique sans Connect actif | Lecture seule. |

Avec le Connect actif, la passerelle doit connaître les paramètres nécessaires de la zone avant d’envoyer sa configuration. Si les contrôles restent indisponibles, vérifiez l’association et provoquez un échange depuis le satellite physique.

## Préparer la semaine

1. Sélectionnez la zone.
2. Répartissez **Confort** et **Réduit** sur les sept journées. Chaque case représente **30 minutes**.
3. Utilisez les fonctions de copie pour les journées identiques, les jours ouvrés ou le week-end.
4. Enregistrez le programme.
5. Choisissez **Auto** si vous voulez que le chauffage suive cette semaine.

Par exemple, vous pouvez définir Confort de 7 h à 9 h et de 17 h à 22 h, avec Réduit le reste de la journée. Les températures Confort et Réduit se règlent séparément : le programme choisit un régime, pas une température différente pour chaque case.

**Enregistrer la semaine ne change pas à lui seul le mode de chauffage.** Si la zone reste en Confort permanent, elle ne basculera pas en Réduit à l’heure prévue.

## Dérogations et heure chaudière

Une dérogation permet de demander temporairement Confort ou Réduit sans redessiner la semaine.

Pour un satellite virtuel, elle se termine au prochain changement de régime du programme. Si le programme ne contient aucun changement permettant de déterminer une fin, la dérogation est refusée. Revenir à Auto ou modifier le programme annule la dérogation locale. Avec un Connect actif, la gestion est confiée à l’installation Frisquet.

La programmation des satellites virtuels utilise l’heure reçue de la chaudière. Sans programme connu ou sans heure synchronisée, Auto ne dispose pas des informations nécessaires pour fonctionner normalement.

Avec le Connect actif, une sauvegarde peut attendre une fenêtre radio. Suivez la commande sur la carte de zone ; une valeur affichée ne signifie pas toujours que l’installation a déjà confirmé son application.
