# Suivre les consommations

Le portail présente les données de consommation remontées par la chaudière. Leur présence dépend du modèle et des échanges disponibles : en Connect actif, la passerelle effectue ses lectures ; en passif, elle dépend des lectures de la box physique qu’elle parvient à observer.

## Trois vues, trois usages

| Données | Utilisation |
| --- | --- |
| Compteurs annuels chauffage et ECS | Suivre les totaux d’énergie, notamment dans Home Assistant. |
| Données mensuelles de l’année courante et précédente | Consulter les répartitions fournies par la chaudière. |
| Archive quotidienne locale | Retrouver les jours collectés par la passerelle, mois par mois, sur une période allant jusqu’à dix ans. |

Ces données proviennent des estimations de la chaudière. Elles ne remplacent pas un relevé du compteur de gaz.

## Comprendre l’archive quotidienne

Le volet **Consommation quotidienne** se remplit à partir de l’installation de cette fonction. Il ne récupère pas les journées anciennes ni celles qui ont été manquées pendant un arrêt de la passerelle.

Les dates sont déduites de l’heure chaudière. Les lectures sans heure connue ou pendant la première heure après minuit ne sont pas archivées. La première date et les sauts d’horloge doivent être corroborés par deux lectures espacées d’au moins 30 minutes. Il est donc normal que l’historique ne se remplisse pas immédiatement après le premier démarrage.

Un **tiret** indique une donnée absente. **Zéro** est une mesure valide. Si une seule catégorie est connue pour une journée, l’autre reste vide : la passerelle ne la remplace pas par zéro.

Vérifiez l’heure de la chaudière si les dates paraissent décalées. Une heure durablement fausse peut produire des dates erronées malgré les contrôles.

## Conservation et export

Les relevés sont enregistrés dans la mémoire flash de l’ESP32, dans LittleFS. Ils restent consultables quand Home Assistant est arrêté. Les archives sont séparées par NetworkID et identifiant chaudière ; changer d’installation ne fusionne pas les historiques.

Les écritures sont différées pour laisser la priorité aux échanges radio. Une coupure avant l’écriture peut perdre les derniers relevés encore en mémoire.

Le téléchargement **CSV** exporte les données conservées sur la même période, pas seulement le mois affiché. Le fichier utilise UTF-8 et le point-virgule comme séparateur, avec une date et deux colonnes d’énergie, chauffage et eau chaude. Les cellules vides restent distinctes des zéros.

Une mise à jour normale de l’application conserve l’archive. Un effacement complet ou une modification du partitionnement peut la supprimer : exportez les données avant une telle opération. Ne lancez pas `uploadfs` pour installer ou mettre à jour le portail.

Si le stockage présente une erreur, son contenu non vierge n’est pas automatiquement formaté. Consultez les journaux plutôt que d’effacer immédiatement la carte.

## Dans Home Assistant

Pour le tableau de bord Énergie, utilisez les compteurs annuels en kWh publiés avec la classe `total_increasing`. N’additionnez pas les séries quotidiennes et annuelles qui décrivent la même consommation.

L’archive locale du portail n’est pas réinjectée dans l’historique de Home Assistant. Les deux historiques sont indépendants : une coupure de Home Assistant peut laisser des trous dans son historique même si la passerelle a continué à collecter ses relevés.
