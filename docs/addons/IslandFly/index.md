# IslandFly

**IslandFly** permet aux joueurs de voler sur leur île.

Créé et maintenu par [tastybento](https://github.com/tastybento).

{{ addon_description("IslandFly") }}

## Installation

0. Installe BentoBox et exécute-le sur le serveur au moins une fois pour créer ses dossiers de données.
1. Place ce fichier jar dans le dossier des addons du plugin BentoBox.
2. Redémarre le serveur.
3. L'addon créera un dossier de données et à l'intérieur du dossier se trouvera un config.yml.
4. Arrête le serveur.
5. Modifie config.yml comme tu le souhaites.
7. Redémarre le serveur.

## Configuration

Une fois l'addon correctement installé, il créera un fichier config.yml. Chaque option dans ce fichier est accompagnée de commentaires. Vérifie le fichier pour plus d'infos.
Le dernier fichier config est ici : [config.yml](https://github.com/BentoBoxWorld/IslandFly/blob/develop/src/main/resources/config.yml)

=== "fly-timeout"
    !!! summary "Description"
        Combien de secondes l'addon attendra avant de désactiver le mode vol quand un joueur quitte son île.

=== "logout-disable-fly"
    !!! summary "Description"
        Si le mode vol devrait être désactivé quand un joueur se déconnecte.

=== "disabled-gamemode"
    !!! summary "Description"
        Cette liste stocke les modes de jeu dans lesquels l'addon islandFly ne devrait pas fonctionner. Pour désactiver l'addon, il est nécessaire d'écrire son nom sur une nouvelle ligne qui commence par -.

    !!! example "Exemple"
        ```yaml
            disabled-gamemodes:
            - BSkyBlock
        ```

=== "allow-command-outside-protection-range"
    !!! summary "Description"
        Cela permet au joueur d'utiliser la commande en dehors de la plage de protection de l'île.

## Commandes

!!! tip
    `[player_command]` et `[admin_command]` sont des commandes qui diffèrent selon le mode de jeu que tu utilises.
    Le fichier `config.yml` des modes de jeu contient des options qui te permettent de modifier ces valeurs.
    Par exemple, sur BSkyBlock, la `[player_command]` par défaut est `island`, et la `[admin_command]` par défaut est `bsbadmin`.

=== "Commandes du joueur"
    - `/[player_command] fly`: bascule le vol activé / désactivé.

## Permissions

!!! tip
    `[gamemode]` est un préfixe qui diffère selon le mode de jeu que tu utilises.
    Le préfixe est le nom du mode de jeu en minuscules, c'est-à-dire que si tu utilises BSkyBlock, le préfixe est `bskyblock`.
    De même, si tu utilises AcidIsland, le préfixe est `acidisland`.

=== "Permissions"
    - `[gamemode].island.fly` - (défaut : `true`) - Permet au joueur d'utiliser la commande '/[player_command] fly'.
    - `[gamemode].island.flyspawn` - (défaut : `op`) - Permet au joueur de voler à l'île de spawn.
    - `[gamemode].island.flybypass` - (défaut : `op`) - Permet au joueur de voler sur les îles d'autres joueurs.

## FAQ

??? question "Peux-tu ajouter une fonctionnalité X ?"
    Ajoute-la à la liste [ici](https://github.com/BentoBoxWorld/IslandFly/issues).

??? question "J'ai un bogue, où dois-je le signaler ?"
    Ajoute-le à la liste [ici](https://github.com/BentoBoxWorld/IslandFly/issues).

## Journal des modifications

??? note "Nouveautés dans v1.14.4"
    **Publié :** 12 décembre 2026

    Compatibilité : BentoBox API 1.15.4+ · Minecraft 1.21.1 – 26.4 · Java 17+ (Minecraft 26.x demande Java 25). Aucun changement de gameplay.

    - Maintenant publié pour Minecraft 26.2 – 26.4, et sur CurseForge.
    - `plugin.yml` dépend maintenant de BentoBox : Paper affiche un message clair si BentoBox est absent, et BentoBox peut déplacer le jar dans le dossier des add-ons s'il a été mis dans `plugins/` par erreur.

    [Release v1.14.4](https://github.com/BentoBoxWorld/IslandFly/releases/tag/1.14.4)

## Traductions

{{ translations("IslandFly") }}
