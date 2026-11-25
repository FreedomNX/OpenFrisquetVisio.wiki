# Compiler et contribuer

Le [dépôt principal](https://github.com/FreedomNX/OpenFrisquetVisio) contient le firmware, les ressources du portail et les outils de validation. Le wiki possède son propre dépôt Git : une correction du wiki ne déclenche pas de release du firmware.

## Compiler pour sa carte

Ouvrez le projet avec PlatformIO et choisissez l’environnement de votre carte. Par exemple :

```bash
pio run -e heltec_wifi_lora_32_V3
```

Les autres environnements sont `heltec_wifi_lora_32_V4`, `heltec_wifi_lora_32_V4_3` et `ttgo_lora32_v21`. Le résultat de compilation principal est `.pio/build/<environnement>/firmware.bin`.

Pour téléverser, distinguez bien USB et OTA : suivez [Installation](https://github.com/FreedomNX/OpenFrisquetVisio/wiki/Installation) pour une carte neuve et [Mises à jour](https://github.com/FreedomNX/OpenFrisquetVisio/wiki/Mises-a-jour) pour une carte déjà préparée.

Les fichiers du portail sont dans `web/`. Le script `tools/generate_web_assets.py` les intègre au firmware pendant la compilation, avec la version affichée en pied de page. Il n’y a pas de déploiement séparé des pages par `uploadfs`.

## Vérifier un changement

Le [README, section Développement et tests](https://github.com/FreedomNX/OpenFrisquetVisio#développement-et-tests) donne les commandes de validation maintenues avec le code. Choisissez les contrôles correspondant au changement et vérifiez les environnements matériels concernés.

Une compilation réussie ne remplace pas un essai d’association ou de réception sur une installation réelle. Dans une contribution, précisez ce qui a été compilé, testé automatiquement et essayé sur le matériel.

## Versions et changelog

Une modification validée sur `main` lance la chaîne de publication automatique du firmware. Les vérifications d’une pull request ou de `develop` ne publient pas à elles seules une version destinée aux utilisateurs.

Documentez les changements utilisateur dans **À venir** du [CHANGELOG.md](https://github.com/FreedomNX/OpenFrisquetVisio/blob/main/CHANGELOG.md). Les notes de la release et l’archive du changelog attachée à celle-ci permettent de retrouver l’historique publié. La section À venir du dépôt n’est pas, à elle seule, une preuve qu’un changement est encore absent du dernier binaire : vérifiez la release et son commit source.

Une pull request en brouillon ne fait pas partie du firmware publié tant qu’elle n’est pas fusionnée puis intégrée à une release.

## Maintenir ce wiki

Le wiki se clone séparément :

```bash
git clone https://github.com/FreedomNX/OpenFrisquetVisio.wiki.git
```

Conservez les adresses des pages existantes quand vous réorganisez le contenu et mettez à jour `_Sidebar.md` pour les nouvelles pages. Vérifiez les intitulés du portail et les commandes dans le code ; indiquez les limites connues plutôt que de présenter une observation isolée comme une règle générale.

Pour une évolution utilisateur, expliquez d’abord ce qu’elle permet et comment l’utiliser. Les registres et les détails de trames ont leur place dans [Système Frisquet](https://github.com/FreedomNX/OpenFrisquetVisio/wiki/Système-Frisquet).
