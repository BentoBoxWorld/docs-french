# Farmers Dance

**Farmers Dance** est un simple addon qui permet aux joueurs de danser près de n'importe quelle plante pour qu'elle pousse.

Créé et maintenu par [BONNe](https://github.com/BONNe).

{{ addon_description("FarmersDance", beta=True) }}

## Installation

1. Place le fichier jar de l'addon dans le dossier des addons du plugin BentoBox
2. Redémarre le serveur
3. L'addon générera un fichier config que tu peux modifier.

## Informations

L'idée principale de l'addon est de permettre une croissance plus rapide de n'importe quelle plante sur ton île.
La principale différence avec TwerkingForTrees est que cet addon devrait fonctionner sur n'importe quelle plante cultivable, y compris les cactus, les citrouilles et les champignons.

### config.yml

Une fois l'addon correctement installé, il créera un fichier config.yml. Chaque option dans ce fichier est accompagnée de commentaires. Vérifie le fichier pour plus d'infos.
Le dernier fichier config est ici : [config.yml](https://github.com/BentoBoxWorld/FarmersDance/blob/develop/src/main/resources/config.yml)

## Permissions

!!! tip
    `[gamemode]` est un préfixe qui diffère selon le mode de jeu que tu utilises.
    Le préfixe est le nom du mode de jeu en minuscules, c'est-à-dire que si tu utilises BSkyBlock, le préfixe est `bskyblock`.
    De même, si tu utilises AcidIsland, le préfixe est `acidisland`.

=== "Permissions du joueur"
    - `[gamemode].farmersdance` - Permet au joueur d'utiliser la danse pour cultiver les plantes.


??? question "Quelque chose manque-t-il ?"
    Tu trouveras la liste complète des permissions dans le fichier [addon.yml](https://github.com/BentoBoxWorld/FarmersDance/blob/develop/src/main/resources/addon.yml) de cet addon.
    Si quelque chose manque vraiment de la liste ci-dessous, dis-nous !

## FAQ

??? question "Peux-tu ajouter une fonctionnalité X ?"
    Ajoute-la à la liste [ici](https://github.com/BentoBoxWorld/FarmersDance/issues).

## Compatibilité

- [x] BentoBox 2.4.0 ou version ultérieure
- [x] Minecraft 1.21.4 – 26.4
- [x] Java 21 ou version ultérieure (Minecraft 26.x demande Java 25)

L'addon supporte tous les addons Game mode.

## Journal des modifications

??? note "Nouveautés dans v1.2.3"
    **Publié :** 12 décembre 2026

    Aucun changement de gameplay.

    - Maintenant publié pour Minecraft 1.21.5 – 26.4, et sur CurseForge et Hangar en plus de Modrinth.
    - `plugin.yml` dépend maintenant de BentoBox : Paper affiche un message clair si BentoBox est absent, et BentoBox peut déplacer le jar dans le dossier des add-ons s'il a été mis dans `plugins/` par erreur.

    [Release v1.2.3](https://github.com/BentoBoxWorld/FarmersDance/releases/tag/1.2.3)

## Traductions

{{ translations("FarmersDance") }}
