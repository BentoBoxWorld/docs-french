# Challenges

**Challenges** permet à tes joueurs de **compléter divers défis personnalisables et de recevoir des récompenses** !

Créé et maintenu par [BONNe](https://github.com/BONNe).

{{ addon_description("Challenges") }}

## Installation

1. Place le fichier jar du module dans le dossier addons du plugin BentoBox
2. Redémarre le serveur
3. Suis [Bien démarrer](#getting-started) ci-dessous pour charger des défis. Le module n'en active aucun par défaut.

## Bien démarrer { #getting-started }

Une nouvelle installation n'a **aucun défi et aucun niveau**. Tant qu'un admin n'en a pas ajouté, les joueurs qui lancent `/[player_command] challenges` sont seulement informés que les défis ne sont pas encore configurés dans ce monde. Les défis sont enregistrés par mode de jeu : répète ces étapes pour chaque mode de jeu que tu utilises.

1. Rejoins le serveur en tant qu'admin et lance `/[admin_command] challenges` (par exemple `/bsbadmin challenges` pour BSkyBlock ou `/acid challenges` pour AcidIsland). Cela ouvre l'interface Admin de ce mode de jeu.
2. Charge un ensemble de défis. La plupart des serveurs devraient utiliser la [bibliothèque web](#web-library), qui propose des packs de défis prêts à l'emploi pour les différents modes de jeu.
3. Vérifie le résultat en tant que joueur avec `/[player_command] challenges` (par exemple `/island challenges`).
4. Ajuste ce que tu veux avec **Edit Challenge** et **Edit Level** dans l'interface Admin.

Il existe quatre façons d'ajouter des défis à un mode de jeu :

| Méthode | Bouton de l'interface Admin | À utiliser quand |
| --- | --- | --- |
| [Bibliothèque web](#web-library) | **Library** | Tu veux un pack prêt à l'emploi et à jour. **Recommandé.** |
| Défis fournis par défaut | **Import Database**, puis choisis `default` | Le serveur ne peut pas joindre GitHub. `default.json` est enregistré dans `addons/Challenges/` au premier démarrage. |
| [Fichier template](#template) | **Import Template** | Tu préfères écrire les défis en YAML et les importer en masse. |
| À la main | **Add Challenge** / **Add Level** | Tu veux créer les tiens à partir de zéro. |

!!! warning
    **Library**, **Import Database** et **Import Template** remplacent tous les défis et niveaux que le mode de jeu possède déjà. La progression des joueurs est conservée. Utilise d'abord **Export Challenges** si tu veux une sauvegarde.

## Bibliothèque web { #web-library }

La bibliothèque web est une collection publique de packs de défis que le module télécharge depuis le dépôt [BentoBoxWorld/weblink](https://github.com/BentoBoxWorld/weblink/tree/master/challenges). C'est le moyen le plus simple d'obtenir un ensemble complet de défis, et c'est là que les packs nouveaux et mis à jour sont publiés.

### Installer un pack

1. Lance `/[admin_command] challenges` pour ouvrir l'interface Admin.
2. Clique sur le bouton **Library** (icône de toile d'araignée, en bas à droite). S'il affiche une barrière avec « Library download requested... », la liste est encore en cours de téléchargement : attends quelques secondes, il change tout seul.
3. Choisis un pack. Survole une entrée pour voir son auteur, sa description, le mode de jeu pour lequel il a été écrit et sa langue.
4. Confirme quand on te le demande. Selon le serveur, c'est une boîte de dialogue, ou tu tapes `confirm` dans le chat. Le pack est téléchargé et importé dans le mode de jeu pour lequel tu as ouvert l'interface Admin.

La liste est filtrée par langue. Elle démarre sur la langue de ton client Minecraft, ou l'anglais s'il n'y a aucun pack dans ta langue. Clique sur le bouton **Language** en haut de la bibliothèque pour voir les packs dans d'autres langues. Le bouton toile d'araignée à côté, **Download Libraries**, récupère à nouveau la liste si tu veux vérifier les nouveaux packs sans attendre.

!!! warning "Installer un pack remplace tes défis actuels"
    Depuis la v1.9.0, installer un pack supprime tous les défis et niveaux que le mode de jeu possède déjà, puis charge le pack. C'est le même comportement que **Import Database** et **Import Template**. La progression des joueurs est conservée. Les anciens défis ne sont supprimés qu'une fois le téléchargement lu avec succès : un téléchargement échoué les laisse donc intacts. Si tu as créé tes propres défis, clique d'abord sur **Export Challenges** pour en garder une copie.

    Les versions précédentes refusaient d'installer dans un mode de jeu qui avait déjà des défis (« Challenges already exist in your world. Cannot proceed! »). Dans ce cas, clique d'abord sur **Challenge Wipe** (icône de TNT). Challenge Wipe ne supprime que les défis et les niveaux. Un clic droit sur ce bouton le fait passer en **Complete Wipe**, qui supprime aussi toute la progression des joueurs.

### Packs disponibles

| Pack | Écrit pour | Langues |
| --- | --- | --- |
| Skyblock | BSkyBlock | en, de, es, fr, ru, zh-CN |
| AcidIsland | AcidIsland | en, de, es, fr, ru, zh-CN |
| Poseidon | Poseidon | en, de, es, fr, ru, zh-CN |
| Gusher Challenges | Gusher | en |
| default | BSkyBlock | en, ru, zh-CN |
| ASkyBlock | BSkyBlock | en, de, zh-CN |

**Skyblock** est le pack actuel pour les modes de jeu de type skyblock et vise le vanilla 1.21+. **default** est le même ensemble que celui fourni dans le jar du module, et **ASkyBlock** est l'ensemble de défis de l'ancien plugin ASkyBlock. La liste évolue avec le temps : la bibliothèque en jeu fait toujours foi.

« Écrit pour » est une recommandation, pas une restriction. N'importe quel pack peut être installé dans n'importe quel mode de jeu, et ses défis sont enregistrés sous ce mode de jeu.

### Si la bibliothèque est indisponible

- Le bouton Library affiche une icône de vide de structure et ne fait rien quand BentoBox n'est pas autorisé à contacter GitHub. Règle `web.github.download-data: true` dans le `config.yml` de BentoBox et redémarre.
- Si le serveur n'a pas d'accès sortant vers GitHub, utilise **Import Database** et choisis `default` pour charger les défis fournis. Tu peux aussi télécharger le fichier `.json` d'un pack depuis le [dépôt weblink](https://github.com/BentoBoxWorld/weblink/tree/master/challenges/library), le placer dans `addons/Challenges/` et le charger avec **Import Database**. Quand ce dossier ne contient qu'un seul fichier `.json`, Import Database saute la liste et demande directement la confirmation.

### Partager ton propre pack

Clique sur **Export Challenges** dans l'interface Admin pour enregistrer les défis et niveaux d'un mode de jeu dans un fichier `.json` dans `addons/Challenges/`. Ce fichier peut être chargé sur un autre serveur avec **Import Database**, ou proposé au [dépôt weblink](https://github.com/BentoBoxWorld/weblink) sous forme de pull request pour être ajouté à la bibliothèque.

## Configuration

### config.yml

Le fichier de configuration contient les fonctions principales du module.

Le dernier config.yml se trouve [ici](https://github.com/BentoBoxWorld/Challenges/blob/develop/src/main/resources/config.yml).

??? note "gui-settings.undeployed-view-mode"
    Comment les défis non déployés apparaissent dans l'interface graphique du joueur.

    - `VISIBLE` — les défis non déployés sont toujours affichés.
    - `HIDDEN` — les défis non déployés ne sont jamais affichés.
    - `TOGGLEABLE` — l'interface graphique du joueur reçoit un bouton permettant à chaque joueur d'afficher ou de masquer les défis non déployés pour lui-même. Ils sont affichés par défaut, le comportement initial est donc celui de `VISIBLE`. Pratique pour faire monter l'attente autour des défis à venir tout en laissant les joueurs alléger leur vue.

    Par défaut : `VISIBLE`

??? note "gui-settings.open-anywhere"
    Permet aux joueurs d'ouvrir l'interface graphique des défis sans se trouver sur leur île. Terminer un défi nécessite toujours d'être sur l'île lorsque la protection du monde est activée.

    Par défaut : `false`

??? note "gui-settings.description-color"
    Couleur par défaut appliquée à chaque ligne du texte de description propre à un défi, pour ne pas avoir à préfixer chaque défi avec la même couleur. Utilise les balises MiniMessage, y compris hexadécimales (par exemple `<white>`, `<#55FFFF>` ou `<color:#55FFFF>`) ; les anciens codes `&` fonctionnent également toujours. Laisse vide pour ne pas définir de couleur par défaut. Une couleur écrite dans la description elle-même l'emporte toujours sur ce réglage. Sans effet sur les substitutions de locale propres à un défi.

    Par défaut : `''`

??? note "gui-settings.reward-text-color"
    Couleur par défaut appliquée à chaque ligne du texte de récompense propre à un défi, aussi bien pour la première fois que pour les répétitions. Même format que `description-color`. Laisse vide pour ne pas définir de couleur par défaut.

    Par défaut : `''`

??? note "include-undeployed"
    Détermine si les défis non déployés comptent pour l'achèvement d'un niveau. En désactivant cette option, seuls les défis déployés sont comptés, si bien qu'un défi non déployé n'empêchera pas un niveau d'être terminé.

    Par défaut : `true`

### Template { #template }

Le module challenges contient un fichier template qui peut être utilisé pour importer des défis dans la base de données. Ce fichier est utile pour ajouter en masse des défis pour ceux qui n'aiment pas utiliser l'interface graphique en jeu. Cependant, sois conscient que toutes les fonctions ne sont pas disponibles pour le fichier template, et certains éléments/options ne peuvent être ajoutés que via l'interface graphique.
Tu peux avoir autant de fichiers template que tu le souhaites. L'interface graphique Admin te permettra de choisir lequel tu veux importer.
Le fichier template d'exemple : [template.yml](https://github.com/BentoBoxWorld/Challenges/blob/develop/src/main/resources/template.yml)

!!! tip
    Le fichier template doit contenir à la fois : défis et niveaux. Sans eux, il ne fonctionnera pas.

??? question "Quel est le type de défi ?"
    Le module challenges a 4 types différents de défis. Chaque type offre différentes choses à tester pour que le défi soit marqué comme complété. Ces types sont :

    - Inventory Challenge (`INVENTORY_TYPE`) - défi qui nécessite des éléments dans l'inventaire du joueur pour être complété.
    - Island Challenge (`ISLAND_TYPE`) - défi qui nécessite des blocs ou des entités sur l'île du joueur pour être complété.
    - Other Challenge (`OTHER_TYPE`) - défi qui nécessite l'XP du joueur, l'argent ou le niveau de l'île pour être complété.
    - Statistic Challenge (`STATISTIC_TYPE`) - défi qui nécessite une certaine valeur de la statistique du joueur pour être complété.

??? question "Que sont les défis d'équipe ?"
    Depuis la version **1.7.0**, n'importe quel défi peut en plus être marqué comme étant un **défi d'équipe** — un défi qui n'est disponible que pour les îles ayant une équipe. Les défis d'équipe peuvent exiger un pourcentage configurable de l'équipe en ligne avant de pouvoir être complétés, et supportent deux modes collaboratifs :

    - **Agrégation (« Pooled Tribute »)** — les éléments ou statistiques requis sont additionnés entre les membres en ligne. Quand des éléments sont consommés, le coût est divisé équitablement entre les contributeurs : tout le monde paie équitablement, et quiconque est à court donne ce qu'il a tandis que le reste couvre la différence.
    - **Par membre (« Roll Call Feast »)** — chaque membre présent doit contribuer sa propre part, donc personne ne peut se faire écraser ; le montant configuré est le total d'équipe, divisé entre les membres en ligne.

    Les récompenses vont à chaque membre en ligne, la complétion et le cooldown sont partagés par toute l'équipe, et les défis de statistique d'équipe ne comptent que la progression gagnée *en étant dans l'équipe*. Les défis d'équipe peuvent être affichés grisés aux joueurs solitaires comme incitation au recrutement ou cachés entièrement. Cinq défis de référence — **All Hands on Deck**, **Pooled Tribute**, **Synchronized Build**, **Combined Effort** et **Roll Call Feast** — sont livrés dans le `default.json` fourni, et l'éditeur de défis d'admin expose les bascules pour toutes les nouvelles options.

??? question "Une récompense peut-elle être rendue rare, ou jouée aux dés ?"
    Oui. Depuis la **1.8.0**, chaque défi peut recevoir un pourcentage de chance d'accorder réellement sa récompense à l'achèvement, réglable défi par défi dans l'éditeur admin. Cela permet de construire des défis « à la chance » où la récompense n'est pas garantie — utile pour les défis répétables et pour un style de jeu axé sur le butin.

??? question "Terminer un défi peut-il augmenter le niveau de l'île ?"
    Oui. Depuis la **1.8.0**, un défi ou un niveau peut accorder directement des points de niveau d'île via l'[addon Level](/en/latest/addons/Level/), afin que les défis alimentent la progression de l'île au lieu de se contenter de distribuer des objets, de l'argent et de l'expérience. Cela se configure dans l'éditeur admin, à côté des autres types de récompenses.

??? question "Un défi peut-il exiger que le joueur se trouve dans un biome particulier ?"
    Oui, pour les défis d'île. Depuis la **1.8.0**, les défis d'île disposent d'une option **Biomes requis** : le joueur doit se tenir dans l'un des biomes choisis pour terminer le défi. Les biomes se choisissent dans un sélecteur de biomes paginé de l'interface graphique admin — clic gauche pour ajouter, clic droit pour tout effacer. Les biomes sont enregistrés par clé, les données restent donc robustes d'une version de Minecraft à l'autre et les biomes inconnus ne correspondent tout simplement jamais.

??? question "Puis-je spécifier un enchantement sur les éléments requis/récompensés ?"
    Malheureusement, Spigot n'a pas de mécanique d'analyse d'éléments générale. Les auteurs de plugins doivent créer la leur. Le module challenges utilise le [Item Parser](/en/latest/BentoBox/ItemParser/) de BentoBox. Si la fonction n'est pas supportée par celui-ci, alors tu ne peux pas. Cependant, tu peux toujours utiliser l'interface graphique admin en jeu pour définir les éléments que tu veux. Il n'y a pas de limitation.

??? question "Comment puis-je savoir quelles valeurs je peux mettre dans le type de défi statistique ?"
    Le type de statistique que tu peux trouver ici : [Statistic](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Statistic.html).

    Certaines informations peuvent être trouvées sur le site fandom : [minecraft.fandom](https://minecraft.fandom.com/wiki/Statistics)

    Cependant, il n'y a pas d'endroit où tu peux découvrir ce que tu peux spécifier. Je recommande d'utiliser l'interface graphique admin en jeu pour créer des défis de statistique, car elle offre plus d'options pour détecter quels champs peuvent être remplis.

### Interface graphique personnalisable

Le module challenges utilise les modèles d'interfaces graphiques personnalisables de BentoBox. Nous avons essayé d'être aussi simple que possible pour la personnalisation, cependant, certaines fonctionnalités nécessitent une explication.
Tu peux trouver plus d'informations sur le fonctionnement des interfaces graphiques personnalisées de BentoBox ici : [Custom GUI's](/en/latest/Tutorials/generic/Customizable-GUI/)

??? question "Comment puis-je personnaliser les interfaces graphiques ?"
    Le module créera un nouveau répertoire sous `/plugins/bentobox/addons/challenges` nommé `panels`

    Actuellement, tu peux personnaliser 3 interfaces graphiques :

    - Main Challenges Panel : `main_panel` - panel qui s'ouvre quand le joueur peut voir la liste des défis.
    - Multiple Completion Panel : `multiple_panel` - panel qui s'ouvre quand le joueur veut spécifier le nombre de fois que le défi doit être complété.
    - Gamemode Selection Panel : `gamemode_panel` - panel qui s'ouvre quand `commands.global-command` est activé dans les paramètres et qu'il y a plusieurs gamemodes installés.

    Chaque interface graphique contient des fonctions qui ne sont supportées que par elle-même.

??? question "Que fait le type de bouton `PREVIOUS`|`NEXT` ?"
    Ce bouton est disponible dans main_panel et gamemode_panel.
    Les types de bouton PREVIOUS et NEXT permettent de créer une pagination automatique, quand tu as plus de défis que d'espaces dans l'interface graphique.
    Ces types ont des paramètres supplémentaires sous data :
    - `target` - indique si le bouton basculera `LEVEL` ou `CHALLENGE` dans main_panel et `GAMEMODE` dans gamemode_panel.
    - `indexing` - indique si le bouton affichera le numéro de page.

    Exemple:
    ```yaml
        icon: tipped_arrow[potion_contents={custom_color:11546150}]
        title: challenges.gui.buttons.previous.name
        description: challenges.gui.buttons.previous.description
        data:
          type: PREVIOUS
          target: CHALLENGE
          indexing: true
        action:
          left:
            tooltip: challenges.gui.tips.click-to-previous
    ```

??? question "Que fait le type de bouton `CHALLENGE` ?"
    Ce bouton est disponible dans main_panel.
    Le bouton CHALLENGE crée une entrée dynamique pour un défi. Le bouton ne sera rempli que s'il existe un défi. Par exemple, si tu as seulement 3 défis, mais que tu as défini 7 emplacements pour les défis dans l'interface graphique, alors seulement 3 emplacements seront remplis. Les autres emplacements resteront vides.

    Par défaut, les défis seront ordonnés par leurs numéros d'ordre, cependant, tu peux spécifier un défi spécifique pour être dans un emplacement spécifique avec le paramètre `id` sous data.

    ```yaml
      data:
        type: CHALLENGE
        id: example_challenge
    ```

    Spécifier le titre, la description et l'icône remplacera la génération dynamique basée sur les données de la base de données. Par défaut, ces valeurs seront générées à partir des entrées de la base de données.
    Ce bouton supporte 3 types d'action différents :

    - COMPLETE - complète simplement un défi une fois.
    - COMPLETE_MAX - complète un défi autant que possible.
    - MULTIPLE_PANEL - ouvre le panel de complétion multiple qui permet de sélectionner combien de fois le défi doit être complété.

    Exemple:
    ```yaml
      data:
        type: CHALLENGE
      actions:
        left:
          type: COMPLETE
          tooltip: challenges.gui.tips.click-to-complete
        right:
          type: MULTIPLE_PANEL
          tooltip: challenges.gui.tips.right-click-multiple-open
        shift_left:
          type: COMPLETE_MAX
          tooltip: challenges.gui.tips.shift-left-click-to-complete-all
    ```


??? question "Que fait le type de bouton `LEVEL` ?"
    Ce bouton est disponible dans main_panel.
    Le bouton LEVEL crée une entrée dynamique pour un niveau de défi. Le bouton ne sera rempli que s'il existe un niveau. Par exemple, si tu as seulement 3 niveaux, mais que tu as défini 7 emplacements pour les niveaux dans l'interface graphique, alors seulement 3 emplacements seront remplis. Les autres emplacements resteront vides.

    Par défaut, les niveaux seront ordonnés selon leur progression, cependant, tu peux spécifier un niveau spécifique pour être dans un emplacement spécifique avec le paramètre `id` sous data.

    ```yaml
      data:
        type: LEVEL
        id: example_level
    ```

    Spécifier le titre, la description et l'icône remplacera la génération dynamique basée sur les données de la base de données. Par défaut, ces valeurs seront générées à partir des entrées de la base de données.

    Exemple:
    ```yaml
      data:
        type: LEVEL
      actions:
        left:
          tooltip: challenges.gui.tips.click-to-select
    ```

??? question "Que fait le type de bouton `UNASSIGNED_CHALLENGES` ?"
    Ce bouton est disponible dans main_panel.
    Le bouton UNASSIGNED_CHALLENGES permet de sélectionner un bouton pour les défis gratuits.
    Il n'a pas de fonctions supplémentaires ou de générations dynamiques.

??? question "Que fait le type de bouton `GAMEMODE` ?"
    Ce bouton est disponible dans gamemode_panel
    Il génère un bouton pour chaque module GameMode qui a Challenges installé.

??? question "Que fait le type de bouton `INCREASE`|`REDUCE` ?"
    Ce bouton est disponible dans multiple_panel.
    Ces types permettent d'augmenter/réduire le nombre de complétion de défi.

    Spécifier `value: <number>` sous `data` permet de définir un nombre d'incrément/décrement personnalisé différent.

??? question "Que fait le type de bouton `ACCEPT` ?"
    Ce bouton est disponible dans multiple_panel.
    Ce type permet d'accepter le numéro d'entrée et de compléter le défi ce nombre de fois.

    Spécifier `type: ACCEPT` sous action permet de compléter le défi.
    Spécifier `type: INPUT` sous action demande au joueur de saisir un nombre. Depuis la v1.9.0, c'est une boîte de dialogue avec une zone de texte si le serveur la prend en charge, et le chat sinon.

## Commandes

!!! tip
    `[player_command]` et `[admin_command]` sont des commandes qui diffèrent selon le gamemode que tu exécutes.
    Le fichier `config.yml` des Gamemodes contient des options qui te permettent de modifier ces valeurs.
    Par exemple, sur BSkyBlock, la `[player_command]` par défaut est `island`, et la `[admin_command]` par défaut est `bsbadmin`.

=== "Commandes joueur"
    - `/challenges`: Accède à l'interface graphique Player Challenges. Contient soit les défis du monde actuel, soit une liste de mondes où les défis sont activés. Ceci doit être activé dans la configuration.
    - `/[player_command] challenges [challenge] [number]`: Accède à l'interface graphique Player Challenges de BSkyBlock. Si le nom du défi est fourni, cette méthode complétera ce défi une fois. Si un nombre est fourni, il complétera le défi de 0 à plusieurs fois.

=== "Commandes admin"
    - `/challengesadmin`: Accède à l'interface graphique Admin Challenges. Contient une liste des mondes où les défis sont activés. Ceci doit être activé dans la configuration.
    - `/[admin_command] challenges`: Accède à l'interface graphique Admin Challenges de BSkyBlock
    - `/[admin_command] challenges reload [hard]`: Permet de recharger la configuration du module Challenges. Cette méthode efface également les données en cache. Le paramètre hard permet de réinitialiser la connexion à la base de données.

## Permissions

!!! tip
    `[gamemode]` est un préfixe qui diffère selon le gamemode que tu exécutes.
    Le préfixe est le nom en minuscules du gamemode, c.-à-d. si tu utilises BSkyBlock, le préfixe est `bskyblock`.
    De même, si tu utilises AcidIsland, le préfixe est `acidisland`.

=== "Permissions joueur"
    - `[gamemode].challenges` - (défaut : `true`) - Permet au joueur d'utiliser la commande '/[player_command] challenges'.
    - `[gamemode].challenges.multiple` - (défaut : `true`) - Permet au joueur de compléter un défi plusieurs fois à la fois.
    - `[gamemode].challenges.complete` - (défaut : `false`) - Permet au joueur d'utiliser la commande '/[player_command] challenges complete <challenge> <number>'.
    - `addon.challenges` - (défaut : `true`) - Permet l'accès à la commande '/challenges' si elle est activée dans la config.
    - `[gamemode].command.challengeexempt` - (défaut : `false`) - Permet de bloquer l'exécution de la commande de récompense pour le joueur.

=== "Permissions admin"
    - `[gamemode].admin.challenges` - (défaut : `op`) - Permet au joueur d'utiliser la commande '/[admin_command] challenges'.
    - `[gamemode].admin.challenges.complete` - (défaut : `op`) - Permet au joueur d'utiliser la commande '/[admin_command] challenges complete'.
    - `[gamemode].admin.challenges.reset` - (défaut : `op`) - Permet au joueur d'utiliser la commande '/[admin_command] challenges reset'.
    - `addon.admin.challenges` - (défaut : `op`) - Permet l'accès à la commande '/challengesadmin' si elle est activée dans la config.

??? question "Quelque chose manque-t-il ?"
    Tu peux trouver la liste complète des permissions dans le fichier [addon.yml](https://github.com/BentoBoxWorld/Challenges/blob/develop/src/main/resources/addon.yml) de ce module.
    Si quelque chose manque effectivement de la liste ci-dessous, fais-nous le savoir !


## Placeholders

{{ placeholders_source(source="Challenges") }}

Les placeholders `top_completed` classent selon le nombre de défis différents complétés dans ce mode de jeu. Avec `store-island-data: true`, ils classent les îles sous le nom du propriétaire, sinon ils classent les joueurs. Le classement est recalculé toutes les 5 minutes. Les places vides affichent un nom vide et un nombre de `0`.

## FAQ

??? question "Peux-tu ajouter la fonctionnalité X ?"
    Ajoute-la à la liste [ici](https://github.com/BentoBoxWorld/Challenges/issues).

??? question "Comment puis-je ajouter un nouveau défi ?"
    La manière officielle est d'ajouter un défi via l'interface graphique Admin ou le fichier Template.
    Sois conscient que le fichier template n'est importé qu'après utilisation de l'icône appropriée dans l'interface graphique Admin ("Import Template"). L'interface graphique te permettra de choisir quel template tu veux importer dans le gamemode.

    Cependant, il existe une option pour éditer le fichier de base de données exporté. Cela peut être fait en exportant vers un fichier via : `/[admin_command] challenges` et en cliquant sur le bouton "Export Database".

??? question "Puis-je activer les défis par île ? Donc tous les membres de l'île ont les mêmes défis ?"
    Oui, tu peux le faire via le fichier de configuration du module : `store-island-data: true`

??? question "Puis-je activer les défis par joueur ?"
    Oui, tu peux le faire via le fichier de configuration du module : `store-island-data: false`

??? question "Les commandes de récompense ne fonctionnent pas. Pourquoi ?"
    Très probablement, les commandes de récompense ne fonctionnent pas en raison d'une définition incorrecte. La commande ne nécessite pas de symbole `/` avant elle.

    Si tu veux appeler une commande du point de vue du joueur, tu dois ajouter `[SELF]` avant l'appel de commande, par ex. `[SELF] kill` entraînera l'appel de la commande `/kill` par le joueur.

    Cela pourrait également être causé par les permissions. `[gamemode].command.challengeexempt` empêchera le joueur d'exécuter les commandes. Vérifie que le joueur n'a pas cette permission.

??? question "Comment ajouter des placeholders dans les commandes de récompense ?"
    Actuellement, le module ne supporte pas les placeholders dans les commandes de récompense. Si c'est nécessaire, tu peux les demander sur GitHub.

    Le seul placeholder actuellement supporté dans les commandes de récompense est `[player]` qui retourne le nom du joueur qui a complété le défi.

??? question "Je n'aime pas l'ordre des éléments dans la description du défi. Puis-je le changer ?"
    Oui, l'ordre des éléments est défini dans le fichier de locale du module.

    [Challenge Description](https://github.com/BentoBoxWorld/Challenges/blob/develop/src/main/resources/locales/en-US.yml#L852-L994)
    [Level Description](https://github.com/BentoBoxWorld/Challenges/blob/develop/src/main/resources/locales/en-US.yml#L995-L1042)

    L'échange ou la suppression de parties de lore changera l'ordre des éléments affichés dans celui-ci.

    ```yaml
        lore: |-
            [description]
            [status]
            [cooldown]
            [requirements]
            [rewards]
    ```

    Chacune de ces parties est générée par les balises ci-dessous, et tu peux les changer aussi. Par ex. la partie [status] est générée à partir de :

    ```yaml
    status:
        # Status message for completed unrepeatable challenge
        completed: "&2&l Completed"
        # Status message that contains number of completions for unlimited repeatable challenge
        completed-times: "&2 Completed &7&l [number] &r&2 time(-s)"
        # Status message that contains number of completions from max available for repeatable challenge
        completed-times-of: "&2 Completed &7&l [number] &r&2 out of &7&l [max] &r&2 times"
        # Status message that indicates that max completion count reached for repeatable challenge
        completed-times-reached: "&2&l Completed all &7 [max] &2 times"
    ```

## Journal des modifications

!!! warning "Nouveautés dans v1.9.0 — nécessite BentoBox 3.25.0 et Java 25"
    **Publié :** 17 décembre 2026

    Compatibilité : BentoBox 3.25.0 · Minecraft 1.21.5 – 26.4 · Java 25.

    - 🏆 **Placeholders du classement des défis complétés.** `[gamemode]_challenges_top_completed_name_<1-10>` et `[gamemode]_challenges_top_completed_count_<1-10>` affichent un classement des joueurs ayant complété le plus de défis différents.
    - 💬 **Les saisies utilisent les invites de BentoBox.** Partout où Challenges demande à un joueur ou à un admin de saisir quelque chose (nombres, noms, ID, confirmations), une boîte de dialogue avec une zone de texte s'affiche désormais si le serveur la prend en charge, sinon la question est posée dans le chat. Pour tout garder dans le chat, règle `island.dialogs.prompts: false` dans le `config.yml` **de BentoBox**.
    - 📚 🔺 **L'installation depuis la bibliothèque web remplace les défis existants.** Installer un pack supprime désormais les défis et les niveaux du mode de jeu puis charge le pack, comme la confirmation l'a toujours annoncé. Auparavant, l'installation était refusée s'il existait des défis. La progression des joueurs est conservée.
    - 🌐 Traduction française relue et mise à jour dans son ensemble.
    - 🔧 Publié pour Minecraft 26.2, 26.3 et 26.4. `plugin.yml` dépend désormais de BentoBox : si le jar est placé par erreur dans `/plugins`, BentoBox peut le déplacer dans `plugins/BentoBox/addons`.

    🔺 **Mets d'abord BentoBox à jour vers la 3.25.0 et utilise Java 25.** Cette version ne se charge pas sur des versions plus anciennes.

    🔡 **Note sur les locales.** Les mots pour annuler, terminer et confirmer ainsi que les erreurs « ce n'est pas un nombre » viennent désormais de la locale de BentoBox (`prompts.*`). Ces clés de la section `conversations` de Challenges ne sont plus utilisées : `confirm-string`, `deny-string`, `exit-string`, `cancel-string`, `numeric-only`, `not-valid-value` et `prefix`. La clé inutilisée `challenges.errors.exist-challenges-or-levels` a été supprimée. Si tu as personnalisé `fr.yml`, compare-le avec le nouveau fichier fourni.

    [Release v1.9.0](https://github.com/BentoBoxWorld/Challenges/releases/tag/1.9.0)

??? note "Nouveautés dans v1.8.1"
    **Publié :** 5 septembre 2026

    Une version de correction de bugs et de traduction. Compatibilité : BentoBox 3.14.0 · Minecraft 1.21.x · Java 21. Aucune clé de configuration n'a été ajoutée ou renommée.

    - 🐛 **Les livres enchantés faits à l'enclume comptent désormais pour les défis d'inventaire.** Les objets qui passent par une enclume (par exemple deux livres enchantés combinés à un niveau plus élevé) portent un composant `repair_cost`, et la comparaison stricte des objets les traitait comme un objet différent, donc de tels défis ne pouvaient être complétés qu'avec « ignorer les métadonnées » — ce qui acceptait alors *n'importe quel* livre enchanté. Le coût de réparation est maintenant ignoré lors de la correspondance des objets requis ; les enchantements, les niveaux, les noms, le lore et toutes les autres données d'objet sont toujours comparés.
    - 🔡 **Traduction Chinois traditionnel (`zh-TW`)** améliorée et portée à une couverture complète pour les chaînes de 1.8.0. Si tu exécutes un `zh-TW.yml` personnalisé, supprime-le (ou fusionne-le à la main) pour profiter des améliorations. D'autres langues ne sont pas affectées.

    [Release v1.8.1](https://github.com/BentoBoxWorld/Challenges/releases/tag/1.8.1)

??? warning "Nouveautés dans v1.8.0 — les défis non déployés à bascule nécessitent une mise à jour du panneau"
    **Publié :** 26 juillet 2026

    Compatibilité : BentoBox 3.14.0 · Minecraft 1.21.x · Java 21.

    - ✨ **Chance de récompense facultative.** Chaque défi peut désormais tirer un pourcentage de chance configurable pour accorder réellement sa récompense, les récompenses peuvent donc être rendues rares ou jouées aux dés. Réglable défi par défi dans l'éditeur admin.
    - 💎 **Récompenses de niveau d'île.** Terminer un défi ou un niveau peut augmenter directement le niveau de l'île via l'addon Level, de sorte que les défis alimentent la progression de l'île au lieu de se contenter de distribuer des objets, de l'argent et de l'expérience.
    - 🔡 **Exigence de biome pour les défis d'île.** Les défis d'île peuvent exiger que le joueur se tienne dans l'un des biomes choisis, sélectionnés depuis un nouveau sélecteur paginé dans l'interface graphique admin. Les biomes sont enregistrés par clé, les biomes inconnus ne correspondent donc tout simplement jamais.
    - 🔡 ⚙️ 🔺 **Défis non déployés à bascule.** `undeployed-view-mode: TOGGLEABLE` était auparavant sans effet et se comportait comme `VISIBLE`. Ce mode est maintenant pleinement implémenté : les joueurs obtiennent un bouton pour afficher ou masquer les défis non déployés pour eux-mêmes, affichés par défaut.
    - ⚙️ **Couleur de texte par défaut.** Deux nouveaux réglages — `gui-settings.description-color` et `gui-settings.reward-text-color` — appliquent une couleur MiniMessage par défaut à chaque ligne du texte de description et de récompense d'un défi, au lieu de préfixer chaque défi à la main. Une couleur écrite dans le texte l'emporte toujours sur la valeur par défaut.
    - 📊 **Placeholders de pourcentage d'achèvement.** Nouveaux placeholders `[gamemode]_challenges_completed_percent` et `[gamemode]_challenges_latest_level_completed_percent` pour les tableaux de score, les listes de tab et autres affichages pilotés par des placeholders.
    - 🔡 ⚙️ **Ouvrir l'interface graphique hors de l'île.** La nouvelle option `gui-settings.open-anywhere` permet aux joueurs d'ouvrir l'interface graphique des défis sans se tenir sur leur île. Terminer un défi nécessite toujours d'être sur l'île lorsque la protection du monde est activée.
    - 🐛 Les niveaux verrouillés n'affichent plus leur message de déverrouillage « Félicitations… » alors que leur statut indique encore « verrouillé ».
    - 🐛 L'interface graphique du joueur respecte désormais l'indicateur `removeWhenCompleted` propre à chaque défi : les défis uniques terminés portant cet indicateur disparaissent comme prévu.
    - 🐛 Terminer des défis pour un joueur via le mode admin exécute maintenant la vérification d'achèvement de niveau, les achèvements effectués par un administrateur comptent donc bien pour terminer un niveau.
    - 🐛 Avec l'option « ignorer les métadonnées », les exigences de potion comparent désormais le type de potion de base au lieu de traiter les potions comme un objet vierge.
    - 🔡 Les invites de confirmation indiquent désormais aux joueurs de taper `confirm` / `cancel` : les confirmations d'importation, de réinitialisation et d'effacement ne sont plus une devinette.
    - ⚙️ Le réglage `include-undeployed` est maintenant fourni et documenté dans `config.yml`.

    🔺 **Les défis non déployés à bascule nécessitent une mise à jour du panneau.** Le nouveau bouton d'affichage/masquage se trouve dans le modèle de panneau joueur (`panels/main_panel.yml`). Les serveurs qui possèdent déjà ce fichier ne verront pas le bouton tant qu'ils n'auront pas supprimé le fichier pour qu'il soit régénéré, ou ajouté le bouton `TOGGLE_UNDEPLOYED` à la main. Les nouvelles installations l'obtiennent automatiquement. Les modes `VISIBLE` et `HIDDEN` sont inchangés.

    ⚙️ **Les nouvelles clés de configuration** `gui-settings.open-anywhere`, `gui-settings.description-color`, `gui-settings.reward-text-color` et `include-undeployed` (au niveau racine) sont ajoutées automatiquement à ton `config.yml` avec des valeurs par défaut sûres — aucun changement de comportement.

    🔡 **Note sur les locales.** Plusieurs clés de locale ont été ajoutées (chance de récompense, sélecteur de biomes, bouton de bascule, instruction de confirmation, et d'autres). Si tu maintiens des traductions personnalisées, régénère-les ou fusionne-les afin que les nouvelles chaînes apparaissent.

    [Release v1.8.0](https://github.com/BentoBoxWorld/Challenges/releases/tag/1.8.0)

??? note "Nouveautés dans v1.7.0"
    **Publié :** 1er juillet 2026

    - 🔡 **Défis d'équipe** — une toute nouvelle classe de défi construite pour les équipes d'îles. Les défis d'équipe n'apparaissent que pour les joueurs ayant une équipe, peuvent exiger qu'une part de l'équipe soit en ligne, et peuvent soit mettre en commun les ressources, soit demander à chaque membre de participer. Cinq exemples prêts à l'emploi sont fournis dans le bundle de défis. Voir la FAQ *« Que sont les défis d'équipe ? »* ci-dessus pour plus de détails.
    - **Messages d'erreur d'importation plus clairs.** Les échecs lors de l'importation de défis sont maintenant signalés à l'administrateur exécutant l'importation, avec des détails, au lieu d'être silencieusement écrits dans le journal de console.
    - 🔡 **Toutes les traductions actualisées** — chaque fichier de locale a été synchronisé avec la source anglaise, y compris les nouvelles chaînes de défi d'équipe. Si tu maintiens des traductions personnalisées, revérifie-les par rapport à `en-US.yml`, car plusieurs nouvelles clés ont été ajoutées (boutons, erreurs et lore de défi d'équipe).

    Les défis existants ne sont pas affectés — tout le comportement d'équipe est opt-in et désactivé par défaut. Nécessite BentoBox 3.14.0+.

    [Release v1.7.0](https://github.com/BentoBoxWorld/Challenges/releases/tag/1.7.0)

??? warning "Nouveautés dans v1.6.0 — régénération des locales requise"
    **Publié :** 13 avril 2026

    - 🔡 **Tous les fichiers de locale migrés vers MiniMessage.** Chaque fichier de locale a été converti des codes couleur `&` legacy vers les balises MiniMessage. Supprime `BentoBox/locales/Challenges/` et redémarre pour régénérer les fichiers mis à jour.
    - Nouveaux paramètres pour le menu de défis (contribution de @stuffyerface).
    - Interface Web Library améliorée : filtre de langue ajouté, descriptions avec retour à la ligne, indicateur de chargement affiché pendant le téléchargement du catalogue, entrées de catalogue malformées gérées proprement.
    - Retour à la ligne appliqué au texte des récompenses dans le lore des défis et niveaux.
    - **Nouvelles bibliothèques de défis téléchargeables** disponibles via la Web Library en jeu :
        - **Skyblock** — Défis Skyblock modernes avec plusieurs chemins de progression (EN, ZH-CN, DE, ES, RU, FR)
        - **AcidIsland** — Progression de défis nautiques de Naufragé à Amiral (EN, ZH-CN, DE, ES, RU, FR)
        - **Poseidon** — Défis par défaut pour le mode de jeu Poseidon (EN, ZH-CN, DE, ES, RU, FR)
    - Nécessite BentoBox API 3.12.0+.

    [Release v1.6.0](https://github.com/BentoBoxWorld/Challenges/releases/tag/1.6.0)

??? note "Nouveautés dans v1.6.1"
    **Publié le :** 2026-05-26

    - 🐛 **Les conversations de confirmation ne provoquent plus de NPE à l'abandon.** La bibliothèque web et les invites de suppression/effacement de l'interface admin pouvaient inonder la console d'une `NullPointerException` quand une conversation de confirmation était abandonnée au lieu d'être répondue (par exemple en cliquant plusieurs fois sur une entrée de bibliothèque avant de taper `confirm`, ou en laissant l'invite expirer). Les abandons sont désormais traités silencieusement comme des non-opérations.

    Remplacement direct — aucune modification de config ou de locale n'est requise.

    [Release v1.6.1](https://github.com/BentoBoxWorld/Challenges/releases/tag/1.6.1)

## Translations

!!! info "Translations for challenges"
    Les traductions ne couvrent pas les défis.
    Chaque défi a son propre "display name" et "description" qui ne sont pas localisés pour garder le processus de configuration aussi simple que possible pour l'utilisateur final.
    Tu peux cependant trouver ou fournir des traductions pour divers défis sur notre [Challenges Library en ligne](https://github.com/BentoBoxWorld/weblink/tree/master/challenges/library) sur GitHub.

    Il existe également une option pour traduire des parties via le fichier [locales](https://github.com/BentoBoxWorld/Challenges/blob/develop/src/main/resources/locales/en-US.yml#L1248-L1270)

{{ translations("Challenges") }}

## API

D'autres plugins peuvent accéder directement aux données du module Challenges. Cependant, les demandes d'addon sont toujours une bonne solution pour les plugins qui ne veulent pas utiliser trop de dépendances.

### Maven Dependency

Challenges fournit une API pour d'autres plugins. Cela couvre la version 1.1.0 et ultérieure.

!!! note
    Ajoute la dépendance Challenges à ton POM.xml Maven :

    ```xml
        <repositories>
            <repository>
                <id>codemc-repo</id>
                <url>https://repo.codemc.io/repository/bentoboxworld/</url>
            </repository>
        </repositories>

        <dependencies>
            <dependency>
                <groupId>world.bentobox</groupId>
                <artifactId>challenges</artifactId>
                <version>1.1.0</version>
                <scope>provided</scope>
            </dependency>
        </dependencies>
    ```

Utilise la dernière version de Challenges.

Les JavaDocs pour Challenges peuvent être trouvés [ici](https://ci.codemc.io/job/BentoBoxWorld/job/Challenges/ws/target/apidocs/index.html).

### Events

Les plugins peuvent utiliser directement les événements de cet addon.

=== "ChallengeCompletedEvent"
    !!! summary "Description"
        Événement déclenché quand un joueur complète un défi.

        L'événement est informatif uniquement. Ne peut pas être annulé.

        Lien vers la classe : [ChallengeCompletedEvent](https://github.com/BentoBoxWorld/Challenges/blob/develop/src/main/java/world/bentobox/challenges/events/ChallengeCompletedEvent.java)


    !!! question "Variables"
        - `String challengeId` - id du défi qui a été complété.
        - `UUID user` - id du joueur qui a complété le défi.
        - `Boolean admin` - indique si le défi a été complété par un admin.
        - `Integer completionCount` - nombre de fois que le défi a été complété.

    !!! example "Code example"
        ```java
        @EventHandler(priority = EventPriority.MONITOR)
        public void onLevelCompletion(ChallengeCompletedEvent event) {
            UUID user = event.getPlayerUUID();
            String challenge = event.getChallengeID();
            boolean isAdmin = event.isAdmin();
            int count = event.getCompletionCount();
        }
        ```

=== "LevelCompletedEvent"
    !!! summary "Description"
        Événement déclenché quand un joueur complète un niveau.

        L'événement est informatif uniquement. Ne peut pas être annulé.

        Lien vers la classe : [LevelCompletedEvent](https://github.com/BentoBoxWorld/Challenges/blob/develop/src/main/java/world/bentobox/challenges/events/LevelCompletedEvent.java)


    !!! question "Variables"
        - `String levelId` - id du niveau qui a été complété.
        - `UUID user` - id du joueur qui a complété le niveau.
        - `Boolean admin` - indique si le niveau a été complété par un admin.

    !!! example "Code example"
        ```java
        @EventHandler(priority = EventPriority.MONITOR)
        public void onLevelCompletion(LevelCompletedEvent event) {
            UUID user = event.getPlayerUUID();
            String levelId = event.getLevelID();
            boolean isAdmin = event.isAdmin();
        }
        ```

=== "ChallengeResetAllEvent"
    !!! summary "Description"
        Événement déclenché quand tous les défis sont réinitialisés pour un joueur. Il inclut les données de niveau des défis.

        L'événement est informatif uniquement. Ne peut pas être annulé.

        Lien vers la classe : [ChallengeResetAllEvent](https://github.com/BentoBoxWorld/Challenges/blob/develop/src/main/java/world/bentobox/challenges/events/ChallengeResetAllEvent.java)

    !!! question "Variables"
        - `String worldName` - nom du monde où les défis ont été réinitialisés.
        - `UUID playerUUID` - id du joueur qui a été ciblé.
        - `Boolean admin` - indique si la réinitialisation a été faite par un admin.
        - `String reason` - contient la raison de la réinitialisation.

    !!! warning "Constant Values"
        - `reason` - est défini à "ISLAND_RESET" si effectué par le joueur ou "RESET_ALL" si effectué par un admin.

    !!! example "Code example"
        ```java
        @EventHandler(priority = EventPriority.MONITOR)
        public void onLevelCompletion(ChallengeResetAllEvent event) {
            UUID user = event.getPlayerUUID();
            String worldName = event.getWorldName();
            boolean isAdmin = event.isAdmin();
            String reason = event.getReason();
        }
        ```

=== "ChallengeResetEvent"
    !!! summary "Description"
        Événement déclenché quand un défi est réinitialisé par un admin.

        L'événement est informatif uniquement. Ne peut pas être annulé.

        Lien vers la classe : [ChallengeResetEvent](https://github.com/BentoBoxWorld/Challenges/blob/develop/src/main/java/world/bentobox/challenges/events/ChallengeResetEvent.java)

    !!! question "Variables"
        - `String challengeID` - id du défi qui a été réinitialisé.
        - `UUID playerUUID` - id du joueur qui a été ciblé.
        - `Boolean admin` - indique si le défi a été réinitialisé par un admin.
        - `String reason` - contient la raison de la réinitialisation.

    !!! warning "Constant Values"
        - `admin` - est défini à true. La réinitialisation non-admin pour un seul défi n'est pas encore implémentée.
        - `reason` - est défini à "RESET".

    !!! example "Code example"
        ```java
        @EventHandler(priority = EventPriority.MONITOR)
        public void onLevelCompletion(ChallengeResetEvent event) {
            UUID user = event.getPlayerUUID();
            String challengeId = event.getChallengeID();
            boolean isAdmin = event.isAdmin();
            String reason = event.getReason();
        }
        ```

### Addon Request Handlers

Les addons sont chargés en tant que Pladdons : les plugins peuvent donc utiliser directement l'API de l'addon, et les gestionnaires de requêtes sont facultatifs. Ils restent disponibles pour les plugins qui préfèrent ne pas ajouter de dépendance.

Plus d'informations sur les handlers de demande d'addon peuvent être trouvées [ici](/en/latest/BentoBox/Request-Handler-API---How-plugins-can-get-data-from-addons/)

=== "challenge-list"
    !!! summary "Description"
        Retourne une liste de tous les uniqueIds des défis qui sont définis dans un monde donné.

    !!! question "Input"
        - `world-name`: String - le nom du monde.

    !!! success "Output"
        La sortie est une `List<String>` contenant la liste des uniqueIds des défis qui sont définis pour le monde spécifié.

    !!! failure
        Ce handler retournera une liste vide si le `world-name` n'a pas été fourni ou si le `world-name` n'existe pas ou n'est pas un monde gamemode.

    !!! example "Code example"
        ```java
        public List<String> getChallenges(String worldName) {
            return (List<String>) new AddonRequestBuilder()
                .addon("Challenges")
                .label("challenge-list")
                .addMetaData("world-name", worldName)
                .request();
        }
        ```

=== "challenge-data"
    !!! summary "Description"
        Retourne une `Map<String, Object>` contenant toutes les informations sur le défi demandé.

    !!! question "Input"
        - `challenge-name`: String - l'ID unique du défi demandé.

    !!! success "Output"
        La sortie est une `Map<String, Object>` avec les clés suivantes :

        - `uniqueId`: String - l'ID unique du défi demandé.
        - `name`: String - le nom d'affichage du défi.
        - `icon`: ItemStack - l'élément qui représente le défi dans les interfaces graphiques.
        - `levelId`: String - l'uniqueId du niveau auquel le défi demandé est assigné.
        - `order`: Integer - le numéro d'ordre pour le défi donné.
        - `deployed`: Boolean - `true` si le défi est déployé, `false` sinon.
        - `description`: List&lt;String&gt; - la description du défi.
        - `type`: String - le nom du type de défi demandé.
        - `repeatable`: Boolean - `true` si le défi est répétable, `false` sinon.
        - `maxTimes`: Integer - le nombre maximal de complétion pour le défi demandé.

    !!! failure
        Ce handler retournera une carte vide si le `challengeId` n'a pas été fourni ou si le `challengeId` n'a pas pu être trouvé dans la base de données.

    !!! example "Code example"
        ```java
        public Map<String, Object> getChallengeDataMap(String challengeId) {
            return (Map<String, Object>) new AddonRequestBuilder()
                .addon("Challenges")
                .label("challenge-data")
                .addMetaData("challenge-name", challengeId)
                .request();
        }
        ```

=== "level-list"
    !!! summary "Description"
        Retourne une liste de tous les uniqueIds des niveaux qui sont définis dans un monde donné.

    !!! question "Input"
        - `world-name`: String - le nom du monde.

    !!! success "Output"
        La sortie est une `List<String>` contenant la liste des uniqueIds des niveaux qui sont définis pour le monde spécifié.

    !!! failure
        Ce handler retournera une liste vide si le `world-name` n'a pas été fourni ou si le `world-name` n'existe pas ou n'est pas un monde gamemode.

    !!! example "Code example"
        ```java
        public List<String> getChallengeLevels(String worldName) {
            return (List<String>) new AddonRequestBuilder()
                .addon("Challenges")
                .label("level-list")
                .addMetaData("world-name", worldName)
                .request();
        }
        ```

=== "level-data"
    !!! summary "Description"
        Retourne une `Map<String, Object>` contenant toutes les informations sur le niveau demandé.

    !!! question "Input"
        - `level-name`: String - l'ID unique du niveau demandé.

    !!! success "Output"
        La sortie est une `Map<String, Object>` avec les clés suivantes :

        - `uniqueId`: String - l'ID unique du niveau demandé.
        - `name`: String - le nom d'affichage du niveau.
        - `icon`: ItemStack - l'élément qui représente le niveau dans les interfaces graphiques.
        - `world`: String - le nom du monde où le niveau opère.
        - `order`: Integer - le numéro d'ordre pour le niveau donné.
        - `message`: String - le message de déverrouillage pour le niveau donné.
        - `waiveramount`: Integer - le nombre de défis qui peuvent rester non complétés, avant déverrouillage.
        - `challenges`: List&lt;String&gt; - la liste des ids des défis assignés.

    !!! failure
        Ce handler retournera une carte vide si le `levelId` n'a pas été fourni ou si le `levelId` n'a pas pu être trouvé dans la base de données.

    !!! example "Code example"
        ```java
        public Map<String, Object> getChallengeLevelData(String levelId) {
            return (Map<String, Object>) new AddonRequestBuilder()
                .addon("Challenges")
                .label("level-data")
                .addMetaData("level-name", levelId)
                .request();
        }
        ```

=== "completed-challenges"
    !!! summary "Description"
        Retourne une liste des uniqueIds des défis complétés qui sont définis dans un monde donné et complétés par un joueur donné.

    !!! question "Input"
        - `player`: UUID - l'UUID du joueur.
        - `world-name`: String - le nom du monde.

    !!! success "Output"
        La sortie est un `Set<String>` contenant l'ensemble des uniqueIds des défis qui sont complétés par le joueur pour le monde spécifié.

    !!! failure
        Ce handler retournera un ensemble vide si le `world-name` n'a pas été fourni ou si le `world-name` n'existe pas ou n'est pas un monde gamemode.
        Ce handler retournera un ensemble vide si le `player` n'a pas été fourni ou si le `player` n'existe pas.

    !!! example "Code example"
        ```java
        public List<String> getCompletedChallenges(UUID playerUUID, String worldName) {
            return (List<String>) new AddonRequestBuilder()
                .addon("Challenges")
                .label("completed-challenges")
                .addMetaData("player", playerUUID)
                .addMetaData("world-name", worldName)
                .request();
        }
        ```
