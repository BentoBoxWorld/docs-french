# Level

**Level** permet à tes joueurs de rivaliser pour avoir l'île la meilleure ! Place des blocs et augmente le niveau de l'île !

Créé et maintenu par [tastybento](https://github.com/tastybento).

{{ addon_description("Level") }}

## Installation

1. Place le fichier jar du module level dans le dossier addons du plugin BentoBox
2. Redémarre le serveur
3. Le module créera un dossier de données et dans ce dossier se trouvera un config.yml
4. Modifie le config.yml comme tu le souhaites. La configuration spécifie combien les blocs valent (voir ci-dessous)
5. Redémarre le serveur si tu apportes une modification

## Configuration

Le module level a 4 choses de configuration générale :

- Le fichier config.yml contient les fichiers de configuration par défaut du module.
- Le fichier blockconfig.yml contient la valeur de chaque bloc.
- Le fichier rewards.yml contient les commandes lancées quand un top 10 de la semaine ou du mois se termine.
- /panels/ contient les fichiers qui gèrent les interfaces graphiques du joueur

### config.yml

Le fichier de configuration contient les fonctions principales du module.

Le dernier config.yml se trouve [ici](https://github.com/BentoBoxWorld/Level/blob/develop/src/main/resources/config.yml).

Cette section définit un certain nombre de paramètres généraux pour le module.

??? note "disabled-game-modes"
    Permet de spécifier dans quels GameModeAddons le module Level ne doit pas opérer.

    Le module Level ne se connectera PAS à ces modules gamemode.

    Par défaut : `[]`

??? note "log-report-to-console"
    Permet de voir un rapport de niveau si la commande est exécutée depuis la console.

    Par défaut : `true`

??? note "concurrent-island-calcs"
    Permet de spécifier combien de calculs de niveau d'île peuvent se produire à la fois.

    Si ton CPU peut le gérer, tu peux exécuter des calculs parallèles d'îles s'il y en a plus d'un dans la file d'attente.

    Par défaut : `1`

??? note "calculation-timeout"
    Permet de spécifier le nombre de minutes après lequel le calcul du niveau doit être arrêté.

    Généralement, le calcul ne devrait prendre que quelques secondes, donc si cela se déclenche jamais, quelque chose ne va pas.

    Par défaut : `5`

??? note "zero-new-island-levels"
    Permet de spécifier si les blocs de démarrage doivent être inclus dans le niveau de l'île.

    Si true, le module Level calculera le niveau de l'île de démarrage et le supprimera de tous les calculs de niveau futurs.
    Le niveau du joueur peut entrer dans des valeurs négatives si tous les blocs de démarrage sont supprimés.

    Si c'est false, les blocs de l'île de démarrage du joueur compteront vers son niveau.

    Par défaut : `true`

??? note "zero-disabled-game-modes"
    Une liste de modes de jeu dans lesquels les niveaux des îles ne sont pas mis à zéro.

    La mise à zéro convient aux mondes vides (void), où les seuls blocs au départ sont ceux de l'île de départ. Dans les mondes à terrain généré, comme CaveBlock, donne une valeur de 0 aux blocs naturels de ce monde dans [`blockconfig.yml`](#blockconfigyml) et ajoute le mode de jeu à cette liste.

    Les îles d'un mode de jeu listé ne sont pas mises à zéro lors de leur création ou de leur réinitialisation, et tout décompte initial déjà enregistré pour elles est ignoré (il n'est pas supprimé). La commande d'admin qui définit le niveau initial d'une île n'est pas enregistrée pour ces modes de jeu. Sans effet si `zero-new-island-levels` vaut `false`.

    ```yaml
    zero-disabled-game-modes:
    - CaveBlock
    ```

    Par défaut : `[]`

??? note "donations-only"
    Si true, l'analyse des blocs de l'île est entièrement ignorée et le niveau de l'île est calculé uniquement à partir des blocs donnés via `/island donate`. Cela supprime le coût CPU de l'analyse de l'île à chaque recalcul.

    `/island level`, `/island top`, `/island value` et `/island donate` continuent de fonctionner. `/island detail` n'est pas enregistré dans ce mode, puisqu'il n'y a aucun bloc analysé à détailler. Le bouton de spectateur du panneau top-ten n'affiche plus « Cliquez pour voir » et n'ouvre plus le panneau de détail.

    L'analyse à zéro qui s'exécute lors de la création/réinitialisation de l'île continue de s'exécuter quand `zero-new-island-levels: true`, donc le handicap de l'île de démarrage est enregistré dans `initialCount` et appliqué correctement si un administrateur désactive `donations-only` plus tard. Tant que `donations-only` est activé, le `initialCount` stocké est ignoré au moment de `/island level`, donc activer ce mode sur un serveur ayant déjà des îles ne pousse pas les joueurs vers des niveaux extrêmement négatifs.

    Requiert BentoBox 3.16.0 ou une version ultérieure.

    Par défaut : `false`

??? note "top-ten-periods"
    Les périodes à suivre pour les tops 10 de la semaine et du mois. Les options sont `DAILY`, `WEEKLY` et `MONTHLY`. Voir [Tops 10 de la semaine et du mois](#weekly-and-monthly-top-tens).

    Chaque période suivie a sa propre vue dans le panneau `/[player_command] top`, ses propres placeholders et sa propre section dans [`rewards.yml`](#rewardsyml). Mets une liste vide `[]` pour les désactiver.

    ```yaml
    top-ten-periods:
    - WEEKLY
    - MONTHLY
    ```

    Par défaut : `[WEEKLY, MONTHLY]`

??? note "top-ten-default-view"
    La vue sur laquelle s'ouvre le panneau `/[player_command] top`. Les joueurs peuvent changer de vue avec les boutons du panneau.

    Les options sont `ALL_TIME`, `TODAY`, `YESTERDAY`, `THIS_WEEK`, `LAST_WEEK`, `THIS_MONTH` et `LAST_MONTH`. Une vue dont la période n'est pas dans `top-ten-periods` est remplacée par `ALL_TIME`.

    Par défaut : `ALL_TIME`

??? note "login"
    Permet de définir que le niveau de l'île est calculé à la connexion du joueur.

    Cela calcule silencieusement le niveau de l'île du joueur quand il se connecte.

    Par défaut : `false`

??? note "nether"
    Permet d'inclure l'île du nether dans le calcul du niveau.

    Avertissement : Activer ceci en cours de partie donnera aux joueurs avec une île un niveau d'île supérieur. Les nouvelles îles seront correctement mises à zéro.

    Par défaut : `false`

??? note "end"
    Permet d'inclure l'île de la fin dans le calcul du niveau.

    Avertissement : Activer ceci en cours de partie donnera aux joueurs avec une île un niveau d'île supérieur. Les nouvelles îles seront correctement mises à zéro.

    Par défaut : `false`

??? note "include-chests"
    Permet d'inclure le contenu des coffres dans le calcul du niveau.

    Avertissement : le calcul du niveau sera plus long et les performances du serveur peuvent être affectées.

    Par défaut : `false`

??? note "underwater"
    Permet de spécifier le multiplicateur de bloc sous-marin.

    Si les blocs sont sous le niveau de la mer, ils peuvent avoir une valeur plus élevée. par exemple 2x.
    Favorise le développement sous-marin s'il y a une mer. La valeur peut être fractionnaire.

    Par défaut : `1.0`

??? note "levelcost"
    Permet de spécifier la valeur d'un niveau d'île.

    Par défaut : `100`

    Minimum : `1`

??? note "level-calc"
    Permet de spécifier la formule pour le calcul du niveau.

    * blocks - la somme totale de toutes les valeurs de blocs, moins toute pénalité de mort
    * level_cost - dans une équation linéaire, la valeur d'un niveau

    Cette formule peut inclure +,=,*,/,sqrt,^,sin,cos,tan,log (log naturel).
    Le résultat sera toujours arrondi à un long entier.

    Par exemple, une option non-linéaire alternative pourrait être : `3 * sqrt(blocks / level_cost)`

    Par défaut : `blocks / level_cost`

??? note "levelwait"
    Permet de spécifier le délai entre les demandes de niveau en secondes.

    Par défaut : `60`

??? note "deathpenalty"
    Permet de spécifier la pénalité de mort.

    Combien de valeurs de blocs l'île perdra par mort.
    La valeur par défaut de 100 signifie que pour chaque mort, l'île perdra 1 niveau (si levelcost est 100).

    Les morts sont suivies **par île** par Level lui-même : seules les morts qui se produisent dans l'espace propre de l'île, par l'un de ses membres, comptent contre elle, et elles restent avec l'île même si ce membre la quitte plus tard. Consulte [Comment fonctionne la pénalité de mort ?](#faq) pour les règles complètes et comment cela interagit avec les paramètres `deaths` du mode de jeu.

    Définir à zéro pour ne pas utiliser cette fonctionnalité.

    Par défaut : `100`

??? note "sumteamdeaths"
    Level compte maintenant toutes les morts qui se sont produites sur l'île, indépendamment du membre qui a décédé.

    Ce paramètre est lu exactement une fois par île, lorsque Level migre les anciens comptages de morts. Si `true`, le comptage migré est la somme de toutes les anciennes morts des membres ; si `false`, seul celui du propriétaire. Laisse-le à la valeur que tu avais lors de la mise à niveau pour que les niveaux migrés correspondent, puis ignore-le.

    Par défaut : `false`

??? note "shorthand"
    Permet d'afficher des numéros de niveau d'île plus courts.

    Affiche les grandes valeurs de niveau arrondies vers le bas, par ex., 10 345 -> 10k

    Par défaut : `false`

### blockconfig.yml

Le fichier de configuration des blocs contient les valeurs des blocs.

Le dernier blockconfig.yml se trouve [ici](https://github.com/BentoBoxWorld/Level/blob/develop/src/main/resources/blockconfig.yml).

Cette section définit les valeurs des blocs et les limites pour ceux-ci.

!!! tip
    Les valeurs dans ce fichier supportent uniquement les entiers -> nombres entiers.

!!! tip
    À partir de la 2.33.0, tu peux changer une valeur sans modifier ce fichier : `/[admin_command] setvalue <block> <value> [world]` l'écrit ici et recharge les valeurs. Voir [Commandes](#commandes).

!!! tip
    Les noms de matériaux corrects peuvent être trouvés sur la page des matériaux de Spigot.

    Note : ceci est la dernière liste des matériaux spigot : [MATERIALS](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html)

??? note "limits"
    Cette section répertorie les limites pour un bloc particulier.
    Les blocs au-delà de ce montant ne sont pas comptabilisés.
    Cette limite s'applique à tous les gamemodes et n'est pas spécifique au monde.

    Format : `MATERIAL: NUMBER`

    Depuis Level 2.28.0, ces limites s'appliquent également aux blocs **donnés**, afin qu'un joueur ne puisse pas gagner de points au-delà du plafond d'un bloc en le donnant plutôt qu'en le posant :

    - Le calcul du niveau plafonne chaque type de bloc donné à sa limite actuelle. Si tu abaisses une limite après que des joueurs ont donné, seule la part inférieure à la nouvelle limite est comptabilisée.
    - `/[player_command] donate hand`, `/[player_command] donate inv` et le panneau de don vérifient tous la limite en amont : ils réduisent l'invite de confirmation au montant réellement comptabilisé (avec une ligne d'avertissement en cas de réduction) et refusent purement et simplement lorsque tout ce qui est proposé atteint déjà sa limite.
    - La recherche des limites ignore la casse, si bien que les identifiants de blocs personnalisés à casse mixte (par exemple des objets Oraxen) se résolvent partout vers la même limite.

??? note "blocks"
    Cette section répertorie la valeur d'un bloc dans tous les gamemodes (mondes).
    Pour spécifier des valeurs spécifiques au monde, utilise la section suivante.
    Tous les blocs non répertoriés auront une valeur de 0. L'AIR a toujours une valeur de zéro.

    Format : `MATERIAL: NUMBER`

    Les blocs personnalisés d'Oraxen, Nexo, ItemsAdder et CraftEngine sont également pris en charge. Utilise leur ID namespacé comme clé :

    ```yaml
    blocks:
      mynamespace:my_block: 50
      mynamespace:custom_ore: 3
    ```

    Depuis Level 2.27.0, les blocs personnalisés ne sont plus filtrés de `/level value`, sont rendus avec leur texture/données de modèle et leur nom d'affichage réels dans `/level detail` et le panneau de valeur, et peuvent être donnés via `/island donate hand`, `/island donate inv` et le panneau de don. Les objets CraftEngine sont résolus via les utilitaires `CraftEngineHook.getItemId` / `getItemStack` de BentoBox 3.16.0 — les versions antérieures de BentoBox refuseront de charger Level 2.27.0+.

    Les objets ItemsAdder qui n'existent pas sous forme de bloc, comme des jetons, peuvent être listés de la même façon. On ne peut pas les poser, mais on peut les donner (à partir de la 2.32.0).

??? note "worlds"
    Répertorie les blocs qui ont une valeur différente dans un monde spécifique. Utilise le nom du monde, pas celui du mode de jeu.

    Un bloc utilise la valeur du monde où il se trouve. Dans le nether ou l'end, un bloc sans valeur pour son propre monde prend celle de son overworld, puis celle de la section blocks. Les valeurs d'un overworld s'appliquent donc aussi à son nether et à son end, sauf si tu listes le nether ou l'end à part.

    Exemple:

    ```
        worlds:
          AcidIsland_world:
            SAND: 0
            SANDSTONE: 0
            ICE: 0
    ```

    Dans cet exemple, AcidIsland utilisera les mêmes valeurs que BSkyBlock pour tous les blocs sauf le sable, la pierre de sable et la glace.

    À partir de la 2.32.0, tu peux aussi donner aux blocs une valeur différente dans le nether ou l'end :

    ```
        worlds:
          bskyblock_world_nether:
            OAK_LOG: 8
    ```

    Ici, les bûches de chêne du nether de BSkyBlock valent 8. Celles de l'overworld et de l'end de BSkyBlock gardent leur valeur habituelle. Avant la 2.32.0, les entrées pour les mondes du nether et de l'end n'avaient aucun effet.

    Depuis Level 2.31.0, le fichier par défaut attribue une valeur de 0 au terrain naturel, aux minerais, aux décorations de grottes, à l'obsidienne et aux générateurs apparus naturellement dans `caveblock-world`, ainsi qu'à l'obsidienne dans `acidisland_world`. Level n'écrase jamais un `blockconfig.yml` existant : les serveurs mis à niveau doivent donc copier eux-mêmes ces sections depuis le [fichier par défaut](https://github.com/BentoBoxWorld/Level/blob/master/src/main/resources/blockconfig.yml). Voir [Nouveautés dans v2.31.0](#changelog).

### rewards.yml

Les commandes lancées quand un top 10 de la semaine ou du mois se termine. Sers-t'en pour donner des prix aux gagnants et leur annoncer leur victoire. Le fichier est créé au premier lancement de Level.

Le dernier rewards.yml se trouve [ici](https://github.com/BentoBoxWorld/Level/blob/develop/src/main/resources/rewards.yml).

??? note "recipients"
    Pour qui les commandes sont lancées, pour chaque île classée :

    - `OWNER` - seulement le propriétaire de l'île.
    - `MEMBERS` - tous les membres de l'île. Les commandes sont lancées une fois par membre : fais attention à celles qui donnent de l'argent ou des objets, et aux annonces à tout le serveur.

    Par défaut : `MEMBERS`

??? note "daily, weekly, monthly"
    Liste les commandes sous la période, puis sous la place. Une place peut être une place unique, comme `'1'`, ou une plage de places, comme `'4-10'`. Si plusieurs entrées correspondent à une place, par exemple `'1'` et `'1-10'`, toutes leurs commandes sont lancées.

    Les commandes sont lancées depuis la console. Commence une commande par `[SUDO]` pour la lancer en tant que joueur. Ces placeholders sont remplacés :

    | Placeholder | Remplacé par |
    |---|---|
    | `[player]` | Le joueur qui reçoit la récompense |
    | `[owner]` | Le propriétaire de l'île |
    | `[rank]` | La place, par ex. `1` |
    | `[gain]` | Les niveaux gagnés par l'île pendant la période |
    | `[period]` | La période qui s'est terminée, par ex. `2026-11` ou `2026-W48` |
    | `[world]` | Le nom du monde |

    Si un joueur est hors ligne quand la période se termine, ses commandes sont lancées à sa prochaine connexion.

    Le fichier par défaut envoie seulement des messages : les gagnants sont prévenus, mais ne reçoivent rien :

    ```yaml
    recipients: MEMBERS

    daily: {}

    weekly:
      '1-10':
        - 'tellraw [player] {"text":"Your island placed #[rank] in the weekly top ten for [period], gaining [gain] levels!","color":"gold"}'

    monthly:
      '1':
        - 'tellraw [player] {"text":"Your island won the monthly top ten for [period], gaining [gain] levels!","color":"gold","bold":true}'
        # Example prize. Remove the # to use it.
        # - 'give [player] minecraft:diamond 10'
      '2-10':
        - 'tellraw [player] {"text":"Your island placed #[rank] in the monthly top ten for [period], gaining [gain] levels!","color":"gold"}'
    ```

### Interfaces graphiques personnalisables

Cet addon utilise les modèles de GUI personnalisables de BentoBox. Nous avons essayé d'être aussi simple que possible pour la personnalisation, cependant, certaines fonctionnalités nécessitent une explication.
Tu peux trouver plus d'informations sur le fonctionnement des interfaces graphiques personnalisées de BentoBox ici : [Custom GUI's](/en/latest/Tutorials/generic/Customizable-GUI/)

??? question "Comment puis-je personnaliser les interfaces graphiques ?"
    Pour personnaliser les interfaces graphiques du module Level, tu dois avoir la version 2.10.0. C'est la première version qui les a implémentées. Le module créera un nouveau répertoire sous `/plugins/bentobox/addons/level` nommé `panels`

    Actuellement, tu peux personnaliser 3 interfaces graphiques :

    - Top panel : `top_panel` - permet de voir les 10 meilleures îles.
    - The detail block panel : `detail_panel` - permet de voir une liste détaillée des valeurs de blocs en jeu.
    - The block value panel : `value_panel` - permet de voir chaque valeur de bloc en jeu.

    Chaque interface graphique contient des fonctions qui ne sont supportées que par elle-même.

??? question "Que fait le type de bouton `PREVIOUS`|`NEXT` ?"
    Ce bouton est disponible dans detail_panel et value_panel.
    Les types de bouton PREVIOUS et NEXT permettent de créer une pagination automatique, quand tu as plus de blocs que d'espaces dans l'interface graphique.
    Ces types ont des paramètres supplémentaires sous data :

    - `indexing` - indique si le bouton affichera le numéro de page.

      Exemple:
      ```yaml
          icon: tipped_arrow[potion_contents={custom_color:11546150}]
          title: level.gui.buttons.previous.name
          description: level.gui.buttons.previous.description
          data:
            type: PREVIOUS
            indexing: true
          action:
            left:
              tooltip: level.gui.tips.click-to-previous
      ```

??? question "Que fait le type de bouton `TOP` ?"
    Ce bouton est disponible dans top_panel. Il montre l'île au top X par niveau d'île, ou par niveaux gagnés dans les vues de la semaine et du mois.

    L'`icon` par défaut sera `PLAYER_HEAD` avec une skin de joueur appropriée. L'activer remplacera celui-ci par le matériau spécifié.

    L'`index` dans le champ data permet de spécifier quelle place du Top 10 doit être affichée à l'endroit actuel.

    Le panel top a 2 actions implémentées qui nécessitent un module supplémentaire :

    - `warp` - nécessite le module Warps. Sera affiché seulement si un panneau de warp existe sur l'île du joueur.
    - `visit` - nécessite le module Visit. Sera affiché seulement si la visite est autorisée sur l'île du joueur.

    Fallback permet de changer l'icône de fond, quand il n'y a pas de joueur au top spot.

    Exemple:
    ```yaml
        #icon: PLAYER_HEAD
        title: level.gui.buttons.island.name
        description: level.gui.buttons.island.description
        data:
          type: TOP
          index: 1
        actions:
          warp:
            click-type: LEFT
            tooltip: level.gui.tips.click-to-warp
          visit:
            click-type: RIGHT
            tooltip: level.gui.tips.right-click-to-visit
        fallback:
          icon: LIME_STAINED_GLASS_PANE
          title: level.gui.buttons.island.empty
    ```

??? question "Que fait le type de bouton `PERIOD` ?"
    Ce bouton est disponible dans top_panel. Il fait passer le panneau à une autre vue du top 10. Choisis la vue avec `view` dans le champ data :

    | Vue | Ce qu'elle montre |
    |---|---|
    | `ALL_TIME` | Les niveaux des îles |
    | `TODAY`, `THIS_WEEK`, `THIS_MONTH` | Les niveaux gagnés jusqu'ici dans la période en cours |
    | `YESTERDAY`, `LAST_WEEK`, `LAST_MONTH` | Le classement final de la dernière période terminée |

    Le bouton de la vue affichée brille. Les boutons des périodes absentes de [`top-ten-periods`](#configyml) sont masqués. Tu peux déplacer, retirer, remplacer ou ajouter ces boutons. `[view]` et `[period]` peuvent servir dans le titre et la description du bouton.

    Le panneau par défaut a les boutons Depuis toujours, Cette semaine, Semaine dernière, Ce mois-ci et Mois dernier sur la ligne du haut.

    Exemple :
    ```yaml
        icon: FILLED_MAP
        title: level.gui.buttons.view.name
        description: level.gui.buttons.view.description
        data:
          type: PERIOD
          view: LAST_MONTH
        actions:
          select:
            click-type: unknown
            tooltip: level.gui.tips.click-to-select
    ```

    !!! warning "Mise à jour"
        Les modèles de panneaux ne sont pas écrasés quand Level est mis à jour. Pour avoir ces boutons sur un serveur existant, supprime `plugins/BentoBox/addons/Level/panels/top_panel.yml` et redémarre, ou ajoute les boutons toi-même. Level affiche un avertissement au démarrage si ton `top_panel.yml` n'a aucun bouton `PERIOD`.

??? question "Que fait le type de bouton `VIEW` ?"
    Ce bouton est disponible dans top_panel. Il montre le niveau de l'île du spectateur.

    L'`icon` par défaut sera `PLAYER_HEAD` avec une skin de joueur appropriée. L'activer remplacera celui-ci par le matériau spécifié.

    L'action `view` permet de voir un menu détaillé de l'île du joueur.

    Exemple:
    ```yaml
        #icon: PLAYER_HEAD
        title: level.gui.buttons.island.name
        description: level.gui.buttons.island.description
        data:
          type: VIEW
        actions:
          view:
            click-type: unknown
            tooltip: level.gui.tips.click-to-view
    ```

??? question "Que fait le type de bouton `BLOCK` ?"
    Ce bouton est disponible dans detail_panel et value_panel. Ce bouton montre le matériau donné comme icône.

    Exemple:
    ```yaml
      #icon: STONE
      title: level.gui.buttons.value.name
      description: level.gui.buttons.value.description
      data:
        type: BLOCK
    ```

## Tops 10 de la semaine et du mois { #weekly-and-monthly-top-tens }

En plus du top 10 depuis toujours, Level classe les îles selon les **niveaux qu'elles ont gagnés** chaque semaine et chaque mois, et chaque jour si tu veux. Les nouveaux joueurs peuvent rivaliser avec les îles bien installées sans qu'il faille réinitialiser le monde, et ceux qui ont arrêté de jouer sortent du classement.

- **Choisis les périodes** avec [`top-ten-periods`](#configyml). Les semaines commencent le lundi, et les périodes suivent le fuseau horaire du serveur.
- **Les joueurs les voient** dans le panneau `/[player_command] top`, avec des boutons pour passer de depuis toujours à cette semaine, la semaine dernière, ce mois-ci et le mois dernier. `/[player_command] top last [day|week|month]` ouvre directement le classement final d'une période terminée.
- **Quand une période se termine**, le top 10 final est enregistré et affiché dans la console, et les commandes de [`rewards.yml`](#rewardsyml) sont lancées pour les îles classées. Si le serveur était éteint à ce moment-là, ça se fait à son prochain démarrage.
- **Des placeholders** donnent le classement de chaque période et les gagnants de la dernière, par ex. `%Level_bskyblock_monthly_gain%` et `%Level_bskyblock_last_monthly_name_1%`. Voir [Placeholders](#placeholders).

??? question "Comment les gains sont-ils calculés ?"
    Level enregistre le niveau de chaque île au début de chaque période. Le gain d'une île est son niveau actuel moins ce niveau enregistré : il ne change donc que quand le niveau de l'île est calculé. Active [`login`](#configyml) pour calculer les niveaux à la connexion des joueurs et garder les gains à jour.

    Le niveau d'une île ne change que quand il est calculé, donc le niveau de départ enregistré est celui de son dernier calcul avant le début de la période. Ce qui est construit vers la fin d'une période compte pour la suivante si l'île n'est calculée qu'après la fin de la période.

    Les îles qui perdent des niveaux pendant une période ne sont pas classées. Les îles qui ne peuvent pas être dans le top 10 depuis toujours, à cause de la permission `[gamemode].intopten` ou de `/[admin_command] top remove`, ne sont pas non plus dans ceux de la semaine et du mois.

??? question "Que se passe-t-il quand je fais la mise à jour ou que j'active ça ?"
    Les îles existantes commencent la période en cours avec un gain de 0, pas avec leur niveau entier : les îles bien installées n'ont donc pas d'avance. Le classement se remplit à mesure que les îles sont calculées.

    Seul le top 10 de chaque période terminée est conservé.

## Commandes

!!! tip
    `[player_command]` et `[admin_command]` sont des commandes qui diffèrent selon le gamemode que tu exécutes.
    Le fichier `config.yml` des Gamemodes contient des options qui te permettent de modifier ces valeurs.
    Par exemple, sur BSkyBlock, la `[player_command]` par défaut est `island`, et la `[admin_command]` par défaut est `bsbadmin`.

=== "Commandes joueur"
    - `/[player_command] top`: accède au panel top. Il s'ouvre sur la vue définie par [`top-ten-default-view`](#configyml). Nécessite la permission `[gamemode].island.top`.
    - `/[player_command] top last [day|week|month]`: affiche le top 10 final du dernier jour, de la dernière semaine ou du dernier mois. Sans argument, elle affiche la vue par défaut si c'est celle d'une période terminée, sinon le mois dernier. Seules les périodes suivies peuvent être choisies. Nécessite la permission `[gamemode].island.top`.
    - `/[player_command] level`: déclenche le calcul du niveau pour le joueur. Nécessite la permission `[gamemode].island.level`.
    - `/[player_command] value [material]`: permet de vérifier la valeur du bloc. Nécessite la permission `[gamemode].island.value`.
    - `/[player_command] donate`: ouvre une interface de style coffre pour donner des blocs directement au niveau de ton île. Les points donnés survivent aux futurs recalculs de niveau. Nécessite la permission `[gamemode].island.level.donate`.
    - `/[player_command] donate hand [amount]`: donne l'objet actuellement tenu dans la main du joueur (ou le montant spécifié) directement au niveau de l'île sans ouvrir l'interface. Nécessite la permission `[gamemode].island.level.donate`.
    - `/[player_command] donate inv`: répertorie chaque bloc donnable dans l'inventaire du joueur avec les valeurs par matériau et un total, puis sur confirmation donne tout et exécute un recalcul de niveau. Les objets sans valeur configurée et non-blocs restent dans l'inventaire. Nécessite la permission `[gamemode].island.level.donate`.

    !!! note
        Depuis la 2.28.0, les trois voies de don respectent les `limits` de blocs définies dans [`blockconfig.yml`](#blockconfigyml), et les points donnés sont recalculés à partir des valeurs de blocs actuelles à chaque recalcul.


=== "Commandes admin"
    - `/[admin_command] level <player>`: déclenche le calcul du niveau pour le joueur. Nécessite la permission `[gamemode].admin.level`.
    - `/[admin_command] levelstatus`: affiche combien d'îles sont dans la file d'attente. Nécessite la permission `[gamemode].admin.levelstatus`.
    - `/[admin_command] sethandicap <player> <number>`: permet de définir le numéro initial du niveau de l'île. Nécessite la permission `[gamemode].admin.level.sethandicap`.
    - `/[admin_command] setvalue <block> <value> [world]`: définit la valeur d'un bloc dans [`blockconfig.yml`](#blockconfigyml) et recharge le fichier, pour que les îles utilisent la nouvelle valeur à leur prochain calcul de niveau. Sans monde, la valeur est définie dans `blocks` pour tous les mondes et le bloc est retiré de toutes les sections de `worlds:`. Avec un monde, elle n'est définie que dans la section de ce monde. La commande annonce ce qu'elle va changer et te demande de confirmer. Marche depuis la console. Nécessite la permission `[gamemode].admin.level.setvalue`.
    - `/[admin_command] top`: affiche les 10 meilleures îles dans le chat. Nécessite la permission `[gamemode].admin.top`.
    - `/[admin_command] top remove <player>`: permet de retirer un joueur du top. Nécessite la permission `[gamemode].admin.top.remove`.


## Permissions

!!! tip
    `[gamemode]` est un préfixe qui diffère selon le gamemode que tu exécutes.
    Le préfixe est le nom en minuscules du gamemode, c.-à-d. si tu utilises BSkyBlock, le préfixe est `bskyblock`.
    De même, si tu utilises AcidIsland, le préfixe est `acidisland`.

=== "Permissions joueur"
    - `[gamemode].intopten` - (défaut : `true`) - Permet au joueur d'être dans le panel top 10.
    - `[gamemode].island.level` - (défaut : `true`) - Permet au joueur d'utiliser la commande `/[player_command] level`.
    - `[gamemode].island.top` - (défaut : `true`) - Permet au joueur d'utiliser la commande `/[player_command] top`.
    - `[gamemode].island.value` - (défaut : `true`) - Permet au joueur d'utiliser la commande `/[player_command] value`.
    - `[gamemode].island.level.details.blocks` - (défaut : `true`) - Permet au joueur de voir une liste détaillée des blocs pour l'île.
    - `[gamemode].island.level.details.spawners` - (défaut : `false`) - Permet au joueur de voir une liste détaillée des spawners pour l'île.
    - `[gamemode].island.level.details.underwater` - (défaut : `false`) - Permet au joueur de voir une liste détaillée des blocs sous-marins pour l'île.
    - `[gamemode].island.level.details.above-sea-level` - (défaut : `false`) - Permet au joueur de voir une liste détaillée des blocs au-dessus du niveau de la mer pour l'île.
    - `[gamemode].island.level.donate` - (défaut : `true`) - Permet au joueur d'utiliser la commande `/[player_command] donate`.

=== "Permissions admin"
    - `[gamemode].admin.level` - (défaut : `op`) - Permet au joueur d'utiliser la commande `/[admin_command] level <player>`.
    - `[gamemode].admin.levelstatus` - (défaut : `op`) - Permet au joueur d'utiliser la commande `/[admin_command] levelstatus`.
    - `[gamemode].admin.level.sethandicap` - (défaut : `op`) - Permet au joueur d'utiliser la commande `/[admin_command] sethandicap <player> <number>`.
    - `[gamemode].admin.level.setvalue` - (défaut : `op`) - Permet au joueur d'utiliser la commande `/[admin_command] setvalue <block> <value> [world]`.
    - `[gamemode].admin.top` - (défaut : `op`) - Permet l'accès à la commande `/[admin_command] top`.
    - `[gamemode].admin.top.remove` - (défaut : `op`) - Permet l'accès à la commande `/[admin_command] top remove <player>`.

??? question "Quelque chose manque-t-il ?"
    Tu peux trouver la liste complète des permissions dans le fichier [addon.yml](https://github.com/BentoBoxWorld/Level/blob/develop/src/main/resources/addon.yml) de ce module.
    Si quelque chose manque effectivement de la liste ci-dessous, dis-nous !


## Placeholders

{{ placeholders_source(source="Level") }}

## FAQ

??? question "Tu peux ajouter la fonctionnalité X ?"
    Ajoute-le à la liste [ici](https://github.com/BentoBoxWorld/Level/issues).

??? question "Comment fonctionne la pénalité de mort ?"
    Depuis la v2.29.0, Level maintient son propre registre de morts pour chaque île, séparé du compteur de morts par joueur de BentoBox. Les règles sont :

    - Une mort compte contre une île seulement si elle se produit **à l'intérieur de l'espace propre de cette île** et que le joueur décédé en est un **membre**. Mourir dans un autre monde, ou en visitant l'île de quelqu'un d'autre, ne compte pour rien.
    - **Rejoindre une équipe n'apporte rien.** Les morts antérieures d'un nouveau membre restent avec leur propre île, donc inviter un joueur qui a beaucoup décédé ne baisse pas le niveau de l'équipe.
    - **Quitter ou être expulsé ne rétablit pas le niveau.** Les morts du membre parti sur cette île sont conservées sous forme d'un comptage anonyme, donc le handicap ne diminue jamais simplement parce qu'un membre qui décède fréquemment a quitté. Quitter et rejoindre ne double pas le comptage.
    - **La réinitialisation ou suppression de l'île** efface le registre des morts de l'île.
    - Le handicap est `morts × deathpenalty` valeurs de blocs, soustraites avant que la formule `level-calc` s'exécute.
    - Le rapport de niveau admin (`/[admin_command] level <joueur>`) ventile le handicap par membre nommé, avec une ligne séparée pour les morts des anciens membres ou migrées de l'ancien compteur par monde.

    **Paramètres `deaths` du mode de jeu.** Chaque `config.yml` du mode de jeu a un bloc `deaths`. Après la v2.29.0, seuls deux de ses paramètres affectent les niveaux d'île :

    | Paramètre | Effet sur Level |
    |---|---|
    | `counted` | Commutateur maître. Si `false`, Level n'enregistre aucune mort du tout. |
    | `max` | Limite le nombre de morts que chaque membre peut contribuer à la pénalité d'une île. |
    | `team-join-reset` | Aucun. Affecte uniquement le compteur propre de BentoBox et l'espace réservé `%[gamemode]_deaths%`. |
    | `reset-on-new-island` | Aucun. Level efface le propre registre d'une île à la réinitialisation ou suppression. |

    **Commandes de morts admin.** Depuis la v2.30.0 (avec BentoBox 3.23.3 ou ultérieur), les commandes `/[admin_command] deaths set|add|remove|reset <player>` du mode de jeu modifient aussi les morts du joueur sur **chaque île dont il est membre** dans ce mode de jeu. Les îles où il est seulement trusted ou coop ne sont pas modifiées.

    - **add** ajoute au compteur du joueur sur l'île, jusqu'à `deaths.max`.
    - **remove** retire d'abord du compteur propre du joueur, puis des morts anonymes de l'île (anciens membres ou migrées). Le total ne descend jamais sous 0.
    - **set** et **reset** définissent le compteur du joueur et **effacent aussi les morts anonymes de l'île**. Les compteurs des autres membres actuels ne sont pas modifiés. Utilise `add` ou `remove` pour ne modifier que le compteur d'un seul joueur.

    Avec la v2.29.0, ou avec un BentoBox antérieur à 3.23.3, ces commandes ne modifient que le compteur propre de BentoBox et n'affectent pas les niveaux.

    **Mise à niveau à partir d'une version antérieure.** Les comptages de morts existants sont migrés une fois par île la première fois qu'elle est calculée, qu'un membre décède dessus, ou qu'un membre parte. La valeur migrée reproduit ce que l'ancienne formule aurait calculé à ce moment (en utilisant `sumteamdeaths`), donc les niveaux d'île ne changent pas lors de la mise à niveau.

??? question "Comment faire que le `level-cost` augmente après chaque niveau ?"
    Le paramètre `level-cost` est une valeur fixe et ne peut pas être configuré pour augmenter de manière itérative niveau par niveau, car BentoBox calcule les niveaux d'île en appliquant une seule formule au nombre total de blocs — et non en itérant niveau par niveau.

    La façon d'obtenir des coûts de niveau croissants est d'utiliser la formule `level-calc`. Par exemple, pour rendre chaque niveau 50 % plus difficile à atteindre que le précédent (c.-à-d. niveau 1 coûte 100 blocs, niveau 2 coûte 150, niveau 3 coûte 225, etc.), la formule est :

    `level-calc: 2.4661 * log(blocks) - (2.4661 * log(level_cost) - 1)`

    où `level_cost` est le nombre de blocs nécessaires pour atteindre le niveau 1.

    Voici le graphique de cette progression :

    ![template](https://user-images.githubusercontent.com/4407265/212771452-edc943fe-c861-4ba1-b581-8ec987e52f94.png){: loading=lazy }

    !!! warning
        Cette formule commence à atteindre une asymptote autour du niveau 25 — atteindre le niveau 26 ou 27 nécessite un nombre extrêmement élevé de blocs, ce qui peut amener la plupart des joueurs à converger vers le même niveau maximum au fil du temps. Tiens-en compte lors du choix de ta courbe de progression.

    **Dériver une formule personnalisée**

    Pour construire une formule adaptée à une courbe de progression spécifique :

    1. Crée un tableau des niveaux cibles et de leurs coûts en blocs correspondants dans un tableur (par ex. Excel ou Google Sheets).
    2. Trace un graphique X/Y du tableau.
    3. Fais un clic droit sur le graphique et ajoute une courbe de tendance. Choisis le type d'approximation (linéaire, logarithmique, exponentielle, etc.) qui correspond le mieux à la courbe, puis active « Afficher l'équation sur le graphique ».
    4. Dans l'équation obtenue, remplace `blocks` par `x` et utilise-la comme valeur de `level-calc`.

    Par exemple, la progression de 50 % ci-dessus a été dérivée de cette manière et donne :

    `level-calc: 2.4661 * log(blocks) - 10.357`

    ![template](https://user-images.githubusercontent.com/4407265/212773894-6f635ed4-f337-4936-b50f-3b616b6bf041.png){: loading=lazy }
    ![template](https://user-images.githubusercontent.com/4407265/212773929-b51ae6b3-5df3-43ae-b35f-bc6fcb42d78f.png){: loading=lazy }



## Journal des modifications { #changelog }

??? note "Nouveautés dans v2.23.0"
    **Publié :** 21 février 2026

    - **Support des meubles/blocs personnalisés Oraxen et Nexo.** Level peut maintenant compter les mécaniques de meubles Oraxen et les blocs/meubles personnalisés Nexo dans le niveau de l'île. Ces intégrations sont en bêta — active-les si tu as l'un de ces plugins installé.
    - Nouveaux placeholders par bloc : `[gamemode]_island_count_<block>` (nombre d'un bloc spécifique sur l'île), `[gamemode]_island_value_<block>` (valeur d'un type de bloc), et `[gamemode]_island_limit_<block>` (limite de bloc configurée). Les clés de bloc utilisent des underscores, ex. `_island_count_minecraft_stone`.

    [Release v2.23.0](https://github.com/BentoBoxWorld/Level/releases/tag/2.23.0)

??? warning "Nouveautés dans v2.24.0 — action requise"
    **Publié :** 12 avril 2026

    - **Système de don de blocs.** Les joueurs peuvent maintenant donner des blocs de façon permanente au niveau de leur île via `/[player_command] donate` (interface) ou `/[player_command] donate hand [amount]` (don rapide depuis la main). Les points donnés sont stockés par île et rajoutés après chaque recalcul de niveau.
    - Nouveau flag de protection `ISLAND_BLOCK_DONATION` contrôlant qui peut donner. Par défaut propriétaire uniquement ; peut être étendu jusqu'au rang Membre.
    - Nouvel onglet **DONATED** dans `detail_panel.yml` montrant l'historique des dons de l'île.
    - Nouvelle variable `island_members` disponible dans la formule `level-cost` pour handicaper les équipes plus grandes.
    - Le rapport de niveau admin inclut maintenant un résumé des blocs donnés.
    - Tous les fichiers de locale migrés vers le formatage MiniMessage.
    - 🆕 Locale russe (`ru.yml`) ajoutée.
    - Correction du classement top dix sous les écritures concurrentes.
    - Les icônes de blocs pour les panneaux suspendus, les vignes et les vignes de grotte s'affichent maintenant correctement.

    🔺 **Supprime `plugins/BentoBox/addons/Level/panels/detail_panel.yml`** avant de redémarrer pour que le nouveau template d'onglet DONATED soit généré. Le fichier n'est pas écrasé lors de la mise à jour.

    🔡 **Régénère les fichiers de locale** si tu as des personnalisations — les anciens codes couleur `&` ne sont plus valides.

    [Release v2.24.0](https://github.com/BentoBoxWorld/Level/releases/tag/2.24.0)

??? note "Nouveautés dans v2.25.0"
    **Publié le :** 2026-04-26

    - **Support des blocs personnalisés CraftEngine.** Les blocs CraftEngine sont désormais comptés dans le calcul du niveau d'île. Ajoute-les dans `blockconfig.yml` avec leurs IDs namespacés (ex. `mynamespace:my_block: 50`). Requiert BentoBox 3.15.0+. CraftEngine peut être désactivé avec `disabled-plugin-hooks: [CraftEngine]` dans `config.yml`.
    - **Mot-clé `hand` localisable.** L'argument `hand` dans `/island donate` et `/island value` est désormais traduisible via la nouvelle clé de locale `island.donate.hand.keyword`. L'anglais `hand` est toujours accepté comme solution de repli.
    - 🔡 Les 16 fichiers de locale non-anglais mis à jour pour inclure les clés manquantes.
    - 🔡 La locale ukrainienne est désormais entièrement traduite.

    🔡 **Régénère les fichiers de locale** pour récupérer la nouvelle clé `island.donate.hand.keyword`.

    [Release v2.25.0](https://github.com/BentoBoxWorld/Level/releases/tag/2.25.0)

??? note "Nouveautés dans v2.26.0"
    **Publié le :** 2026-05-04

    - **Panneau de don configurable.** Le GUI de don est désormais entièrement piloté par un nouveau template `panels/donation_panel.yml`, à l'image des panneaux de valeur, de détail et du top-ten. Les administrateurs peuvent redimensionner le panneau de 1 à 6 lignes, repositionner les quatre boutons nommés (`INFO`, `CANCEL`, `PREVIEW`, `CONFIRM`), changer leurs icônes et ajouter des objets décoratifs. La grille de don remplit automatiquement toutes les cellules qui ne sont ni bordure ni bouton nommé.
    - `force-shown: [1,2,3,4]` contrôle le nombre de lignes utilisées par le panneau (1 à 6 supportées). Les quatre boutons requis sont placés selon leur `data.type`. Si le template est manquant ou si l'un des boutons requis est absent, le panneau revient à l'ancienne disposition codée en dur sur 4 lignes.
    - 🐛 Les objets décoratifs du template s'affichent maintenant réellement dans l'inventaire ; le `title:` personnalisé du panneau de don est désormais respecté ; `force-shown` est maintenant lu comme une liste (cohérent avec les autres YAMLs de panneau).
    - Pas de rupture d'API, pas de changement de locale, pas de migration `config.yml`.

    ⚙️ **Disposition du panneau de don.** Un nouveau `panels/donation_panel.yml` est livré au premier démarrage — laisse-le tel quel pour garder la disposition de 2.25.0, ou édite-le pour la personnaliser.

    [Release v2.26.0](https://github.com/BentoBoxWorld/Level/releases/tag/2.26.0)

??? warning "Nouveautés dans v2.27.0 — action requise"
    **Publié le :** 13 mai 2026

    🔺 **Requiert BentoBox 3.16.0 ou ultérieur.** Cette version relève le `api-version` dans `addon.yml` à `3.16.0` et dépend des nouveaux helpers `CraftEngineHook.getItemId` / `getItemStack`. Les versions plus anciennes de BentoBox refuseront de charger l'addon.

    - ⚙️ **Mode donations uniquement.** Nouvelle option `donations-only` dans `config.yml` (défaut `false`). Quand `true`, l'analyse de chunk par recalcul est entièrement ignorée et le niveau d'île est calculé à partir des points donnés seuls en utilisant la formule `level-calc` configurée. `/island detail` n'est pas enregistré dans ce mode et le bouton de spectateur top-ten cesse d'ouvrir le panneau de détail. Le `initialCount` stocké est ignoré au moment de `/island level`, donc basculer le mode pour un serveur avec des îles existantes ne pousse pas les joueurs à des niveaux sauvagement négatifs.
    - 💎 **`/island donate inv` — donner tout de l'inventaire.** Nouvelle sous-commande confirmable `inv` : répertorie chaque bloc donnable dans l'inventaire du joueur avec les valeurs par matériau et un total, puis sur confirmation donne tout et exécute un recalcul de niveau. Les objets sans valeur configurée et non-blocs restent dans l'inventaire. La complète onglet suggère maintenant `hand` / `inv` pour le premier arg, et le nombre d'objets tenus après `hand`.
    - 🧱 **Support des blocs personnalisés dans les menus de valeur, détail et don.** Les blocs personnalisés Oraxen, Nexo, ItemsAdder et CraftEngine ne sont plus filtrés de `/level value` ou rendus comme des icônes PAPER anonymes dans `/level detail`. La valeur et les panneaux de détail recherchent l'`ItemStack` de bloc personnalisé réel à partir du registre de chaque plugin, donc la texture/données du modèle configurées et le nom d'affichage sont préservés. `/island value hand` sur un objet personnalisé tenu signale maintenant la valeur configurée et le nom d'affichage. Les chemins de don (`/island donate hand`, `/island donate inv`, le panneau de don) acceptent les objets de bloc personnalisé et enregistrent les dons sous l'ID personnalisé.
    - 🐛 **Correction de la progression négative.** Les formules non-linéaires de `level-calc` (par ex. `3 * sqrt(blocks / level_cost)`) ne descendent plus en dessous de zéro entre les niveaux. Merci @msmith-codes!
    - ⚡ **Performance.** `tidyUp()` ne marche plus jusqu'à 10M de points linéairement sur le thread principal lors du calcul des limites de points — les analyses avant et arrière utilisent maintenant la recherche binaire (~23 itérations au lieu de millions).

    🔡 **Locales mises à jour.** Les 18 locales expédiées ont gagné de nouvelles clés `island.donate.inv.*` (`keyword`, `confirm-header`, `confirm-line`, `confirm-total`). Si tu as des fichiers de locale personnalisés dans `plugins/BentoBox/addons/Level/locales/`, copie le nouveau bloc `donate.inv` dedans ou le nouveau flux `/island donate inv` montrera des clés brutes.

    [Release v2.27.0](https://github.com/BentoBoxWorld/Level/releases/tag/2.27.0)

??? warning "Nouveautés dans v2.28.0 — action requise"
    **Publié :** 28 juillet 2026

    Compatibilité : BentoBox API 3.16.0, Minecraft 1.21.x et 26.1.x, Java 21.

    - 🔺 **Les limites de don sont appliquées de bout en bout.** Les limites de blocs définies dans [`blockconfig.yml`](#blockconfigyml) s'appliquent désormais partout où des dons interviennent. Le calcul du niveau plafonne chaque type de bloc donné à sa limite actuelle, et `/island donate hand`, `/island donate inv` ainsi que l'interface de don vérifient tous la limite en amont — l'invite de confirmation est réduite au montant réellement comptabilisé, les matériaux déjà au plafond sont ignorés, et un message clair « limites de don atteintes » remplace une invite trompeuse à 0 point. Les rapports de niveau destinés aux administrateurs plafonnent également les lignes de dons à la limite actuelle (indiquées « capped at N ») pour que leur somme corresponde au total donné.
    - **Les points donnés suivent maintenant les valeurs de blocs actuelles.** Ils sont recalculés à partir de la carte des blocs donnés en utilisant les valeurs actuelles (et spécifiques au monde) à chaque recalcul : modifier une valeur dans `blockconfig.yml` s'applique donc rétroactivement aux dons passés au lieu de reposer sur un total stocké périmé. Le montant « Actuellement donné » de l'interface de don affiche les mêmes points effectifs que ceux utilisés par le niveau.
    - La recherche des limites ignore la casse, si bien que les identifiants de blocs personnalisés à casse mixte (par exemple des objets Oraxen) se résolvent partout vers la même limite.
    - Les versions sont désormais publiées automatiquement sur CurseForge et Hangar en plus de Modrinth, et Minecraft 26.1.2 a été ajouté aux versions prises en charge.

    🔺 **Les niveaux d'île peuvent baisser après la mise à jour** sur les serveurs où des joueurs avaient donné au-delà de la limite d'un bloc : ces blocs sont maintenant exclus du calcul du niveau. C'est le comportement voulu, mais prépare-toi aux questions.

    🔡 **Traductions mises à jour.** Les 17 fichiers de langue fournis ont reçu trois nouvelles clés sous `island.donate` (`limit-reached`, `limit-notice`, `limit-reached-all`). Si tu as personnalisé des fichiers de langue dans `plugins/BentoBox/addons/Level/locales/`, ajoute-y ces clés, sinon les avertissements de limite afficheront les clés brutes.

    !!! note "Pour les utilisateurs de builds de développement"
        Le moteur expérimental de remise à zéro par chunk apparu dans les snapshots de ce cycle a été retiré avant la sortie et ne fait **pas** partie de la 2.28.0. Les utilisateurs de la version stable ne sont pas concernés.

    [Release v2.28.0](https://github.com/BentoBoxWorld/Level/releases/tag/2.28.0)

??? warning "Nouveautés dans v2.29.0 — changement de comportement"
    **Publié :** septembre 2026

    Compatibilité : BentoBox API 3.16.0, Minecraft 1.21.x et 26.1.x, Java 21.

    - 🔺 **Les morts sont maintenant suivies par île.** Level ne lit plus le compteur de morts par joueur et par monde de BentoBox lors du calcul. Une mort ne compte que si elle se produit dans l'espace propre de l'île et que le joueur en est membre ; rejoindre une équipe n'apporte rien ; les morts des membres qui quittent plus tard restent avec l'île ; la réinitialisation de l'île efface le registre. Cela corrige l'effondrement des niveaux d'équipe lorsqu'un joueur ayant un long historique de décès était invité, et l'avance lorsqu'il était expulsé. Consulte [Comment fonctionne la pénalité de mort ?](#faq).
    - ⚙️ **`sumteamdeaths` est dépréciée.** Elle est lue une fois par île pour migrer l'ancien comptage et autrement ignorée. Les niveaux existants ne changent pas lors de la mise à niveau.
    - 🔺 Les paramètres `team-join-reset` et `reset-on-new-island` du mode de jeu, et les commandes `/[admin_command] deaths`, n'influencent plus les niveaux. `counted` et `max` le font toujours.
    - Le rapport de niveau admin liste les morts par membre nommé, plus une ligne pour les morts des anciens membres et migrées.
    - 🐛 L'ouverture du panneau de détails à partir du bouton Affichage du panneau top-ten sans île ne génère plus d'erreur.
    - 🐛 Le panneau de valeur ne génère plus d'erreur sur une clé de bloc malformée lors de la construction d'une icône.
    - 🆕 Locale chinois traditionnel (`zh-TW`) ajoutée. Merci @qwe664 !

    [Release v2.29.0](https://github.com/BentoBoxWorld/Level/releases/tag/2.29.0)

??? warning "Nouveautés dans v2.30.0 — les commandes de morts admin modifient les morts de l'île"
    **Publié :** 31 octobre 2026

    Compatibilité : BentoBox API 3.16.0 (3.23.3+ requis pour les commandes de morts), Minecraft 1.21.x et 26.1.x – 26.3, Java 21.

    - 🔺 **Les commandes `/[admin_command] deaths` agissent de nouveau sur les niveaux d'île.** En 2.29.0, elles ne modifiaient que le compteur de BentoBox : un administrateur pouvait remettre un joueur à 0 mort et `/[player_command] level` affichait toujours l'ancien nombre. `set`, `add`, `remove` et `reset` s'appliquent désormais à chaque île dont le joueur est membre. Consulte [Comment fonctionne la pénalité de mort ?](#faq).
    - 🔺 **`set` et `reset` effacent les morts des anciens membres.** Exécuter l'une ou l'autre sur n'importe quel membre d'une île d'équipe efface aussi les morts laissées par d'anciens membres et les morts migrées d'avant la 2.29.0.
    - 🔺 **Nécessite BentoBox 3.23.3 ou ultérieur.** Avec un BentoBox plus ancien, Level affiche une note au démarrage et se comporte comme en 2.29.0.
    - ⚙️ Le commentaire de `deathpenalty` dans `config.yml` décrit ce fonctionnement. Le paramètre lui-même n'a pas changé.
    - Compilé et testé avec Paper 26.3 ; Minecraft 26.2 et 26.3 sont indiqués comme pris en charge.

    [Release v2.30.0](https://github.com/BentoBoxWorld/Level/releases/tag/2.30.0)

??? warning "Nouveautés dans v2.31.0 — les serveurs CaveBlock doivent modifier blockconfig.yml"
    **Publié :** 22 novembre 2026

    Compatibilité : BentoBox API 3.16.0 (3.23.3+ requis pour les commandes de morts), Minecraft 1.21.x et 26.1.x – 26.3, Java 21.

    - ⚡ **Les analyses de Level ne génèrent plus de chunks.** Une analyse ignore tout chunk qui n'a jamais été généré. Auparavant, la première analyse d'une nouvelle île CaveBlock tentait de générer toute sa zone de 2000 × 2000 blocs, dépassait le `calculation-timeout` de 5 minutes et bloquait l'analyse de toutes les autres îles. [#464](https://github.com/BentoBoxWorld/Level/pull/464)
    - ⚡ **Les chunks sont chargés en parallèle,** 100 à la fois. Sur un serveur de test, l'analyse de 2 927 chunks générés est passée de plus d'une minute à environ 10 secondes. [#465](https://github.com/BentoBoxWorld/Level/pull/465)
    - ⚙️ **Nouveau paramètre `zero-disabled-game-modes`** (vide par défaut) désactive la mise à zéro pour les modes de jeu que tu listes. Voir [config.yml](#configyml).
    - 🔺 **Nouvelles valeurs de blocs par défaut.** Dans `caveblock-world`, le terrain naturel, tous les minerais, les décorations de grottes, les colonnes de bulles, les générateurs apparus naturellement et l'obsidienne valent 0. Dans `acidisland_world`, l'obsidienne vaut 0. Les blocs issus de structures générées, comme les puits de mine, conservent leur valeur. Ces valeurs ne sont écrites que dans un **nouveau** `blockconfig.yml`.
    - 🐛 Un joueur qui demande son propre niveau pendant le délai d'attente est refusé avant l'exécution de la commande : la demande n'est donc plus comptabilisée comme une erreur d'arguments incorrects.

    🔺 **Si tu utilises CaveBlock, modifie `plugins/BentoBox/addons/Level/blockconfig.yml` avant que les joueurs n'exécutent `/cb level` :**

    1. Remplace la section `caveblock-world` sous `worlds:` par celle du [blockconfig.yml par défaut](https://github.com/BentoBoxWorld/Level/blob/master/src/main/resources/blockconfig.yml). Avec la plage de protection par défaut de 1000, les analyses ne pouvaient pas se terminer avant cette version : les îles affichent donc le niveau 0. Elles se terminent désormais et, avec les anciennes valeurs, elles comptent tout le terrain naturel de la grotte.
    2. Ajoute `CaveBlock` à `zero-disabled-game-modes` dans `config.yml`. Les îles mises à zéro avec les anciennes valeurs ont un décompte initial qui inclut le terrain naturel, ce qui tirerait les niveaux vers le bas une fois que ce terrain vaudra 0.

    Les niveaux CaveBlock et le top dix changeront dans tous les cas. L'ardoise des abîmes, les minerais, l'obsidienne et les autres blocs listés ne rapportent rien dans CaveBlock, y compris ceux posés par un joueur. Avec la mise à zéro désactivée, les blocs des structures générées déjà dans une grotte (rails, planches, barrières, coffres) commencent à compter.

    **AcidIsland (facultatif) :** ajoute `obsidian: 0` sous `acidisland_world`. Les îles perdent 10 points pour chaque bloc d'obsidienne qu'elles contiennent.

    Les autres modes de jeu ne sont pas affectés.

    [Release v2.31.0](https://github.com/BentoBoxWorld/Level/releases/tag/2.31.0)

??? warning "Nouveautés dans v2.32.0 — tops 10 de la semaine et du mois ; nécessite BentoBox 3.25.0 et Java 25"
    **Publié :** 4 décembre 2026

    Compatibilité : BentoBox API 3.25.0+, Minecraft 1.21.5 – 26.3, Java 25.

    - 🏆 **Tops 10 de la semaine et du mois.** En plus du top 10 depuis toujours, les îles sont classées selon les niveaux gagnés cette semaine et ce mois-ci : les nouveaux joueurs peuvent rivaliser avec les îles bien installées. `/[player_command] top` a des boutons Depuis toujours, Cette semaine, Semaine dernière, Ce mois-ci et Mois dernier, et `/[player_command] top last [day|week|month]` affiche le classement final d'une période terminée. Les commandes de récompense du nouveau `rewards.yml` sont lancées pour les gagnants à la fin d'une période. Voir [Tops 10 de la semaine et du mois](#weekly-and-monthly-top-tens), [`rewards.yml`](#rewardsyml) et les nouveaux placeholders. [#471](https://github.com/BentoBoxWorld/Level/pull/471), [#473](https://github.com/BentoBoxWorld/Level/pull/473)
    - 🌋 **Valeurs de blocs pour le nether et l'end.** Une entrée `worlds:` pour un monde du nether ou de l'end dans `blockconfig.yml` n'avait aucun effet. Maintenant, chaque bloc utilise la valeur du monde où il se trouve, et un nether ou un end sans entrée utilise les valeurs de son overworld. Voir [`worlds`](#blockconfigyml). [#472](https://github.com/BentoBoxWorld/Level/pull/472)
    - 💎 **Les objets ItemsAdder qu'on ne peut pas poser peuvent être donnés.** [#470](https://github.com/BentoBoxWorld/Level/pull/470)
    - 💬 **La saisie de texte utilise les demandes de BentoBox.** La recherche de valeur de bloc ouvre une boîte de dialogue si le serveur le permet, et passe par le chat sinon. Mets `island.dialogs.prompts: false` dans le `config.yml` de BentoBox pour rester dans le chat. `level.conversations.prefix` et `cancel-string` ne sont plus utilisés. [#467](https://github.com/BentoBoxWorld/Level/pull/467)
    - `plugin.yml` indique BentoBox comme dépendance : un jar mis dans `plugins/` par erreur donne donc un message clair. [#469](https://github.com/BentoBoxWorld/Level/pull/469)

    🔺 **BentoBox 3.25.0 et Java 25 sont obligatoires.** Mets d'abord BentoBox à jour.

    🔺 **Supprime `plugins/BentoBox/addons/Level/panels/top_panel.yml` et redémarre** pour avoir les nouveaux boutons du top 10, ou ajoute les boutons `PERIOD` à ta propre copie. En attendant, Level affiche un avertissement et le panneau ne montre que le classement depuis toujours.

    ⚙️ **Les nouvelles options de config** `top-ten-periods` et `top-ten-default-view` sont ajoutées automatiquement, et `rewards.yml` est créé au premier démarrage. Pour désactiver les tops 10 de la semaine et du mois, mets `top-ten-periods: []`.

    🔺 **Récompenses et permissions.** Les îles dont le propriétaire n'a pas `[gamemode].intopten`, ou qui ont été retirées avec `/[admin_command] top remove`, sont aussi exclues des tops 10 de la semaine et du mois. Avec `recipients: MEMBERS`, les commandes de récompense sont lancées une fois par membre : fais attention à celles qui donnent de l'argent ou des objets.

    ⚙️ **Les entrées du nether et de l'end dans `blockconfig.yml` sont maintenant prises en compte.** Si tu en avais ajouté avant, vérifie leurs valeurs.

    🔡 **Locales :** de nouvelles clés pour les vues du top 10 et `top last` sont ajoutées aux 18 locales fournies.

    [Release v2.32.0](https://github.com/BentoBoxWorld/Level/releases/tag/2.32.0)

!!! note "Nouveautés dans v2.33.0 — régler la valeur des blocs en jeu"
    **Publié :** 16 décembre 2026

    Compatibilité : BentoBox API 3.25.0+, Minecraft 1.21.5 – 26.4, Java 25.

    - 🧱 **Règle la valeur des blocs en jeu.** `/[admin_command] setvalue <block> <value> [world]` change la valeur d'un bloc dans `blockconfig.yml` depuis le jeu ou la console, sans modifier le fichier à la main. Sans monde, la valeur s'applique à tous les mondes et le bloc est retiré de toutes les sections de `worlds:`. Avec un monde, seule la section de ce monde change. La commande annonce ce qu'elle va faire et te demande de confirmer, et les îles utilisent la nouvelle valeur à leur prochain calcul de niveau. Nouvelle permission `[gamemode].admin.level.setvalue` (défaut : `op`). Voir [Commandes](#commandes). [#478](https://github.com/BentoBoxWorld/Level/pull/478)
    - 💎 **Les icônes ItemsAdder** des objets qu'on ne peut pas poser s'affichent de nouveau correctement dans les panneaux de valeurs et de détails. [#475](https://github.com/BentoBoxWorld/Level/pull/475)
    - 🇫🇷 **Traduction française** relue. [#477](https://github.com/BentoBoxWorld/Level/pull/477)
    - **Minecraft 26.4** est pris en charge. Ses nouveaux blocs sont ajoutés à `blockconfig.yml` avec une valeur de 1. [#476](https://github.com/BentoBoxWorld/Level/pull/476)

    🔡 **Locales :** les messages de `setvalue` sont en anglais et en français ; les autres langues les affichent en anglais.

    Aucun changement de panneau ni de `config.yml`.

    [Release v2.33.0](https://github.com/BentoBoxWorld/Level/releases/tag/2.33.0)

??? note "Nouveautés dans v2.28.1"
    **Publié :** 29 juillet 2026

    Version corrective — remplacement direct de la 2.28.0, sans changement de traduction, de configuration ni de panneau.

    - 🐛 **Le bouton de recherche du panneau des valeurs n'empile plus les invites de chat en double.** Chaque clic lançait une nouvelle conversation de 90 secondes « Veuillez saisir une valeur de recherche ». Si la première invite n'était pas visible — par exemple lorsqu'un plugin de gestion du chat comme CMI l'avalait — les joueurs cliquaient de façon répétée, empilant des conversations qui se rejouaient ensuite en spam alternant `Conversation cancelled!` et `Please enter a search value`, l'interface se rouvrant à chaque fois. La saisie de recherche vérifie désormais si une conversation est déjà en attente : le cas échéant, elle répète simplement la question au lieu d'en mettre une seconde en file.

    [Release v2.28.1](https://github.com/BentoBoxWorld/Level/releases/tag/2.28.1)

## Translations

{{ translations("Level") }}



## API

D'autres plugins peuvent accéder directement aux données du module Level. Cependant, les demandes d'addon sont toujours une bonne solution pour les plugins qui ne veulent pas utiliser trop de dépendances.

### Maven Dependency
Le module Level fournit une API pour d'autres plugins. Cela couvre Level 2.8.1 et ultérieure.

!!! note
    Ajoute la dépendance Level à ton POM.xml Maven :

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
                <artifactId>level</artifactId>
                <version>2.8.1</version>
                <scope>provided</scope>
            </dependency>
        </dependencies>
    ```
Utilise la dernière version du module Level.

Ensuite, tu peux obtenir le niveau pour un joueur en demandant au module Level une fois que tu as le monde dans lequel l'île se trouve et en confirmant que le joueur est le propriétaire d'une île dans ce monde.

Les JavaDocs pour Level peuvent être trouvés [ici](https://ci.codemc.io/job/BentoBoxWorld/job/Level/ws/target/apidocs/index.html).

### Events

=== "IslandLevelCalculatedEvent"
    !!! summary "Description"
        Événement déclenché quand le niveau du joueur est calculé.

        Lien vers la classe : [IslandLevelCalculatedEvent](https://github.com/BentoBoxWorld/Level/blob/develop/src/main/java/world/bentobox/level/events/IslandLevelCalculatedEvent.java)

    !!! question "Variables"
        - `Island island` - l'objet île.
        - `UUID targetPlayer` - id du joueur qui a calculé le niveau.
        - `Results results` - les résultats de l'île calculés.

    !!! example "Code example"
        ```java
        @EventHandler(priority = EventPriority.MONITOR)
        public void onLevelCalculated(IslandLevelCalculatedEvent event) {
            UUID user = event.getTargetPlayer();
            Island island = event.getIsland();
            Results results = event.getResults();

            // death handicap from results.
            int deathHandicap = event.getDeathHandicap();

            // the island initial level from results.
            long initialLevel = event.getInitialLevel();

            // the island level from results.
            long level = event.getLevel();

            // this will overwrite island level to 100.
            event.setLevel(100);

            // number of points required to next level
            long pointsToNextLevel = event.getPointsToNextLevel();

            // the report text from results.
            List<String> report = event.getReport();
        }
        ```

=== "TopTenPeriodEndedEvent"
    !!! summary "Description"
        Événement déclenché quand un top 10 de la semaine ou du mois se termine, avant que les commandes de rewards.yml soient lancées. Si la période s'est terminée pendant que le serveur était éteint, l'événement est déclenché au démarrage du serveur, et peut l'être de façon asynchrone.

        Lien vers la classe : [TopTenPeriodEndedEvent](https://github.com/BentoBoxWorld/Level/blob/develop/src/main/java/world/bentobox/level/events/TopTenPeriodEndedEvent.java)

    !!! question "Variables"
        - `World world` - le monde du mode de jeu.
        - `TopTenPeriod period` - `DAILY`, `WEEKLY` ou `MONTHLY`.
        - `String periodId` - la période qui s'est terminée, par ex. `2026-11` ou `2026-W48`.
        - `List<PeriodTopTen.Entry> ranking` - le top 10 final, la première place en premier. Chaque entrée contient l'ID de l'île, l'UUID du propriétaire, son nom et les niveaux gagnés.

    !!! example "Code example"
        ```java
        @EventHandler
        public void onPeriodEnded(TopTenPeriodEndedEvent event) {
            if (event.getPeriod() == TopTenPeriod.MONTHLY && !event.getRanking().isEmpty()) {
                PeriodTopTen.Entry winner = event.getRanking().get(0);
                // winner.ownerName(), winner.owner(), winner.islandId(), winner.gain()
            }
        }
        ```

=== "IslandPreLevelEvent "
    !!! summary "Description"
        Événement déclenché avant que le niveau du joueur soit calculé.

        Lien vers la classe : [IslandPreLevelEvent](https://github.com/BentoBoxWorld/Level/blob/develop/src/main/java/world/bentobox/level/events/IslandPreLevelEvent.java)

    !!! question "Variables"
        - `Island island` - l'objet île.
        - `UUID targetPlayer` - id du joueur qui a calculé le niveau.

    !!! example "Code example"
        ```java
        @EventHandler(priority = EventPriority.LOW)
        public void beforeLevelCalculated(IslandPreLevelEvent event) {
            UUID user = event.getTargetPlayer();
            Island island = event.getIsland();
        }
        ```

### Addon Request Handlers

***Cette API n'est plus nécessaire*** car le module Level est maintenant chargé en tant que plugin Bukkit, donc ses méthodes peuvent être accédées directement. Les JavaDocs pour Level peuvent être trouvés [ici](https://ci.codemc.io/job/BentoBoxWorld/job/Level/ws/target/apidocs/index.html). Si tu veux le niveau d'un joueur par exemple, tu peux l'obtenir directement à partir des méthodes de la classe LevelsManager. Cependant, cette documentation est conservée pour des raisons de compatibilité descendante.

Plus d'informations sur les handlers de demande d'addon peuvent être trouvées [ici](/en/latest/BentoBox/Request-Handler-API---How-plugins-can-get-data-from-addons/)

=== "island-level"
    !!! summary "Description"
        Retourne le niveau de l'île de ce joueur dans le monde donné.

    !!! question "Input"
        - `world-name`: String - le nom du monde.
        - `player`: UUID - l'UUID du joueur.

    !!! success "Output"
        Le niveau de l'île du joueur ou `0L` si l'entrée n'était pas valide ou si ce joueur n'a pas d'île dans ce monde.

    !!! failure
        Ce handler retournera `0L` si le `world-name` n'a pas été fourni ou si le `world-name` n'existe pas ou n'est pas un monde gamemode.

    !!! example "Code example"
        ```java
            /**
             * Returns the level of this player's island in the given world.
             * @param playerUUID UUID of the player, not null.
             * @param worldName Name of the world (Overworld) the island is in, not null.
             * @return the player's island level or {@code 0L} if the input was invalid or
             *         if this player does not have an island in this world.
             */
            public long getIslandLevel(UUID playerUUID, String worldName) {
                return (Long) new AddonRequestBuilder()
                    .addon("Level")
                    .label("island-level")
                    .addMetaData("world-name", worldName)
                    .addMetaData("player", playerUUID)
                    .request();
            }
        ```

=== "top-ten-level"
    !!! summary "Description"
        Retourne les joueurs dont l'île qu'ils possèdent est dans le Top 10 mappés au niveau de leur île.

    !!! question "Input"
        - `world-name`: String - le nom du monde.

    !!! success "Output"
        `Map<UUID, Long>` contenant les UUID des propriétaires d'îles dont l'île est dans le Top 10, mappés au niveau de leur île.

    !!! failure
        Ce handler retournera une carte vide si le `world-name` n'a pas été fourni ou si le `world-name` n'existe pas ou n'est pas un monde gamemode.

    !!! example "Code example"
        ```java
            /**
             * Returns the players whose island they own is in the Top 10 mapped to the level of their island.
             * @param worldName Name of the world (Overworld) the island is in, not null.
             * @return a Map containing the UUIDs of the island owners whose island is in the Top 10, mapped to the level of their island,
             *         or an empty map if the specified world doesn't exist or doesn't contain islands.
             */
            public Map<UUID, Long> getTopTen(String worldName) {
                return (Map<UUID, Long>) new AddonRequestBuilder()
                    .addon("Level")
                    .label("top-ten-level")
                    .addMetaData("world-name", worldName)
                    .request();
            }
        ```
