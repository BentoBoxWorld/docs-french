# CheckMeOut

Ceci est un addon de soumission d'île. Cet addon permet aux joueurs de soumettre leur île pour examen par les administrateurs. De cette façon, les administrateurs peuvent mettre en place des défis ou des compétitions à l'échelle du site que les joueurs peuvent faire, puis soumettre leur île pour examen. Les administrateurs reçoivent une interface graphique qui répertorie les soumissions et ils peuvent se téléporter aux îles à partir de là. Une fois qu'une île est examinée par les administrateurs, elle peut être supprimée, ou lorsque toute l'activité est terminée, toutes les soumissions peuvent être effacées.

Créé et maintenu par [tastybento](https://github.com/tastybento).

{{ addon_description("CheckMeOut") }}


## Installation

0. Installe BentoBox et lance-le sur le serveur au moins une fois pour créer ses dossiers de données.
1. Place ce fichier jar dans le dossier des addons du plugin BentoBox.
2. Redémarre le serveur.
3. L'addon créera un dossier de données et à l'intérieur du dossier se trouvera un config.yml.
4. Arrête le serveur.
5. Modifie config.yml comme tu le souhaites.
7. Redémarre le serveur.

## Configuration

Le fichier `config.yml` principal contient les informations de base sur la configuration de l'addon du mode de jeu.

`panels` permet de personnaliser certains panneaux accessibles aux utilisateurs.


### config.yml

Une fois l'addon correctement installé, il créera un fichier config.yml. Chaque option dans ce fichier est accompagnée de commentaires. Vérifie le fichier pour plus d'infos.
Le dernier fichier config est ici : [config.yml](https://github.com/BentoBoxWorld/CheckMeOut/blob/develop/src/main/resources/config.yml)

### Interfaces graphiques personnalisables

Cet addon utilise les modèles d'interfaces graphiques personnalisables de BentoBox. On a essayé de garder ça simple, mais certaines fonctionnalités demandent une explication.
Tu trouveras plus d'infos sur les interfaces graphiques personnalisées de BentoBox ici : [Interfaces graphiques personnalisées](/en/latest/Tutorials/generic/Customizable-GUI/)

??? question "Comment je personnalise les interfaces graphiques"
    L'addon crée un nouveau répertoire sous `/plugins/BentoBox/addons/CheckMeOut` portant le nom `panels`

    Actuellement, tu peux personnaliser 1 interface graphique :

    - Panneau principal : `view_panel` - panneau qui contient les îles soumises.

??? question "Que fait le type de bouton `PREVIOUS`|`NEXT` ?"
    Les types de bouton PREVIOUS et NEXT permettent de créer une pagination automatique, lorsque tu as plus d'îles que d'espace dans l'interface graphique.
    Ces types ont des paramètres supplémentaires sous les données :

    - `indexing` - indique si le bouton affichera le numéro de page.

    Exemple :
    ```yaml
        icon: tipped_arrow[potion_contents={custom_color:11546150}]
        title: checkmeout.gui.buttons.previous.name
        description: checkmeout.gui.buttons.previous.description
        data:
          type: PREVIOUS
          indexing: true
        action:
          left:
            action: PREVIOUS
            tooltip: checkmeout.gui.tips.click-to-previous
    ```

??? question "Qu'est-ce que le type de bouton `RANDOM` ?"
    Ce bouton permet aux joueurs de se téléporter à une soumission aléatoire.

    - l'action warp n'est disponible que si tu as installé l'addon Warps et que le joueur a un panneau de téléportation existant.
    - l'action visit n'est disponible que si tu as installé l'addon Visits.
    - l'action check est le mécanisme de téléportation de l'addon par défaut.

    Exemple :
    ```yaml
        icon: DROPPER
        title: checkmeout.gui.buttons.random.name
        description: checkmeout.gui.buttons.random.description
        data:
          type: RANDOM
        actions:
          # Warp action requires WARP addon. If warp addon is not present, warp action will not work.
          warp:
            click-type: UNKNOWN
            tooltip: checkmeout.gui.tips.click-to-warp
          # Visit action requires Visit addon. If Visit addon is not present, visit action will not work.
          visit:
            click-type: UNKNOWN
            tooltip: checkmeout.gui.tips.click-to-visit
          # Check action requires player to have "[gamemode].checkmeout.admin.check" permission.
          check:
            click-type: UNKNOWN
            tooltip: checkmeout.gui.tips.click-to-check
    ```

??? question "Qu'est-ce que le type de bouton `ISLAND` ?"
    Ce bouton est disponible dans le panneau principal.
    Le bouton ISLAND crée une entrée dynamique pour un objet île.

    Spécifier le titre, la description et l'icône remplacera la génération dynamique basée sur les données de la base de données. Par défaut, ces valeurs seront générées à partir des entrées de la base de données.
    Ce bouton supporte 3 types d'actions différentes :

    - l'action warp n'est disponible que si tu as installé l'addon Warps et que le joueur a un panneau de téléportation existant.
    - l'action visit n'est disponible que si tu as installé l'addon Visits.
    - l'action check est le mécanisme de téléportation de l'addon par défaut.

    Exemple :
    ```yaml
      # icon: PLAYER_HEAD
      title: checkmeout.gui.buttons.island.name
      description: checkmeout.gui.buttons.island.description
      data:
        type: ISLAND
      actions:
        # Warp action requires WARP addon. If warp addon is not present, warp action will not work.
        warp:
          # Click type UNKNOWN means that it accept any click type.
          click-type: UNKNOWN
          tooltip: checkmeout.gui.tips.click-to-warp
        # Visit action requires Visit addon. If Visit addon is not present, visit action will not work.
        visit:
          # Click type UNKNOWN means that it accept any click type.
          click-type: UNKNOWN
          tooltip: checkmeout.gui.tips.click-to-visit
        # Check action requires player to have "[gamemode].checkmeout.admin.check" permission.
        check:
          # Click type UNKNOWN means that it accept any click type.
          click-type: UNKNOWN
          tooltip: checkmeout.gui.tips.click-to-check
    ```

## Commandes

!!! tip
    `[player_command]` et `[admin_command]` sont des commandes qui diffèrent selon le mode de jeu que tu utilises.
    Le fichier `config.yml` des modes de jeu contient des options qui te permettent de modifier ces valeurs.
    Par exemple, sur BSkyBlock, la `[player_command]` par défaut est `island`, et la `[admin_command]` par défaut est `bsbadmin`.
    Attention : cet addon te permet aussi de modifier les alias des commandes du joueur dans le fichier `config.yml` de l'addon.

=== "Commandes du joueur"
    - `/[player_command] checkmeout`: soumet l'île pour révision.
    - `/[player_command] checkmeout view`: ouvre l'interface graphique qui permet de voir les autres îles soumises.

=== "Commandes Admin"
    - `/[admin_command] checkmeout`: commande admin principale.
    - `/[admin_command] checkmeout check <player>`: téléporte le joueur vers une île soumise.
    - `/[admin_command] checkmeout clearall`: supprime toutes les îles soumises.
    - `/[admin_command] checkmeout delete <player>`: supprime l'île soumise de <player>.
    - `/[admin_command] checkmeout seesubs`: ouvre un menu pour voir toutes les îles soumises.


## Permissions

!!! tip
    `[gamemode]` est un préfixe qui diffère selon le mode de jeu que tu utilises.
    Le préfixe est le nom du mode de jeu en minuscules, c'est-à-dire que si tu utilises BSkyBlock, le préfixe est `bskyblock`.
    De même, si tu utilises AcidIsland, le préfixe est `acidisland`.

=== "Permissions du joueur"
    - `[gamemode].checkmeout` - Permet au joueur d'utiliser la commande '/[player_command] checkmeout' pour soumettre l'île. Par défaut, true.
    - `[gamemode].checkmeout.view` - Permet au joueur d'utiliser la commande '/[admin_command] checkmeout view' pour voir toutes les îles soumises. Par défaut, true.
    - `checkmeout.icon.[material]` - Permet de modifier l'icône de l'île possédée par un joueur dans View GUI. Par défaut, false.

=== "Permissions Admin"
    - `[gamemode].checkmeout.admin.check` - Permet au joueur d'utiliser la commande '/[admin_command] checkmeout check'. Par défaut, OP.
    - `[gamemode].checkmeout.admin.delete` - Permet au joueur d'utiliser la commande '/[admin_command] checkmeout delete'. Par défaut, OP.
    - `[gamemode].checkmeout.admin.clearsubmissions` - Permet au joueur d'utiliser la commande '/[admin_command] checkmeout clearall'. Par défaut, OP.
    - `[gamemode].checkmeout.admin.seesubs` - Permet au joueur d'utiliser la commande '/[admin_command] checkmeout seesubs'. Par défaut, OP.

??? question "Quelque chose manque-t-il ?"
    Tu trouveras la liste complète des permissions dans le fichier [addon.yml](https://github.com/BentoBoxWorld/Visit/blob/develop/src/main/resources/addon.yml) de cet addon.
    Si quelque chose manque vraiment de la liste ci-dessous, dis-nous !

## FAQ

??? question "Peux-tu ajouter une fonctionnalité X ?"
    Ajoute-la à la liste [ici](https://github.com/BentoBoxWorld/CheckMeOut/issues).

## Api

### Événements

Les plugins peuvent utiliser directement les événements de cet addon.

Tu dois juste ajouter CheckMeOut à ton projet en tant que dépendance. Tu peux utiliser Maven pour cela :

```xml
<dependency>
    <groupId>world.bentobox</groupId>
    <artifactId>checkmeout</artifactId>
    <version>1.1.0</version>
    <scope>provided</scope>
</dependency>
```

=== "IslandSubmittedEvent"
    !!! summary "Description"
        Événement déclenché après que le joueur ait soumis son île pour révision.

        Lien vers la classe : [IslandSubmittedEvent](https://github.com/BentoBoxWorld/CheckMeOut/blob/develop/src/main/java/world/bentobox/checkmeout/events/IslandSubmittedEvent.java)

    !!! question "Variables"
        - `UUID uuid` - id du joueur qui a soumis l'île.
        - `Location location` - l'emplacement de la soumission.

    !!! example "Exemple de code"
        ```java
        @EventHandler(priority = EventPriority.MONITOR)
        public void onSubmittion(IslandSubmittedEvent event) {
            UUID player = event.getUUID();
            Location location = event.getLocation();
        }
        ```

## Journal des modifications

??? note "Nouveautés dans v1.2.1"
    **Publié :** 12 décembre 2026

    Compatibilité : BentoBox 2.7.1+ · Minecraft 1.21.3 – 26.4 · Java 17+ (Minecraft 26.x demande Java 25). Aucun changement de config.

    - 🔡 Traduction en chinois simplifié (`zh-CN`) mise à jour.
    - `plugin.yml` dépend maintenant de BentoBox : Paper affiche un message clair si BentoBox est absent, et BentoBox peut déplacer le jar dans le dossier des add-ons s'il a été mis dans `plugins/` par erreur.

    [Release v1.2.1](https://github.com/BentoBoxWorld/CheckMeOut/releases/tag/1.2.1)

## Traductions

{{ translations("CheckMeOut") }}
