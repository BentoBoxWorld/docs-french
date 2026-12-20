# AOneBlock

Un bloc. C'est tout. C'est par là que tu commences.

Casse-le et il réapparaît en tant que quelque chose d'autre — un bloc d'herbe, un arbre, un coffre, un mob. Casse-le à nouveau. Continue. Lentement, péniblement, tu construis une île à partir de rien, en débloquant de nouvelles phases à mesure que tu progresses : Plaines, Souterrain, Océan, Jungle, Nether, et au-delà. Chaque phase apporte de nouveaux blocs, de nouveaux mobs et de nouvelles surprises. Certaines très hostiles.

**AOneBlock** est l'interprétation de BentoBox de la célèbre carte OneBlock d'**IJAminecraft** — reconstruite comme une expérience serveur multijoueur complète avec 20 phases thématiques, 15 000+ blocs de contenu, des coffres de butin de rareté variable, et suffisamment de profondeur pour que les joueurs reviennent pendant des semaines.

Créé et maintenu par [tastybento](https://github.com/tastybento).

{{ addon_description("AOneBlock") }}

## Installation

0. Installe BentoBox et exécute-le sur le serveur au moins une fois pour créer ses dossiers de données.
1. Place ce jar dans le dossier addons du plugin BentoBox.
2. Redémarre le serveur.
3. L'addon créera des mondes et un dossier de données contenant un fichier config.yml et des fichiers de configuration dans le dossier phases.
4. Arrête le serveur.
5. Modifie le fichier config.yml et les fichiers .yml du dossier phases selon tes préférences.
6. Supprime tous les mondes créés par défaut si tu as apporté des modifications qui les affecteraient.
7. Redémarre le serveur.

## Configuration

Le fichier `config.yml` principal contient les informations de base sur la configuration de l'addon du mode de jeu.

`phases` contient toutes les informations sur les phases qui seront présentes dans ton monde AOneBlock.

`panels` te permet de personnaliser certains panneaux accessibles aux utilisateurs.

### config.yml

Après que l'addon soit installé avec succès, il créera un fichier config.yml. Chaque option de ce fichier est accompagnée de commentaires les expliquant. Vérifie le fichier pour plus d'informations.
Tu peux trouver le dernier fichier config : [config.yml](https://github.com/BentoBoxWorld/AOneBlock/blob/develop/src/main/resources/config.yml)

!!! info "`island.save-every`"
    À quelle fréquence la progression de l'île est écrite dans la base de données, en blocs cassés. La progression est aussi sauvegardée à chaque changement de phase, quand un joueur se déconnecte, et à l'arrêt, donc cela ne décide que combien peut être perdu si le serveur meurt *sans* s'arrêter proprement (un crash, un `kill -9`, un forçage de redémarrage du panneau d'hébergement). Plus bas est plus sûr mais écrit plus souvent ; le minimum est `1`.

    Défaut: `10`. Les configs existantes récupèrent le défaut automatiquement.

!!! info "`island.phase-finales`"
    Indique si les phases se terminent par un combat de boss. Une phase dont le fichier comporte une section `finale:` se termine par un boss qui doit être vaincu avant que le bloc magique ne passe à la phase suivante. Règle-le sur `false` pour désactiver toutes les finales. Voir [Finales de phase](Phases.md#phase-finales-the-boss-that-ends-a-phase).

    Par défaut : `true`. Il est ajouté automatiquement aux configs existantes.

!!! info "`island.teams-disabled`"
    Désactive le système d'équipe dans les mondes AOneBlock. Les joueurs ne peuvent pas inviter, accepter d'invitations, expulser, quitter l'équipe, promouvoir, rétrograder ni changer le propriétaire de l'île. La confiance et la coopération fonctionnent toujours. Après l'avoir activé, exécute une fois `/obadmin team disbandall` pour retirer les membres d'équipe existants.

    Par défaut : `false`. Il est ajouté automatiquement aux configs existantes.

!!! info "`world.structure-settings`"
    Active ou désactive individuellement des structures vanilla dans les mondes AOneBlock, en remplaçant la liste globale `world.disabled-structures` du `config.yml` de BentoBox. La clé est l'identifiant vanilla de la structure ; `false` la désactive et `true` la force. Les structures que tu ne listes pas suivent le paramètre de BentoBox. Le générateur de vide propre à AOneBlock ne place aucune structure : cela ne compte donc qu'avec `use-own-generator: true`.

    ```yaml
    world:
      structure-settings:
        monument: false
        trial_chambers: false
    ```

    Par défaut : `{}`. Il est ajouté automatiquement aux configs existantes.

### L'index des phases — `phases_index.yml`

!!! note "L'index des phases"
    `phases_index.yml` se trouve à côté du dossier `phases` et fait autorité sur les phases qui se chargent, dans quel ordre, sur la longueur de chacune, et sur la version de Minecraft requise par chacune. Il est lu **avant** qu'aucun fichier de phase ne soit analysé, donc une phase nécessitant une version de Minecraft plus récente est ignorée sans que son YAML — ni aucun objet qu'il contient — ne soit jamais touché.

Chaque entrée de la liste `phases:` accepte ces champs :

| Champ | Signification |
|---|---|
| `file` | Nom de base du fichier de phase dans le dossier `phases`, sans `.yml`. Le fichier de coffres est `<file>_chests.yml`. |
| `section` | La clé de premier niveau dans le fichier de phase (historiquement le bloc de départ). |
| `name` | Nom d'affichage, utilisé dans les journaux et dans le panneau `/[admin_command] phases`. |
| `length` | Nombre de blocs dans la phase. |
| `enabled` | Facultatif, `true` par défaut. Mets `false` pour exclure une phase. |
| `requiredMinecraftVersion` | Facultatif. La phase est ignorée — sans occuper le moindre bloc — sur les serveurs antérieurs à cette version. |
| `addedIn` | Facultatif, répertoire livré uniquement. La version de l'addon qui a expédié en premier la phase. Utilisée une fois, lors de la mise à niveau d'un index écrit avant `shippedPhases`, pour distinguer les nouvelles phases de celles qu'un administrateur a supprimées. |

Les blocs de départ sont **calculés** : ils correspondent à la somme cumulée des longueurs des phases activées situées au-dessus, en partant de 0. Cela signifie que les phases peuvent être réordonnées librement et qu'une phase ignorée disparaît de la progression. Après la dernière phase, le décompte de blocs revient à `gotoAtEnd`.

Un `adminLengths: true` de premier niveau est écrit automatiquement la première fois que tu modifies une longueur dans `/[admin_command] phases`. À partir de ce moment, la réconciliation ne recalcule plus jamais les longueurs, donc tes valeurs survivent aux ajouts de fichiers, renommages et mises à niveau ultérieurs.

Une liste `shippedPhases` de premier niveau est également écrite automatiquement (depuis 1.28.0). Elle enregistre chaque phase que ce serveur a eu l'occasion d'être proposée par le jar de l'addon. Laisse-la en place : c'est comment AOneBlock fait la différence entre une phase que tu as supprimée exprès d'une nouvelle expédiée lors d'une mise à niveau.

#### Réconciliation { #reconciliation }

!!! note "Depuis la 1.26.1, le dossier phases fait autorité"
    L'index est réconcilié avec les fichiers réellement présents sur le disque à chaque chargement, et à chaque enregistrement depuis le panneau admin, donc ce que `/[admin_command] phases` affiche correspond à ce que ton serveur exécute réellement. Surveille dans le journal de démarrage les lignes commençant par `Phase index:` — elles indiquent exactement ce qui a été modifié.

- Une entrée dont le fichier a été **renommé d'une version de l'addon à l'autre** est repointée vers ton fichier d'après le nom de la phase, afin que la phase se charge à nouveau.
- Une entrée dont le fichier est **absent mais fourni dans le jar** est restaurée automatiquement, puisque les fichiers de `phases/` ne sont jamais écrasés.
- *(1.28.0)* Une **phase expédiée dans une version de l'addon plus récente** est ajoutée une fois, au premier démarrage après la mise à niveau, si elle n'est pas dans l'index et pas encore dans `shippedPhases`. Elle va directement après la phase qui la précède dans l'ordre expédié, même si tu as déplacé cette phase, et ses fichiers de phase et de coffre sont copiés dans `phases/`. Le journal affiche `Phase index: added new phase <name>`.
- Les **fichiers de phase personnalisés** déposés dans le dossier sont ajoutés automatiquement. Une clé numérique s'insère à son bloc de départ historique ; tout autre nom est ajouté à la fin pour que tu l'organises dans le panneau.
- Les entrées dont les fichiers ont définitivement disparu sont retirées avec un avertissement, afin que le panneau ne liste jamais des phases inexistantes.
- Quand une réparation a été nécessaire, les longueurs sont recalculées d'après les clés de bloc de départ historiques de tes fichiers, ce qui préserve la disposition que ton serveur exécutait réellement avant l'existence de l'index — sauf si `adminLengths` est défini.

!!! warning "Supprimer une phase"
    Pour retirer une phase définitivement, supprime son entrée d'index **et** ses fichiers ; parce qu'elle est déjà listée dans `shippedPhases`, elle ne reviendra pas lors de mises à niveau ultérieures. Pour simplement désactiver une phase, désactive-la dans `/[admin_command] phases`. Supprimer uniquement son entrée d'index ne fonctionne pas — la réconciliation réajoute tout fichier de phase qu'elle trouve dans le dossier.

    Un index mal formé retombe sur l'ancien chargement direct des fichiers, donc une mauvaise modification ne peut pas bloquer l'addon.

### Fichiers de configuration de phase

!!! abstract "Guide complet : [Personnalisation des phases](Phases.md)"
    Une procédure complète des fichiers de phase — ce que chaque nombre signifie, comment fonctionne le pool pondéré de bloc/mob avec des exemples travaillés, coffres, blocs personnalisés, gestion des versions, et comment construire une phase à partir de zéro.

Les fichiers de configuration pour créer les phases se trouvent dans le dossier `phases`.

Il y a deux fichiers par phase — un fichier qui contient les blocs et les mobs, et un fichier qui contient les coffres.

Le premier nombre de tout fichier est le nombre de blocs qui doivent être minés pour atteindre cette phase. C'est le numéro clé de la phase.

!!! tip "Les nombres dans les noms de fichiers de phase sont facultatifs depuis la 1.26.1"
    Les fichiers de phase personnalisés n'ont plus besoin d'un bloc de départ numérique dans le nom du fichier ni comme clé de section YAML — `desert.yml` avec une section `desert:` fonctionne. Les fichiers de coffres sont toujours appariés par nom de fichier (`<file>_chests.yml`). Les nombres dans les fichiers fournis sont historiques : avec l'index aux commandes, les valeurs de départ et de longueur du panneau font autorité. Les clés numériques restent utiles car elles indiquent à la réconciliation où un fichier se situe et quelle était sa longueur.

=== "name"
    !!! summary "Description"
        Le nom d'affichage des phases. Ce nom sera affiché dans tous les endroits où les joueurs essaient de voir une phase.

=== "icon"
    !!! summary "Description"
        L'icône de la phase n'est utilisée que dans le panel `phases`.

        L'icône est créée en utilisant [BentoBox ItemParser](https://docs.bentobox.world/en/latest/BentoBox/ItemParser/)

=== "fixedBlocks"
    !!! summary "Description"
        La section fixedBlocks permet de forcer certains blocs lorsqu'un joueur les casse. Le premier est le numéro du bloc dans la phase, puis il est suivi d'un matériau Bukkit. Le premier bloc de la phase a l'index 0, tandis que l'ajout d'un nombre plus grand que le temps d'exécution de la phase signifie qu'il ne sera pas atteint.

        Les valeurs disponibles que tu peux trouver ici : [Materials](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html)

        On te recommande d'utiliser des blocs qui ne nécessitent pas de bloc de support (comme une torche, des rails, des plantes).

    !!! example "Exemple"
        ```yaml
            0: GRASS_BLOCK
            1: GRASS_BLOCK
            2: GRASS_BLOCK
            50: SPONGE
        ```

    !!! tip "Notation CHEST_WITH_X"
        Les entrées de blocs fixes peuvent utiliser le raccourci `CHEST_WITH_X` pour placer un coffre pré-rempli avec un objet spécifique, par exemple `CHEST_WITH_WATER_BUCKET`. L'objet doit être un nom de matériau Bukkit valide.

=== "holograms"
    !!! summary "Description"
        AOneBlock utilise des hologrammes natifs pour afficher ces lignes. La première ligne affichée avant le début d'une phase se trouve dans le fichier de paramètres régionaux d'aoneblock.

        Similaire à `fixedBlocks`, `holograms` commence également par un nombre quand il doit être affiché suivi du texte affiché.

    !!! example "Exemple"
        ```yaml
            0: "&aFirst block is grass!"
            1: "&aSecond block is grass!"
            2: "&cWhat if there will be no next block?"
            3: "&aGood Luck!"
        ```

=== "biome"
    !!! summary "Description"
        `biome` est une option expérimentale. Cependant, elle change le biome uniquement pour l'emplacement du bloc « magique ».
        On te suggère donc d'utiliser l'addon Biomes qui a une option pour changer le biome sur l'île entière.
        Tu peux le faire avec les commandes de démarrage de phase qui déclencheraient le changement de biome.

=== "requiredMinecraftVersion"
    !!! summary "Description"
        Depuis la 1.26.0, une phase, un bloc isolé ou un mob isolé peut déclarer la version minimale de Minecraft dont il a besoin. Tout ce pour quoi le serveur est trop ancien est ignoré avec une simple ligne d'information dans le journal, au lieu de lever des erreurs `Tried to load invalid item` ou `ConfigurationSerialization`.

        Au niveau de la phase, la valeur va également dans `phases_index.yml`, afin que la phase puisse être ignorée avant même que son fichier ne soit analysé. Définie au niveau de la phase, celle-ci n'occupe aucun bloc sur un serveur plus ancien et les phases suivantes se décalent vers le haut.

        Les entrées individuelles de `blocks` et de `mobs` acceptent une forme d'objet avec `weight` plus leur propre `requiredMinecraftVersion`. Les fichiers de coffres sont lus objet par objet, donc un objet que ta version de serveur ne connaît pas est ignoré individuellement et le reste du coffre se charge quand même.

    !!! example "Exemple"
        ```yaml
            blocks:
              NETHERRACK: 300
              DRIED_GHAST:
                weight: 25
                requiredMinecraftVersion: '1.21.6'
        ```

=== "start-commands"
    !!! summary "Description"
        La section `start-commands` permet de définir des commandes qui seront déclenchées au démarrage d'une phase.

        Les commandes sont exécutées en tant que console sauf si la commande est préfixée par `[SUDO]`, auquel cas la commande est exécutée en tant que joueur déclenchant les commandes.

        Ces placeholders dans la chaîne de commande seront remplacés par la valeur appropriée :

        - `[island]` - Nom de l'île
        - `[owner]` - Nom du propriétaire de l'île
        - `[player]` - Le nom du joueur qui a cassé le bloc déclenchant les commandes
        - `[phase]` - le nom de cette phase
        - `[blocks]` - le nombre de blocs cassés
        - `[level]` - le niveau de ton île (Nécessite l'addon Levels)
        - `[bank-balance]` - le solde de la banque de ton île (Nécessite l'addon Bank)
        - `[eco-balance]` - solde économique du joueur (Nécessite Vault et un plugin d'économie)

    !!! example "Exemple"
        ```yaml
            start-commands:
            - 'give [player] WOODEN_AXE 1'
            - 'broadcast [player] just started OneBlock!'
            - 'obadmin biomes set [player] aoneblock_fields ISLAND!'
        ```

=== "end-commands"
    !!! summary "Description"
        La section `end-commands` permet de définir des commandes qui seront déclenchées à la fin d'une phase.

        Les commandes sont exécutées en tant que console sauf si la commande est préfixée par `[SUDO]`, auquel cas la commande est exécutée en tant que joueur déclenchant les commandes.

        Ces placeholders dans la chaîne de commande seront remplacés par la valeur appropriée :

        - `[island]` - Nom de l'île
        - `[owner]` - Nom du propriétaire de l'île
        - `[player]` - Le nom du joueur qui a cassé le bloc déclenchant les commandes
        - `[phase]` - le nom de cette phase
        - `[blocks]` - le nombre de blocs cassés
        - `[level]` - le niveau de ton île (Nécessite l'addon Levels)
        - `[bank-balance]` - le solde de la banque de ton île (Nécessite l'addon Bank)
        - `[eco-balance]` - solde économique du joueur (Nécessite Vault et un plugin d'économie)

    !!! example "Exemple"
        ```yaml
            end-commands:
            - '[SUDO]say Just finished [phase]'
        ```

=== "end-commands-first-time"
    !!! summary "Description"
        La section `end-commands-first-time` permet de définir des commandes qui seront déclenchées **uniquement la première fois** qu'un joueur complète cette phase. Celles-ci ne seront pas exécutées lors des complétions suivantes.

        Les commandes sont exécutées en tant que console sauf si la commande est préfixée par `[SUDO]`, auquel cas la commande est exécutée en tant que joueur déclenchant les commandes.

        Ces placeholders dans la chaîne de commande seront remplacés par la valeur appropriée :

        - `[island]` - Nom de l'île
        - `[owner]` - Nom du propriétaire de l'île
        - `[player]` - Le nom du joueur qui a cassé le bloc déclenchant les commandes
        - `[phase]` - le nom de cette phase
        - `[blocks]` - le nombre de blocs cassés
        - `[level]` - le niveau de ton île (Nécessite l'addon Levels)
        - `[bank-balance]` - le solde de la banque de ton île (Nécessite l'addon Bank)
        - `[eco-balance]` - solde économique du joueur (Nécessite Vault et un plugin d'économie)

    !!! example "Exemple"
        ```yaml
            end-commands-first-time:
            - 'broadcast &c&l[!] &b[player] &fhas completed the &d&n[phase]&f phase for the first time.'
        ```

=== "requirements"
    !!! summary "Description"
        La section `requirements` permet de limiter l'accès à la phase suivante jusqu'à ce que les exigences spécifiées soient remplies.
        Actuellement, il y a 5 champs d'exigence :

        - `economy-balance` - le solde économique minimum du joueur (Nécessite Vault et un plugin d'économie)
        - `bank-balance` - le solde minimum de la banque de l'île (nécessite l'addon Bank)
        - `level` - le niveau de l'île (Nécessite l'addon Levels)
        - `permission` - une chaîne de permission
        - `cooldown` - le nombre minimum de secondes qui doivent passer depuis le dernier démarrage de la phase (prévient le changement rapide de phase)

    !!! example "Exemple"
        ```yaml
            requirements:
              bank-balance: 10000
              level: 10
              permission: ready.for.battle
              cooldown: 60
        ```

=== "blocks"
    !!! summary "Description"
        La section blocks liste des matériaux Bukkit, chacun suivi d'un **poids**.

        Un poids n'est ni le nombre de blocs qui vont apparaître, ni un pourcentage : c'est la part de cette entrée dans une tombola. À chaque fois que le bloc magique est cassé, tous les poids de la phase sont additionnés et une entrée est tirée au hasard, en proportion de son poids :

        `chance d'une entrée = son poids ÷ total de tous les poids de la phase`

        Comme seul le ratio compte, `STONE: 1000, DIRT: 200` donne exactement la même chose que `STONE: 10, DIRT: 2`. Les fichiers fournis utilisent de grands nombres pour qu'on puisse ajouter une entrée rare avec un petit poids sans tout recalculer.

        Les valeurs disponibles sont ici : [Materials](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html)

        Voir [Personnaliser les phases](Phases.md#poids-les-sections-blocks-et-mobs) pour des exemples concrets et des conseils de réglage.

    !!! example "Exemple"
        ```yaml
            blocks:
              GRASS_BLOCK: 2
              STONE: 3
        ```

        Cet exemple montre qu'il y a 40% de chances de générer un bloc d'herbe tandis que 60% de chances de générer de la pierre. (2 / (2+3)) et (3 / (2+3))

    !!! tip "`CHEST` est spécial"
        Quand `CHEST` est tiré, le coffre est rempli à partir du fichier `_chests.yml` de la phase. Son poids est la chance d'obtenir *un* coffre ; la rareté est ensuite un deuxième tirage, séparé : COMMON 62 %, UNCOMMON 25 %, RARE 9 %, EPIC 4 %. Ces chances de rareté sont fixées dans le code.

=== "mobs"
    !!! summary "Description"
        La section mob répertorie les mobs qui peuvent apparaître et leur poids.
        Tu ne peux énumérer que les entités vivantes qui peuvent apparaître dans cette liste. [EntityTypes](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/entity/EntityType.html)

    !!! warning "Les mobs partagent le même pool que les blocs"
        `mobs:` n'est pas un tirage à part. Les poids des mobs s'ajoutent au **même** total que ceux de `blocks:` et `custom-blocks:` : `CHICKEN: 200` a donc exactement autant de chances de sortir qu'un bloc de poids 200, et ajouter des mobs rend chaque bloc un peu plus rare.

    !!! example "Exemple"
        ```yaml
            mobs:
              COW: 150
              SPIDER: 75
        ```

        Dans la phase Plains fournie, les poids des blocs totalisent 11450 et ceux des mobs 665 de plus, soit 12115 pour la phase. `COW: 150` représente donc 150 / 12115 = 1,2 % des blocs cassés.

=== "Custom Blocks"
    !!! summary "Description"
        Tu peux spécifier des blocs personnalisés (grâce à [@HSGamer](https://github.com/HSGamer)).
        Tu peux le faire dans les deux endroits : blocs et blocs fixes.

        Pour définir des blocs personnalisés dans la section `blocks`, tu dois ajouter un `-` avant chaque élément.
        De plus, les blocs doivent être définis avec les champs type, data et probability.

        Le champ `probability` est un **poids**, exactement comme les nombres de `blocks:` et `mobs:`, et il rejoint le même pool : `probability: 10` a autant de chances de sortir qu'un bloc de poids 10.

        Tu peux aussi laisser la section `blocks:` telle quelle, sous forme de map, et mettre les entrées personnalisées à côté dans une liste `custom-blocks:`. Elle accepte les mêmes entrées et alimente le même pool.

        Les types supportés sont :

          - `block-data`: utilise la commande `/setblock` pour placer un bloc dans le monde. Nécessite un champ `data`
          - `mob`: utilise l'API Spawn Entity pour créer l'entité demandée. Nécessite le champ `mob` et éventuellement le champ `underlying-block` (par défaut : STONE)
          - `itemsadder`: utilise l'API [ItemsAdder](https://itemsadder.devs.beer/) pour créer un bloc. Nécessite le champ `id`. Le plugin ItemsAdder doit être installé.
          - `nexo`: utilise l'API [Nexo](https://polymart.org/resource/nexo.6901) pour créer un bloc. Nécessite le champ `id`. Le plugin Nexo doit être installé.
          - `craftengine`: utilise l'API [CraftEngine](https://github.com/Xiao-MoMi/craft-core) pour créer un bloc. Nécessite le champ `id`. Le plugin CraftEngine doit être installé. Requiert BentoBox 3.15.0+.

    !!! example "Exemple"
        ```yaml
            fixedBlocks:
              0:
                type: block-data
                data: minecraft:chest[waterlogged=true]
              1: GRASS_BLOCK
              2: GRASS_BLOCK
            blocks:
              - type: block-data
                data: minecraft:chest[waterlogged=true]
                probability: 10
              - type: block-data
                data: minecraft:chest
                probability: 10
              - type: mob
                mob: ZOMBIE
                underlying-block: STONE
                probability: 5
              - type: itemsadder
                id: mypack:ruby_ore
                probability: 10
              - type: nexo
                id: mypack:custom_block
                probability: 10
              - type: craftengine
                id: mypack:custom_block
                probability: 10
              - DIRT: 10     # old syntax still works.
        ```

    !!! tip "ItemsAdder, Nexo et CraftEngine"
        Pour utiliser des blocs personnalisés d'ItemsAdder, Nexo ou CraftEngine, le plugin respectif doit être installé sur ton serveur.
        AOneBlock détecte automatiquement ces plugins au démarrage et enregistre les gestionnaires de blocs appropriés.
        Si tu configures un bloc `itemsadder`, `nexo` ou `craftengine` mais que le plugin n'est pas installé, le bloc reviendra à STONE.


Dans le fichier de coffres, il y a simplement le numéro de phase et une section coffres.

=== "chests"
    !!! summary "Description"
        Si CHEST est listé dans la section blocs, il sera rempli aléatoirement selon cette section.
        Tu peux définir autant de coffres que tu le souhaites. Le premier nombre est un numéro de coffre unique.
        Puis suit le contenu du coffre qui inclut le numéro d'emplacement et le contenu de la pile d'objets.
        Enfin, il y a la rareté du coffre, qui peut être COMMON, UNCOMMON, RARE ou EPIC. Les chances sont codées en dur avec les valeurs : 62%, 25%, 9% et 4%.

        Le meilleur moyen de définir des coffres est de le faire en jeu.
        Remplis un coffre avec le contenu que tu souhaites, puis en le regardant, entre la commande `/[admin_cmd] setchest <phase> <rarity>` où <phase> est le nom de la phase et rarity est la rareté. Utilise Tab Complete pour voir les options. Le coffre sera automatiquement ajouté au fichier oneblocks.yml et prêt à être utilisé. La suppression des coffres doit être effectuée en modifiant le fichier oneblocks.yml pour l'instant et en rechargeant l'addon.

        Sois très prudent lors de la modification des éléments du coffre et vérifie que le matériel est un véritable matériau Bukkit et épelé correctement.


### Interfaces utilisateur personnalisables

AOneBlock utilise les modèles de GUI personnalisables de BentoBox. Nous avons essayé d'être aussi simple que possible pour la personnalisation, cependant, certaines fonctionnalités nécessitent une explication.
Tu peux trouver plus d'informations sur le fonctionnement des interfaces utilisateur personnalisées BentoBox ici : [Interfaces utilisateur personnalisées](/en/latest/Tutorials/generic/Customizable-GUI/)

??? question "Comment puis-je personnaliser les interfaces utilisateur"
    Pour personnaliser les interfaces utilisateur d'Addon, tu dois avoir la version 1.10. C'est la première version qui les a implémentées. L'addon créera un nouveau répertoire sous `/plugins/BentoBox/addons/AOneBlock` avec le nom `panels`

??? question "Que fait le type de bouton `PREVIOUS`|`NEXT` ?"
    Les types de boutons PREVIOUS et NEXT permettent de créer une pagination automatique lorsque tu as plus d'îles que d'espaces dans l'interface utilisateur.
    Ces types ont des paramètres supplémentaires sous data :

    - `indexing` - indique si le bouton affichera le numéro de page.

    Exemple :
    ```yaml
        icon: tipped_arrow[potion_contents={custom_color:11546150}]
        title: aoneblock.gui.buttons.previous.name
        description: aoneblock.gui.buttons.previous.description
        data:
          type: PREVIOUS
          indexing: true
        actions:
          previous:
            click-type: LEFT
            tooltip: aoneblock.gui.tips.click-to-previous
    ```

??? question "Qu'est-ce que le type de bouton `PHASE` ?"
    Ce bouton permet aux joueurs de visualiser le nom de la phase et les exigences. Si les utilisateurs ont accès au changement de phase et qu'ils ont déjà atteint une phase, ils peuvent la sélectionner à nouveau et la rejouer.

    icon, title et description sont générés dynamiquement en fonction des propriétés de la phase. Cependant, tu peux le modifier manuellement.

    Exemple :
    ```yaml
      # icon: PLAYER_HEAD
      # title: aoneblock.gui.buttons.phase.name
      # description: aoneblock.gui.buttons.phase.description
      data:
        type: PHASE
      actions:
        select:
          click-type: LEFT
          tooltip: aoneblock.gui.tips.click-to-change
    ```


## Commandes

!!! tip
    `[player_command]` et `[admin_command]` sont des commandes qui diffèrent selon le mode de jeu que tu exécutes.

    Le fichier `config.yml` des modes de jeu contient des options qui te permettent de modifier ces valeurs.

    Par exemple, sur AOneBlock, la commande `[player_command]` par défaut est `ob`, et la commande `[admin_command]` par défaut est `oba`.

    Sache que cet addon permet de modifier les alias de commandes des joueurs dans le fichier `config.yml` de l'addon.

=== "Commandes uniques pour joueur AOneBlock"
    - `/[player_command] count` : envoie un message dans le chat sur la progression actuelle de la phase.
    - `/[player_command] phases` : ouvre une interface qui permet de visualiser et de choisir les phases.
    - `/[player_command] setcount <number>` : permet de modifier la phase actuelle où `<number>` est le numéro de démarrage de la phase.
    - `/[player_command] check` : génère des particules autour du bloc magique ou le respawn s'il a disparu pour une raison quelconque.
    - `/[player_command] bossbar` : bascule l'affichage de la barre de boss affichant la progression de la phase. (Depuis 1.21.2, nécessite `bossbar: true` dans config)
    - `/[player_command] actionbar` : bascule l'affichage de la barre d'action affichant la progression de la phase. (Depuis 1.21.2, nécessite `actionbar: true` dans config)

=== "Commandes admin"
    - `/[admin_command] sanity [<phase>]` : envoie un message si les coffres des phases (ou `<phase>`) sont corrects.
    - `/[admin_command] setcount <player> <number>` : permet de modifier la phase actuelle d'un `<player>` où `<number>` est le numéro de démarrage de la phase.
    - `/[admin_command] setchest <phase> <rarity>` : enregistre un coffre que le joueur regarde dans la section coffres de `<phase>` avec `<rarity>`.
    - `/[admin_command] phases` : ouvre l'éditeur d'ordre des phases. (Depuis 1.26.0)

    ??? tip "Utiliser l'éditeur d'ordre des phases"
        `/[admin_command] phases` affiche chaque phase dans l'ordre avec son bloc de départ calculé, sa longueur et son état. Il modifie `phases_index.yml`, et les dépôts et bascules enregistrent l'index et rechargent les phases immédiatement.

        - **Clic gauche** sur une phase pour la prendre — les autres se resserrent vers la gauche. Clique là où elle doit aller pour pousser les autres vers la droite et la déposer, ou utilise l'emplacement de dépôt en fin de liste. Clique n'importe où ailleurs, ou ferme le panneau, pour la remettre en place sans enregistrer.
        - **Clic droit** active ou désactive une phase.
        - **Maj + clic gauche** définit la longueur d'une phase (depuis la 1.26.1). Le panneau se ferme et une invite dans le chat affiche la longueur actuelle ; saisis un nombre entier pour l'appliquer, ou `cancel` pour la conserver. Une saisie invalide relance l'invite, et l'invite expire après 60 secondes. La première modification de longueur écrit `adminLengths: true` dans l'index afin que tes valeurs ne soient plus jamais recalculées.

        Les phases désactivées apparaissent en verre gris et celles verrouillées par version en barrières — les deux peuvent toujours être réordonnées. Une phase sans icône configurée utilise son premier bloc.


Par défaut, les addons du mode de jeu BentoBox sont livrés avec l'ensemble de sous-commandes par défaut, cependant, chaque addon peut introduire encore plus de sous-commandes.

[Liste complète des commandes AOneBlock](Commands)


## Permissions

!!! tip
    Le préfixe `[gamemode]` partout pour l'addon AOneBlock doit être remplacé par `aoneblock`.

=== "Permissions du joueur"
    - `aoneblock.count` - Permettre au joueur d'utiliser la commande '/[player_command] count'. Activé par défaut.
    - `aoneblock.phases` - Permettre au joueur d'utiliser la commande '/[player_command] phases'. Default OP.
    - `aoneblock.island.setcount` - Permettre au joueur d'utiliser la commande '/[player_command] setcount'. Désactivé par défaut.
    - `aoneblock.respawn-block` - Permettre au joueur d'utiliser la commande '/[player_command] check'. Activé par défaut.
    - `aoneblock.island.bossbar` - Permettre au joueur d'utiliser la commande '/[player_command] bossbar'. Activé par défaut. (Nécessite `bossbar: true` dans config)
    - `aoneblock.island.actionbar` - Permettre au joueur d'utiliser la commande '/[player_command] actionbar'. Activé par défaut. (Nécessite `actionbar: true` dans config)

=== "Permissions admin"
    - `aoneblock.admin.sanity` - Permettre au joueur d'utiliser la commande '/[admin_command] sanity'. Par défaut OP.
    - `aoneblock.admin.setchest` - Permettre au joueur d'utiliser la commande '/[admin_command] setchest'. Par défaut OP.
    - `aoneblock.admin.setcount` - Permettre au joueur d'utiliser la commande '/[admin_command] setcount'. Par défaut OP.
    - `aoneblock.admin.phases` - Permettre au joueur d'utiliser la commande '/[admin_command] phases' pour ouvrir l'éditeur d'ordre des phases. Par défaut OP. (Depuis 1.26.0)

Par défaut, les addons du mode de jeu BentoBox sont livrés avec l'ensemble de sous-permissions par défaut, cependant, chaque addon peut introduire encore plus de sous-permissions.

[Liste complète des permissions AOneBlock](Permissions)


## Drapeaux

AOneBlock introduit plusieurs drapeaux personnalisés qui contrôlent le comportement du jeu :

| Drapeau | Type | Description | Par défaut |
|------|------|-------------|---------|
| `START_SAFETY` | Paramètre mondial | Lorsqu'il est activé, les joueurs ne peuvent pas se déplacer pendant une brève période après la création d'une nouvelle île, ce qui les empêche de tomber immédiatement. La durée est définie par `starting-safety-duration` dans config. | false |
| `ONEBLOCK_BOSSBAR` | Paramètre d'île | Bascule si la barre de boss de progression de phase OneBlock est affichée pour le joueur. Disponible uniquement si `bossbar: true` est défini dans config. | true |
| `ONEBLOCK_ACTIONBAR` | Paramètre d'île | Bascule si la barre d'action de progression de phase OneBlock est affichée pour le joueur. Disponible uniquement si `actionbar: true` est défini dans config. | true |
| `MAGIC_BLOCK` | Protection | Définit le rang d'île minimum requis pour casser le bloc magique. Le rang par défaut est Coop. | COOP |


## Placeholders

L'addon AOneBlock a ses propres placeholders uniques. Ces placeholders se rapportent aux données que AOneBlock stocke.

|Placeholder|Description|Version AOneBlock|
|--- |--- |--- |
|%aoneblock_my_island_phase%|la phase de ton île|1.1.2|
|%aoneblock_my_island_count%|le nombre de blocs de ton île|1.1.2|
|%aoneblock_visited_island_phase%|la phase de l'île sur laquelle tu te tiens|1.1.2|
|%aoneblock_visited_island_count%|le nombre de blocs de l'île sur laquelle tu te tiens|1.1.2|
|%aoneblock_my_island_next_phase%|la prochaine phase de ton île|1.1.2|
|%aoneblock_visited_island_next_phase%|la prochaine phase de l'île sur laquelle tu te tiens|1.1.2|
|%aoneblock_my_island_blocks_to_next_phase%|blocs à miner jusqu'à la prochaine phase, ou "infini" s'il n'y a pas de prochaine phase|1.5.2|
|%aoneblock_visited_island_blocks_to_next_phase%|blocs jusqu'à la prochaine phase pour l'île sur laquelle tu te tiens|1.5.2|
|%aoneblock_my_island_percent_done%|pourcentage de complétion de la phase|1.5.2|
|%aoneblock_visited_island_percent_done%|pourcentage de complétion de la phase de l'île sur laquelle tu te tiens|1.5.2|
|%aoneblock_my_island_done_scale%|échelle de complétion de la phase de ton île|1.5.2|
|%aoneblock_visited_island_done_scale%|échelle de complétion de la phase de l'île sur laquelle tu te tiens|1.5.2|
|%aoneblock_my_island_lifetime_count%|le nombre de blocs de vie pour ton île|1.10.0|
|%aoneblock_visited_island_lifetime_count%|le nombre de blocs de vie de l'île sur laquelle tu te tiens|1.10.0|

Par défaut, les addons du mode de jeu BentoBox sont livrés avec [l'ensemble de placeholders par défaut](../../BentoBox/Placeholders), cependant, chaque addon peut introduire encore plus de placeholders.

[Liste complète des placeholders AOneBlock](Placeholders)

## FAQ

??? question "Peux-tu ajouter une fonctionnalité X ?"
    Ajoute-la à la liste [ici](https://github.com/BentoBoxWorld/AOneBlock/issues).

??? question "J'ai un bug, où dois-je le signaler ?"
    Ajoute-le à la liste [ici](https://github.com/BentoBoxWorld/AOneBlock/issues).

??? question "Quelles phases y a-t-il ?"
    Il y a 21 phases fournies, dans cet ordre : Plains, Underground, Winter, Ocean, Jungle, Swamp, Dungeon, Desert, The Nether, Plenty, Desolation, Deep Dark, The End, Lush Caves, Dripstone Caves, Mangrove Swamp, Meadow, Cherry Grove, Jagged Peaks, Sulfur Caves et Dappled Forest.

    Chaque phase propose un ensemble de blocs, d'objets et de mobs appropriés pour l'environnement. Depuis la 1.29.0, chaque phase fournie se termine aussi par son propre boss ; voir [Finales de phase](Phases.md#phase-finales-the-boss-that-ends-a-phase).

    Sulfur Caves nécessite Minecraft 26.2 ou une version ultérieure, et Dappled Forest nécessite Minecraft 26.3 ou une version ultérieure. Sur les serveurs plus anciens, ils sont ignorés et ne prennent pas de blocs, donc la phase précédente s'étend jusqu'au point de bouclage à la place. Tu peux réordonner, désactiver et redimensionner les phases toi-même avec `/[admin_command] phases`, et ajouter tes propres fichiers de phase dans le dossier `phases`.

??? question "Combien de blocs y a-t-il dans toutes les phases ?"
    16 000 blocs avec les phases fournies sur un serveur Minecraft 26.3+, 15 500 sur 26.2 (pas de Dappled Forest), ou 15 000 sur les serveurs plus anciens (pas de Sulfur Caves non plus).

??? question "Que se passe-t-il après la dernière phase ?"
    Les phases se répètent — le décompte de blocs revient à la valeur `gotoAtEnd` de `phases_index.yml`, qui est 0 par défaut.

??? question "Pourquoi je ne cesse de tomber et de mourir !"
    Il y a des astuces pour survivre, mais c'est peut-être difficile ! Tu dois construire des défenses.

??? question "Pourquoi certains blocs s'apparaissent plus fréquemment que d'autres ?"
    C'est comme ça ! Tu peux définir la probabilité relative dans les fichiers de configuration du dossier phases.

??? question "Comment sais-je quel est le bloc magique ?"
    Frappe-le et il libérera des particules vertes.

??? question "Mon bloc magique n'est plus là ! Comment en obtenir un autre ?"
    Tu devras placer un bloc là. Dans le pire des cas, tue-toi et un sera généré.

??? question "Mon bloc magique est liquide ! Comment puis-je le miner ?"
    Utilise un seau.

??? question "Comment empêcher les visiteurs de miner les blocs magiques d'autres joueurs ?"
    Cette option existe déjà — tu n'as pas besoin d'un nouveau paramètre de configuration. Si les visiteurs minent le bloc de quelqu'un d'autre, le propriétaire de cette île a défini les paramètres de protection `Casser des blocs` et `Bloc magique` pour le permettre. La correction est de réinitialiser ces paramètres dans le monde, puis de masquer les icônes afin que les propriétaires ne puissent pas les réactiver.

    Fais ces étapes **dans cet ordre**, sinon l'étape 3 annulera l'étape 1.

    **1. Définir les valeurs par défaut pour les nouvelles îles**

    Exécute `/oba settings` et ouvre l'onglet **Paramètres par défaut de l'île** (l'icône de briques en pierre craquelée). Clic gauche `Casser des blocs` et `Bloc magique` jusqu'à ce que les deux lisent **Membre**. Cela sauvegarde automatiquement dans le `config.yml` d'AOneBlock.

    **2. Recharger**

    Exécute `/bbox reload`, ou redémarre le serveur.

    **3. Appliquer ces valeurs par défaut à toutes les îles existantes**

    ```
    /oba resetflags BREAK_BLOCKS
    /oba resetflags MAGIC_BLOCK
    ```

    Confirme chacune. Cela réécrit ce que chaque île a actuellement avec le défaut que tu as défini à l'étape 1, donc cela doit venir après l'étape 1.

    **4. Masquer les paramètres afin que les propriétaires ne puissent pas les changer en arrière**

    Comme un Op, tiens-toi sur une île, exécute `/ob settings`, et SHIFT-CLIC GAUCHE `Casser des blocs` et `Bloc magique`. Chacune gagne un Malédiction du Vanissement luisant, ce qui signifie qu'elle est maintenant cachée. Les Ops la voient toujours ; tous les autres n'ont plus l'icône dans leur panneau du tout.

    Chaque île refusera maintenant à quiconque en dessous du rang Membre de casser des blocs, y compris le bloc magique, et les joueurs ne peuvent pas le changer.

    !!! tip
        SHIFT-CLIC GAUCHE masque *n'importe quel* paramètre de protection de cette manière, par monde, et la liste cachée est sauvegardée dans la configuration du mode de jeu. SHIFT-CLIC GAUCHE un paramètre caché à nouveau pour le ramener.

??? question "Quels mobs peuvent apparaître ?"
    Chaque phase a un ensemble différent de mobs qui peuvent apparaître. Sois prudent car ils pourraient te faire tomber ! Si tu écoutes attentivement, tu peux entendre des mobs hostiles arriver.

??? question "Je n'ai aucune chance de réagir à l'apparition de mobs hostiles !"
    Sois préparé. Écoute attentivement quand tu mines un bloc et tu entendras les mobs hostiles arriver avant qu'ils n'apparaissent. Si tu es dans une phase hostile, attends-toi à des mobs et construis des défenses pour te protéger. Tu peux miner un bloc à une distance assez éloignée.

??? question "Quand les mobs apparaissent, mes défenses sont détruites ! Pourquoi ?"
    Les mobs font de la place pour apparaître. S'il y a quelque chose en travers, il sera cassé et lâché. Tu devras construire en conséquence.

??? question "Les coffres apparaissent-ils ?"
    Oui. Les coffres apparaissent avec des objets aléatoires de la phase actuelle. Il existe des coffres common, uncommon, rare et epic. Les coffres avec des paillettes sont bons.

??? question "Est-il possible d'atteindre le Nether ou l'End sur cette carte ?"
    Le Nether vanilla existe par défaut mais il n'y a pas de monde End.

    Cependant, BentoBox est personnalisable, et tu peux activer les îles du nether et le monde de fin dans le fichier de configuration d'AOneBlock.

    Sache que le bloc magique est situé uniquement dans le monde principal.

??? question "Que se passe-t-il à la fin d'une phase ?"
    Depuis AOneBlock 1.29.0, quand le dernier bloc d'une phase est miné, le bloc magique se scelle et un boss surgit dessus. La phase suivante ne commence pas tant que le boss n'est pas mort. Si tout le monde meurt ou s'en va, le boss se retire, et frappe le bloc magique l'invoque de nouveau.

    Les serveurs mis à niveau depuis une version plus ancienne n'ont pas de boss tant qu'un administrateur n'a pas ajouté de section `finale:` à leurs fichiers de phase. Voir [Finales de phase](Phases.md#phase-finales-the-boss-that-ends-a-phase).

??? question "Quel est l'objectif final ?"
    C'est ce que tu veux que ce soit !

??? question "Comment utiliser les hologrammes ?"
    AOneBlock utilise [Holographic Displays](https://dev.bukkit.org/projects/holographic-displays) pour les hologrammes si tu utilises la version 1.12.3 et antérieure.
    Tu dois installer ce plugin pour utiliser les sections d'hologrammes !

    Cependant, depuis la version 1.13 et Minecraft 1.19.4, tu n'as besoin d'aucun plugin supplémentaire pour les hologrammes. Ils seront affichés en utilisant Minecraft Text Entity.

    Le texte de l'hologramme accepte les codes de couleur hérités `&`, les couleurs hex `&#RRGGBB` et les balises MiniMessage (gradients inclus) — les formes hex et MiniMessage depuis 1.27.0. Voir [Personnalisation des phases](Phases.md#holograms).

??? question "Dois-je utiliser l'addon Levels ?"
    C'est à toi de décider, mais si tu le fais, sache que les niveaux pourraient devenir très élevés car les joueurs ont un bloc infini.
    Je préfère ne pas l'utiliser et utiliser à la place l'addon Likes.


## Traductions

{{ translations("AOneBlock") }}

## Api

Les plugins peuvent utiliser directement l'API d'AOneBlock.

Tu as juste besoin d'ajouter AOneBlock à ton projet en tant que dépendance. Tu peux utiliser Maven pour cela :

```xml
<dependency>
    <groupId>world.bentobox</groupId>
    <artifactId>aoneblock</artifactId>
    <version>1.10.0</version>
    <scope>provided</scope>
</dependency>
```

L'addon AOneBlock stocke les données dans un tableau de base de données séparé.

=== "OneBlockIslands"
    !!! summary "Description"
        OneBlockIslands stocke toutes les informations sur la progression des îles à travers les phases.

        Lien vers le code source : [OneBlockIslands](https://github.com/BentoBoxWorld/AOneBlock/blob/develop/src/main/java/world/bentobox/aoneblock/dataobjects/OneBlockIslands.java)

    !!! question "Variables"
        - "uniqueId": l'ID unique de l'île. Il est égal à l'ID unique de l'île.
        - "blockNumber": le numéro de bloc cassé actuel.
        - "lifetime": le nombre total de blocs cassés.
        - "phaseName": le nom de la phase actuelle.
        - "hologram": le texte hologramme qui est affiché.

    !!! example "Exemple de code"
        Pour accéder à ces données, tu dois accéder à l'addon AOneBlock. Il peut y avoir plusieurs façons, mais l'exemple ci-dessous montre une manière générique accessible de partout.

        ```java
        public void accessToAOneBlockData(@NonNull Island island) {
           BentoBox.getInstance().getAddonsManager().<AOneBlock>getAddonByName("AOneBlock").ifPresent(aOneBlock -> {
                OneBlockIslands oneBlockData = aOneBlock.getOneBlocksIsland(island);

                String islandUniqueId = oneBlockData.getUniqueId();
                int brokenBlocks = oneBlockData.getBlockNumber();
                long lifetimeBlocks = oneBlockData.getLifetime();
                String phase = oneBlockData.getPhaseName();
                String hologram = oneBlockData.getHologram();
           });
        }
        ```

### Événements { #events }

AOneBlock a quelques événements personnalisés qui ne sont appelés que dans AOneBlock. Mais les événements du mode de jeu BentoBox sont toujours déclenchés dans AOneBlock.

=== "BlockClearEvent"
    !!! summary "Description"
        Cet événement est déclenché avant qu'une entité ne soit générée. Il contient une liste de blocs qui seront supprimés ou remplacés par de l'eau.

        Peut être annulé.

        Lien vers la classe : [BlockClearEvent](https://github.com/BentoBoxWorld/AOneBlock/blob/develop/src/main/java/world/bentobox/aoneblock/events/BlockClearEvent.java)

    !!! question "Variables"
        - `Entity entity` - l'entité qui est générée.
        - `List<Block> airBlocks` - la liste des blocs qui seront remplacés par de l'air.
        - `List<Block> waterBlocks` - la liste des blocs qui seront remplacés par de l'eau.
        - `boolean cancelled` - le booléen qui indique si l'événement est annulé.

    !!! example "Exemple de code"
        ```java
        @EventHandler(priority = EventPriority.MONITOR)
        public void onBlockClear(BlockClearEvent event) {
            Entity entity = event.getEntity();
            List<Block> airBlocks = event.getAirBlocks();
            List<Block> waterBlocks = event.getWaterBlocks();

            boolean cancelled = event.isCancelled();
        }
        ```

=== "MagicBlockEntityEvent"
    !!! summary "Description"
        Cet événement est déclenché après qu'une entité soit générée. Il contient simplement les informations de base sur l'entité générée.

        Lien vers la classe : [MagicBlockEntityEvent](https://github.com/BentoBoxWorld/AOneBlock/blob/develop/src/main/java/world/bentobox/aoneblock/events/MagicBlockEntityEvent.java)

    !!! question "Variables"
        - `EntityType entityType` - le type d'entité qui est généré.
        - `@NonNull Island island` - l'île où l'entité est invoquée
        - `@Nullable UUID playerUUID` - l'ID utilisateur qui a déclenché la génération d'entité. Peut être Null.
        - `@NonNull Block block` - l'emplacement du bloc magique.

    !!! example "Exemple de code"
        ```java
        @EventHandler(priority = EventPriority.MONITOR)
        public void onMagicBlockEntity(MagicBlockEntityEvent event) {
            EntityType entityType = event.getEntityType();

            Island island = event.getIsland();
            UUID playerUUID = event.getPlayerUUID();
            Block block = event.getBlock();
        }
        ```

=== "MagicBlockEvent"
    !!! summary "Description"
        Cet événement est déclenché après qu'un bloc magique soit cassé.

        Lien vers la classe : [MagicBlockEvent](https://github.com/BentoBoxWorld/AOneBlock/blob/develop/src/main/java/world/bentobox/aoneblock/events/MagicBlockEvent.java)

    !!! question "Variables"
        - `@Nullable ItemStack tool` - l'outil qui a cassé le bloc magique.
        - `@NotNull Material nextBlockMaterial` - le matériau du prochain bloc magique.
        - `@NonNull Island island` - l'île où le bloc est invoqué.
        - `@Nullable UUID playerUUID` - l'ID utilisateur qui a cassé le bloc magique. Peut être Null.
        - `@NonNull Block block` - l'emplacement du bloc magique.

    !!! example "Exemple de code"
        ```java
        @EventHandler(priority = EventPriority.MONITOR)
        public void onMagicBlock(MagicBlockEvent event) {
            ItemStack tool = event.getTool();
            Material nextBlockMaterial = event.getNextBlockMaterial();

            Island island = event.getIsland();
            UUID playerUUID = event.getPlayerUUID();
            Block block = event.getBlock();
        }
        ```

=== "MagicBlockPhaseEvent"
    !!! summary "Description"
        Cet événement est déclenché après qu'une nouvelle phase ait commencé.

        Lien vers la classe : [MagicBlockPhaseEvent](https://github.com/BentoBoxWorld/AOneBlock/blob/develop/src/main/java/world/bentobox/aoneblock/events/MagicBlockPhaseEvent.java)

    !!! question "Variables"
        - `String phase` - le nom de la nouvelle phase.
        - `String oldPhase` - le nom de la phase précédente.
        - `int blockNumber` - le numéro de bloc au démarrage de la nouvelle phase.
        - `@NonNull Island island` - l'île où le bloc est invoqué.
        - `@Nullable UUID playerUUID` - l'ID utilisateur qui a cassé le bloc magique. Peut être Null.
        - `@NonNull Block block` - l'emplacement du bloc magique.

    !!! example "Exemple de code"
        ```java
        @EventHandler(priority = EventPriority.MONITOR)
        public void onMagicBlockPhase(MagicBlockPhaseEvent event) {
            String phase = event.getPhase();
            String oldPhase = event.getOldPhase();
            int blockNumber = event.getBlockNumber();

            Island island = event.getIsland();
            UUID playerUUID = event.getPlayerUUID();
            Block block = event.getBlock();
        }
        ```

=== "PhaseFinaleStartEvent"
    !!! summary "Description"
        Ajouté dans AOneBlock 1.29.0. Cet événement est déclenché quand une [finale de phase](Phases.md#phase-finales-the-boss-that-ends-a-phase) est sur le point de commencer, avant que le boss n'apparaisse. Il est annulable : l'annuler supprime le combat, si bien qu'aucun boss n'apparaît et que l'île passe à la phase suivante.

        Lien vers la classe : [PhaseFinaleStartEvent](https://github.com/BentoBoxWorld/AOneBlock/blob/develop/src/main/java/world/bentobox/aoneblock/events/PhaseFinaleStartEvent.java)

    !!! question "Variables"
        - `String phase` - le nom de la phase qui se termine.
        - `PhaseFinale finale` - la définition de la finale dans le fichier de phase.
        - `@NonNull Island island` - l'île où la finale se produit.
        - `@Nullable UUID playerUUID` - le joueur qui a déclenché la finale. Peut être Null.
        - `@NonNull Block block` - le bloc magique.

    !!! example "Exemple de code"
        ```java
        @EventHandler(priority = EventPriority.NORMAL, ignoreCancelled = true)
        public void onFinaleStart(PhaseFinaleStartEvent event) {
            if (event.getPhase().equals("Plains")) {
                // No boss at the end of Plains
                event.setCancelled(true);
            }
        }
        ```

=== "PhaseFinaleEndEvent"
    !!! summary "Description"
        Ajouté dans AOneBlock 1.29.0. Cet événement est déclenché quand une finale de phase se termine, soit parce que le boss a été vaincu, soit parce qu'il est parti (tout le monde est mort ou s'en est allé, ou le boss a été retiré).

        Lien vers la classe : [PhaseFinaleEndEvent](https://github.com/BentoBoxWorld/AOneBlock/blob/develop/src/main/java/world/bentobox/aoneblock/events/PhaseFinaleEndEvent.java)

    !!! question "Variables"
        - `String phase` - le nom de la phase qui se termine.
        - `boolean defeated` - vrai si le boss a été vaincu, faux si le combat a été abandonné.
        - `boolean firstTime` - vrai si c'est la première fois que l'île vainc ce boss.
        - `@NonNull Island island` - l'île où la finale s'est produite.
        - `@Nullable UUID playerUUID` - le joueur qui a tué le boss. Peut être Null.
        - `@NonNull Block block` - le bloc magique.

    !!! example "Exemple de code"
        ```java
        @EventHandler(priority = EventPriority.MONITOR)
        public void onFinaleEnd(PhaseFinaleEndEvent event) {
            if (event.isDefeated() && event.isFirstTime()) {
                String phase = event.getPhase();
                Island island = event.getIsland();
            }
        }
        ```

## Journal des modifications

??? warning "Nouveautés dans v1.23.0 — mise à jour de locale et configuration requise"
    **Publié :** 11 avril 2026

    - **Support des blocs personnalisés Nexo.** AOneBlock supporte maintenant les blocs personnalisés [Nexo](https://github.com/Nexo-MC/Nexo) dans les définitions de phase (en plus du support existant pour ItemsAdder). Définis-les avec `type: nexo` et un champ `id` dans ta configuration de phases.
    - **Support des couleurs HEX / MiniMessage dans la barre d'action.** Le texte de `/ob actionbar` affiche maintenant correctement les couleurs HEX et le formatage MiniMessage complet.
    - 🔡 Locale russe mise à jour au format MiniMessage avec corrections grammaticales.
    - Plusieurs corrections de bugs de locale et traduction pour la barre d'action.

    🔺 **Le support Nexo est une nouvelle option de configuration.** Si tu utilises Nexo, ajoute des entrées de type Nexo à tes fichiers de phase `.yml`.

    🔡 **Régénère les fichiers de locale** si tu as des personnalisations.

    [Release v1.23.0](https://github.com/BentoBoxWorld/AOneBlock/releases/tag/1.23.0)

??? warning "Nouveautés dans v1.24.0 — requiert BentoBox 3.15.0"
    **Publié le :** 2026-04-26

    - **Support des blocs personnalisés CraftEngine.** Les phases peuvent désormais générer des blocs [CraftEngine](https://github.com/Xiao-MoMi/craft-core) en utilisant `type: craftengine` dans les définitions de phase. Requiert BentoBox 3.15.0+.
    - **Particules de coffre configurables par rareté.** Le type et la couleur des particules affichées au-dessus des coffres UNCOMMON/RARE/EPIC sont désormais configurables dans `config.yml` sous `world.chest-particles`. Définis une particule sur `NONE` pour la désactiver.
    - **Notation `CHEST_WITH_X` pour les blocs fixes.** Les `fixedBlocks` de phase acceptent désormais les entrées `CHEST_WITH_<ITEM>` pour placer un coffre pré-rempli avec cet objet (ex. `CHEST_WITH_WATER_BUCKET`).
    - **`OBSIDIAN_SCOOPING` désactivé par défaut.** Les nouvelles installations ont ce drapeau défini sur `false`. Les serveurs existants avec un paramètre explicite ne sont pas affectés.
    - 🔡 Valeurs par défaut des placeholders pour les joueurs sans île : `%aoneblock_my_island_phase%`, `%aoneblock_my_island_count%` et `%aoneblock_my_island_percent_done%` retournent désormais `Unknown`, `0` et `0%` au lieu de chaînes vides.

    🔺 **Requiert BentoBox 3.15.0 ou supérieur** — cette version ne se chargera pas avec des versions antérieures de BentoBox.

    ⚙️ **Nouvelle section de config** `world.chest-particles` — copie depuis le dernier `config.yml` si tu souhaites des effets de particules configurables.

    🔡 **Régénère les fichiers de locale** pour récupérer les nouvelles clés.

    [Release v1.24.0](https://github.com/BentoBoxWorld/AOneBlock/releases/tag/1.24.0)

??? note "Nouveautés dans v1.25.0"
    **Publié le :** 2026-05-03

    - **Nid d'abeilles peuplé dans Plenty.** La phase Plenty fait désormais apparaître un `bee_nest` (3 abeilles à l'intérieur, `honey_level=0`) à la même densité que les autres objets de miel, comblant la lacune de longue date sur l'élevage du miel.
    - **Resync client du bloc magique après tirage de mob.** Quand le bloc magique tirait un mob, l'événement de cassure annulé laissait le bloc transparent côté client jusqu'à la prochaine resync de chunk. L'état du bloc est maintenant renvoyé au joueur immédiatement.
    - 🐛 **Correctif d'ordre de démarrage CraftEngine.** Le `onEnable` d'`AOneBlock` s'exécute avant que CraftEngine ne peuple son registre de blocs, ce qui provoquait auparavant une avalanche de fausses erreurs `Bad custom block`. Le parseur de blocs fait désormais confiance à une déclaration explicite `type: craftengine` au chargement de la config, et valide l'ID au moment du placement.
    - 🐛 **Validation plus stricte de l'ID de bloc CraftEngine au chargement.** Les IDs vides et ceux qui n'ont pas la forme `namespace:key` sont désormais rejetés au chargement de la config au lieu d'être silencieusement acceptés et d'échouer plus tard.
    - 🐛 **Les particules de coffre configurables ne plantent plus sur les types non `DUST`.** Les types de particules dont le type de données n'est pas `Void` (par ex. `ITEM`, `BLOCK`, `ENTITY_EFFECT`) lançaient une `IllegalArgumentException`. Elles sont maintenant détectées, journalisées en avertissement et ignorées. `DUST` et les particules à données void (par ex. `FLAME`) fonctionnent comme avant.

    🔺 Si tu veux le nouveau nid d'abeilles, copie la nouvelle entrée dans ton `phases/8500_plenty.yml` (ou supprime le dossier phases pour qu'il se régénère) — les fichiers de phase personnalisés ne sont pas écrasés à la mise à jour.

    [Release v1.25.0](https://github.com/BentoBoxWorld/AOneBlock/releases/tag/1.25.0)

??? note "Nouveautés dans v1.25.1"
    **Publié :** 3 juillet 2026

    Version de correction de bugs — remplaçable direct, pas de modification de configuration ou de locale.

    - 🐛 **Les minions mineur peuvent à nouveau casser le bloc magique.** Casser le bloc magique avec un Miner minion de JetsMinions levait une `NullPointerException` et laissait le bloc manquant jusqu'à sa restauration manuelle avec `/ob respawnblock`. Le chemin de cassure du minion ne passe plus la vérification de protection du bloc magique réservée au joueur qui causait le crash, donc le bloc se recycle et réapparaît comme prévu. Cette régression était présente depuis 1.22.0.
    - 🐛 **Les placeholders `my_island_*` corrigés pour les membres d'équipe en visite.** Quand un joueur appartenant à une équipe visitait une autre île, les placeholders `my_island_*` se résolvaient aux données d'équipe de l'île visitée au lieu de sa propre île. Ils se résolvent maintenant toujours à l'île propre du joueur.

    [Release v1.25.1](https://github.com/BentoBoxWorld/AOneBlock/releases/tag/1.25.1)

??? note "Nouveautés dans v1.25.2"
    **Publié :** 18 juillet 2026

    Version de correction de bugs — remplaçable direct, pas de modification de configuration ou de locale.

    - 🐛 **Exploit de récompenses infinies avec Jobs Reborn corrigé.** Quand le drapeau `MAGIC_BLOCK` empêchait un joueur de casser le bloc magique, les plugins qui écoutent les cassures de blocs — comme Jobs Reborn — voyaient tout de même la cassure comme réussie et versaient les récompenses. Comme le bloc réapparaît instantanément, un visiteur pouvait miner indéfiniment le même bloc de valeur pour obtenir des récompenses de métier infinies. La cassure refusée est désormais annulée avant que les autres plugins ne la traitent.
    - 🐛 **`actionbar: false` désactive désormais réellement la barre d'action.** Si la barre de boss était activée, l'affichage de progression dans la barre d'action continuait à apparaître même avec `actionbar: false`, et l'inverse s'appliquait à la barre de boss. Les deux paramètres sont désormais respectés, et les affichages de progression ne sont plus mis à jour deux fois par cassure de bloc lorsque les deux sont activés.

    [Release v1.25.2](https://github.com/BentoBoxWorld/AOneBlock/releases/tag/1.25.2)

!!! warning "Nouveautés dans v1.26.0 — l'index des phases (à vérifier après la mise à niveau)"
    **Publié :** 20 juillet 2026

    Ajoute la phase Sulfur Caves pour les serveurs Minecraft 26.2 et — parce que livrer une phase réservée à la 26.2 dans un addon qui fonctionne aussi sur les serveurs 1.21.x demandait une véritable gestion des versions — introduit l'index des phases qui contrôle quelles phases se chargent, dans quel ordre et sur quelles versions de serveur. Compatibilité : API BentoBox 3.15.0+ · Minecraft 1.21.5 ou version ultérieure · Java 21.

    - **Phase Sulfur Caves.** Une nouvelle phase à l'emplacement 15000 : du soufre et du cinabre en couches parmi les blocs souterrains habituels, avec des Sulfur Cubes, des araignées des cavernes et compagnie aux poids d'apparition du wiki, ainsi que des coffres thématiques pouvant contenir le disque de musique *Bounce*. Le point de bouclage de fin de partie passe de 15000 à 15500. La phase déclare `requiredMinecraftVersion: '26.2'`, donc elle apparaît automatiquement sur les serveurs 26.2+ et est ignorée avec une simple ligne d'information sur les plus anciens — Jagged Peaks s'étend simplement jusqu'au point de bouclage à la place.
    - 🔺 **Nouveau `phases_index.yml`.** Il fait désormais autorité sur l'ordre des phases, leur longueur, leur état d'activation et la version de Minecraft requise. Les blocs de départ correspondent à la somme cumulée des longueurs au-dessus, donc les phases peuvent être déplacées librement et une phase ignorée disparaît de la progression. L'index est lu **avant** qu'aucun fichier de phase ne soit analysé, ce qui élimine les traces d'appel `Tried to load invalid item` et `ConfigurationSerialization` que les objets de versions plus récentes provoquaient sur les serveurs plus anciens. Voir la section Configuration ci-dessus.
    - **Blocs, mobs et objets de coffres soumis à une version.** Les fichiers de coffres sont désormais lus objet par objet, donc un objet que cette version de serveur ne connaît pas est ignoré avec une seule ligne de journal et le reste du coffre se charge. Les entrées de blocs et de mobs acceptent une forme d'objet avec un `requiredMinecraftVersion` propre à chaque entrée.
    - 🔡 **Nouveau panneau `/[admin_command] phases`** (permission `aoneblock.admin.phases`, OP par défaut) pour réordonner, insérer et activer/désactiver les phases en les faisant glisser par clics dans un panneau d'inventaire.

    🔺 **Un `phases_index.yml` est généré au premier démarrage** à partir des fichiers de phase de ton dossier de données, et à partir de là, il contrôle l'ordre et les longueurs des phases. Cela vaut une vérification rapide après le premier démarrage, surtout si tu as modifié des phases à la main. Un index mal formé retombe sur l'ancien chargement direct des fichiers, donc rien ne peut se bloquer.

    🔺 **Les installations existantes ne reçoivent pas automatiquement les nouveaux fichiers de phase.** Les fichiers de `addons/AOneBlock/phases/` ne sont jamais écrasés. En 1.26.0, tu devais copier toi-même `15000_sulfur_caves.yml` et `15000_sulfur_caves_chests.yml` depuis le jar ; à partir de la 1.26.1, la réconciliation les restaure pour toi.

    🔡 **De nouvelles clés de locale** ont été ajoutées pour l'éditeur d'ordre des phases — régénère ou mets à jour les fichiers de locale traduits.

    [Release v1.26.0](https://github.com/BentoBoxWorld/AOneBlock/releases/tag/1.26.0)

!!! warning "Nouveautés dans v1.26.1 — le dossier phases fait désormais autorité"
    **Publié :** 21 juillet 2026

    Une version de correction pour l'index des phases de la 1.26.0. En 1.26.0, les serveurs en cours de mise à niveau recevaient le `phases_index.yml` *d'origine*, qui référence les noms de fichiers du jar actuel — mais les dossiers `phases/` existants contiennent des dispositions plus anciennes ou personnalisées. Des phases échouaient silencieusement à se charger, Sulfur Caves n'apparaissait jamais sur les serveurs mis à niveau, et `/[admin_command] phases` affichait une configuration prédéfinie au lieu de la réalité du serveur.

    - 🔺 **Index des phases auto-réparateur.** L'index est désormais réconcilié avec le dossier `phases/` à chaque chargement et à chaque enregistrement depuis le panneau : les entrées renommées d'une version de l'addon à l'autre sont repointées vers ton fichier d'après le nom de la phase, les entrées absentes mais fournies dans le jar sont restaurées (donc Sulfur Caves apparaît sur les serveurs 26.2 mis à niveau), les fichiers de phase personnalisés sont ajoutés automatiquement, et les entrées dont les fichiers ont définitivement disparu sont retirées avec un avertissement. Là où une réparation a été nécessaire, les longueurs sont recalculées d'après les clés de bloc de départ historiques de tes fichiers, ce qui préserve la disposition que ton serveur exécutait réellement.
    - 🔡 **Définir les longueurs de phase dans le panneau.** Maj + clic gauche sur une phase pour définir sa longueur via une invite dans le chat. La première modification de longueur écrit `adminLengths: true` dans `phases_index.yml`, après quoi la réconciliation ne recalcule plus jamais les longueurs.
    - **Les nombres dans les noms de fichiers de phase sont désormais facultatifs.** Un `desert.yml` personnalisé avec une section `desert:` fonctionne ; les fichiers de coffres sont toujours appariés par nom de fichier.
    - 🔡 **Finitions du panneau.** Les icônes de phase retombent sur le premier bloc de la phase au lieu de la pierre, le livre « Comment utiliser » se répartit sur quatre lignes, et la description par phase est plus courte pour les petits écrans.

    🔺 **Ton `phases_index.yml` sera probablement réécrit au premier démarrage** pour correspondre aux fichiers de ton dossier phases. Surveille dans le journal les lignes commençant par `Phase index:` — elles indiquent exactement ce qui a été repointé, restauré, ajouté ou retiré. Les phases qui avaient disparu après la mise à niveau en 1.26.0 reviennent d'elles-mêmes.

    🔺 **Pour retirer une phase définitivement, supprime ses fichiers,** ou désactive-la dans le panneau. Supprimer uniquement son entrée d'index ne fonctionne plus — la réconciliation réajoute tout fichier de phase qu'elle trouve.

    🔡 **Clés de locale nouvelles et modifiées** pour l'invite de longueur et le texte remanié du panneau.

    [Release v1.26.1](https://github.com/BentoBoxWorld/AOneBlock/releases/tag/1.26.1)

??? note "Nouveautés dans v1.26.2"
    **Publié :** 25 juillet 2026

    Version de correction pour une régression du butin introduite en 1.26.0. **Si tu es en 1.26.0 ou 1.26.1, mets à jour.**

    - 🐛 **Les objets des coffres conservent à nouveau leurs métadonnées.** Depuis la 1.26.0, les fichiers de coffres sont lus avec SnakeYAML brut plutôt qu'avec `YamlConfiguration`, afin qu'un objet inconnu de ta version de serveur puisse être ignoré individuellement au lieu de faire tomber tout le fichier de coffres. L'effet secondaire était que rien n'était désérialisé à l'entrée : la section `meta` d'un objet arrivait sous forme de simple map, et le désérialiseur d'objets de Bukkit ignore silencieusement les métadonnées qui ne sont pas déjà un `ItemMeta`. Enchantements, effets de potion et noms étaient perdus sans une ligne dans le journal — de façon la plus visible pour les livres enchantés des coffres de Plains, mais cela s'appliquait à tous les objets de coffres de toutes les phases, y compris les potions, les flèches à effet, les objets renommés, les bannières, les têtes de joueur et les livres écrits.

        Les définitions d'objets de coffres sont désormais parcourues correctement et leurs métadonnées désérialisées avant la construction de l'objet. Le comportement de la 1.26.0 est inchangé — un objet qui n'existe pas dans ta version de Minecraft est toujours ignoré avec une ligne de journal — et une section de métadonnées illisible ne coûte désormais que ses métadonnées, en le signalant dans le journal, au lieu de faire perdre l'objet.

    Aucune modification des fichiers de phase n'est nécessaire : les anciens noms d'enchantements dans le YAML de phase fourni (`PROTECTION_FALL` et compagnie) sont toujours traduits par le serveur, donc les fichiers de coffres personnalisés fonctionnent tels quels. Les objets que les joueurs ont **déjà** récupérés restent en l'état — les métadonnées ont été perdues au moment du remplissage du coffre, il n'y a donc rien à réparer après coup. Tous les coffres générés à partir de maintenant sont corrects.

    [Release v1.26.2](https://github.com/BentoBoxWorld/AOneBlock/releases/tag/1.26.2)

??? note "Nouveautés dans v1.26.3"
    **Publié :** 29 juillet 2026

    Version corrective pour l'interface des phases — remplacement direct, sans changement de configuration, de traduction ni de fichier de phase.

    - 🐛 **« Cliquez pour changer » n'est proposé que lorsque le clic peut aboutir.** Le panneau `/[player_command] phases` décidait de proposer l'action de changement de phase à partir du seul état de l'île et des prérequis de la phase, sans jamais vérifier si le joueur disposait de la permission `aoneblock.island.setcount` que le clic utilise réellement. Sur les serveurs où cette permission est retirée à certains rangs ou à tous, les joueurs voyaient l'infobulle sur chaque phase éligible et obtenaient *« Vous n'avez pas la permission d'exécuter cette commande »* en cliquant. Le panneau vérifie désormais la permission avant de proposer l'action. Si la sous-commande ne peut être résolue pour une raison quelconque, le panneau reste permissif comme auparavant : aucune phase ne devient donc impossible à cliquer à cause de ce changement. Les joueurs qui **détiennent** la permission ne voient aucune différence.

    Compatibilité : BentoBox API 3.15.0+, Minecraft 1.21.5 ou ultérieur (la phase Sulfur Caves elle-même s'active à partir de Minecraft 26.2), Java 21.

    [Release v1.26.3](https://github.com/BentoBoxWorld/AOneBlock/releases/tag/1.26.3)

!!! warning "Nouveautés dans v1.27.0 — nécessite BentoBox 3.22.0 et Java 25"
    **Publié :** 8 août 2026

    Corrige la perte silencieuse et répétée de la progression de l'île au redémarrage, et ajoute MiniMessage et les couleurs hex au texte de phase. Compatibilité : API BentoBox 3.22.0+ · Minecraft 26.x ou 1.21.5+ (la phase Sulfur Caves s'active à partir de 26.2+) · **serveur Java 25**.

    - 🔺 🐛 **La progression de l'île n'est plus perdue au redémarrage.** Si un joueur était en ligne quand le serveur a redémarré, son décompte de blocs a fait un retour en arrière au dernier point de contrôle — jusqu'à 49 blocs d'exploitation défaits, à chaque redémarrage. AOneBlock est un Pladdon, donc le serveur le désactive *avant* BentoBox, et la sauvegarde d'arrêt est allée dans une queue que chaque BentoBox avant 3.22.0 a discrètement jeté. La sauvegarde d'arrêt est maintenant une écriture directe, indépendante du cœur.
    - ⚙️ **Nouvelle option `island.save-every`** — à quelle fréquence la progression est écrite dans la base de données, en blocs cassés. Par défaut **10**, remplaçant l'ancien hardcodé 50, donc au maximum 9 blocs peuvent être perdus à un crash plutôt que 49. La progression est aussi sauvegardée à chaque changement de phase, déconnexion et arrêt. Ajouté aux configs existantes automatiquement. Voir la section Configuration ci-dessus.
    - 🎨 **MiniMessage et couleurs hex dans le texte de phase.** Les hologrammes ne comprenaient que les seize codes `&` hérités, et la barre d'action utilisait un sérialiseur différent ; tous deux acceptent maintenant les codes hérités, `&#RRGGBB` hex, les balises MiniMessage et les gradients, mélangés librement — le même s'applique aux chaînes de locale. Corrige aussi les codes `§` apparaissant comme texte littéral dans l'hologramme de démarrage et la barre d'action. Les codes `&` existants restent fonctionnels ; rien n'a besoin de changer.
    - 📄 `0_plains.yml` explique maintenant ce que les nombres signifient — les poids dans `blocks:`/`mobs:`/`custom-blocks:`, les positions dans `fixedBlocks:`/`holograms:` — et documente les syntaxes de couleur acceptées.

    🔺 **Mets à jour BentoBox à 3.22.0 ou plus récent en premier.** `api-version` a été augmenté, donc sur un cœur plus ancien BentoBox refuse de charger l'addon (*"Cannot load AOneBlock because it requires BentoBox version 3.22.0 or greater"*). BentoBox 3.22.0 à son tour a besoin d'un serveur **Java 25** — mets à niveau la JVM avant n'importe quel jar si tu es toujours sur Java 21.

    [Release v1.27.0](https://github.com/BentoBoxWorld/AOneBlock/releases/tag/1.27.0)

??? note "Nouveautés dans v1.27.1"
    **Publié :** 29 août 2026

    Version corrective — pas de changement de configuration ou de fichier de phase, et les personnalisations de locale existantes restent fonctionnelles. Compatibilité : API BentoBox 3.22.0+ · Minecraft 26.x ou 1.21.5+ · Java 25.

    - 🐛 **Les espaces réservés `my_island_*` fonctionnent à nouveau pour les membres de l'équipe.** Depuis 1.26.0, `%aoneblock_my_island_count%`, `%aoneblock_my_island_percent_done%`, `%aoneblock_my_island_phase%` et le reste ne fonctionnaient que pour le **propriétaire** de l'île ; les membres de l'équipe obtenaient les valeurs par défaut vides (`0`, `0%`, `Unknown`). La recherche est maintenant un ordre de préférence : une île que le joueur possède gagne, et un joueur qui n'en possède aucune retombe sur l'île de l'équipe auquel il appartient.
    - 🐛 **La barre de boss ne se casse plus sous les plugins minion/NPC.** Quand JetsMinions (ou n'importe quel plugin qui casse des blocs via des entités armor-stand) minait le bloc magique, `MagicBlockEvent` ne transportait pas d'UUID de joueur et l'écouteur de barre de boss levait `IllegalArgumentException` à chaque cassure. Il retourne maintenant tôt quand il n'y a personne à qui montrer une barre.
    - 🐛 **Le lichen luisant et la vigne survivent à la pose.** Les plantes multifacettes (`GLOW_LICHEN`, `VINE`, `SCULK_VEIN`, `RESIN_CLUMP`) s'attachaient à aucune face, donc la première mise à jour de bloc voisin les supprimait et la farine d'os ne pouvait pas les étendre. Elles s'attachent maintenant à quels que soient les voisins solides qui existent ; s'il n'y a rien, le bloc magique devient un bloc de support (mousse, ou sculk pour les veines sculk) avec la plante poussant dessus.
    - 🔡 **Les 18 fichiers de locale fournis convertis en MiniMessage.** Les codes `&` hérités analysent toujours, donc les fichiers personnalisés dans `locales/` restent fonctionnels inchangés.
    - 🔡 **Chinois traditionnel (`zh-TW`) complété** par @qwe664 — les 26 clés manquantes depuis 1.27.0 ajoutées et la terminologie révisée.

    [Release v1.27.1](https://github.com/BentoBoxWorld/AOneBlock/releases/tag/1.27.1)

!!! warning "Nouveautés dans v1.28.0 — Phase Dappled Forest ajoutée au premier démarrage"
    **Publié :** 26 septembre 2026

    Compatibilité : API BentoBox 3.22.0+ · Minecraft 26.x ou 1.21.5+ (Sulfur Caves a besoin de 26.2+, Dappled Forest a besoin de 26.3+) · Java 25.

    - 🍂 **Phase Dappled Forest** pour Minecraft 26.3. Elle suit Sulfur Caves pendant 500 blocs, donc la boucle de retour à Plains se déplace du bloc 15500 au bloc 16000. Bûches de peuplier, feuilles de peuplier jaunes, oranges et rouges (persistantes, donc elles ne pourrissent pas), débris de feuilles, buissons rouges et escaliers en laine dans les 16 couleurs ; moutons, porcs, poules, vaches, lapins et renards plus les mobs hostiles habituels ; coffres avec de jeunes pousses de peuplier, des champignons d'étagère, des coussins, des lits de paille, une hache en cuivre, une pique en fer et plus. Sur les serveurs antérieurs à 26.3, la phase est ignorée et ne prend pas de blocs.
    - 🔺 **Les nouvelles phases atteignent maintenant les serveurs existants.** `phases_index.yml` gagne une liste `shippedPhases`, et une phase expédiée dans une version ultérieure est ajoutée à l'index une fois, directement après la phase qui la précède dans l'ordre expédié. Les phases que tu as supprimées restent supprimées. Voir [Réconciliation](#reconciliation).
    - 🐛 Le gestionnaire de cassure de bloc ne lève plus de NullPointerException quand aucune phase ne couvre le décompte de blocs actuel (par exemple un `gotoAtEnd` en dessous de la première phase, ou des fichiers de phase qui n'ont pas pu être chargés). AOneBlock enregistre une erreur avec l'île et le numéro de bloc et annule la cassure, donc le bloc magique n'est pas perdu.
    - ⚙️ Les commentaires sur les paramètres `deaths` dans `config.yml` expliquent maintenant quels paramètres affectent toujours les niveaux d'île sous [Level](../../addons/Level/index.md) 2.29.0. Seuls les commentaires ont changé.

    🔺 **Dappled Forest est ajoutée à ton ordre de phase au premier démarrage** (journal : `Phase index: added new phase Dappled Forest`) et ses fichiers sont copiés dans `phases/`. Ton ordre, tes longueurs et tes drapeaux activés existants ne changent pas. Si tu ne le veux pas, désactive-le dans `/[admin_command] phases`.

    [Release v1.28.0](https://github.com/BentoBoxWorld/AOneBlock/releases/tag/1.28.0)

!!! warning "Nouveautés dans v1.29.0 — finales de phase (les serveurs existants doivent les ajouter à la main)"
    **Publié :** 14 novembre 2026

    Compatibilité : API BentoBox 3.22.0+ · Minecraft 26.x ou 1.21.5+ (Sulfur Caves nécessite 26.2+, Dappled Forest nécessite 26.3+) · Java 25.

    - ⚔️ **Finales de phase.** Chaque phase fournie se termine désormais par un combat de boss. Quand le dernier bloc d'une phase est miné, le bloc magique se scelle et un boss surgit dessus ; la phase suivante ne commence pas tant que le boss n'est pas mort. Chacune des 21 phases fournies a son propre boss, de The Colossus (un géant) à la fin de Plains jusqu'au Warden à la fin de Deep Dark. Voir [Finales de phase](Phases.md#phase-finales-the-boss-that-ends-a-phase) pour les règles et toutes les options.
    - ⚙️ **Nouvelle option de config `island.phase-finales`** (`true` par défaut). Règle-la sur `false` pour désactiver toutes les finales. Elle est ajoutée automatiquement au `config.yml`.
    - 🛠️ **Pour les développeurs :** `PhaseFinaleStartEvent` (annulable ; l'annuler supprime le combat) et `PhaseFinaleEndEvent` sont déclenchés au début et à la fin de chaque combat. Voir [Événements](#events).

    🔺 **Les serveurs existants n'obtiennent pas les boss automatiquement.** Tes fichiers de phase appartiennent à ton serveur et une mise à niveau ne les écrase jamais : ils n'ont donc pas de section `finale:`. Pour ajouter les boss, copie la section `finale:` de chaque [fichier de phase fourni](https://github.com/BentoBoxWorld/AOneBlock/tree/master/src/main/resources/phases) dans ton propre fichier dans `plugins/BentoBox/addons/AOneBlock/phases/` et redémarre. Les nouvelles installations les ont dès le départ.

    🔡 **Cinq nouveaux messages** sous `aoneblock.finale` dans `en-US.yml`. Supprime `plugins/BentoBox/locales/AOneBlock/en-US.yml` pour le régénérer, ou ajoute les clés à la main si tu l'as personnalisé. Les autres langues ne sont pas encore traduites et affichent le texte anglais.

    Les finales sont ignorées en difficulté Paisible, car le boss ne pourrait pas apparaître. La vie, les dégâts et les récompenses des boss sont des réglages initiaux et seront ajustés au fil des parties.

    [Release v1.29.0](https://github.com/BentoBoxWorld/AOneBlock/releases/tag/1.29.0)

!!! warning "Nouveautés dans v1.30.0 — boss MythicMobs, nécessite BentoBox 3.23.0"
    **Publié :** 22 novembre 2026

    Compatibilité : API BentoBox 3.23.0+ · Minecraft 26.x ou 1.21.5+ (Sulfur Caves nécessite 26.2+, Dappled Forest nécessite 26.3+) · Java 25 · MythicMobs facultatif.

    - 💀 **Boss et acolytes MythicMobs pour les finales.** La section `finale:` d'une phase peut désigner un mob MythicMobs avec `mythic-boss:` et ajouter des `mythic-minions:`, au niveau `mythic-level:`. Les règles de combat habituelles s'appliquent, et les compétences, l'IA et les drops propres au mob fonctionnent toujours. `boss:` devient une solution de repli facultative, et `health: 0` signifie désormais « la vie propre au mob ». Rien ne change pour les phases existantes. Voir [Boss et acolytes MythicMobs](Phases.md#mythicmobs-bosses-and-minions).
    - ⚙️ **Nouvelle option de config `island.teams-disabled`** (`false` par défaut) : désactive le système d'équipe dans les mondes AOneBlock. La confiance et la coopération fonctionnent toujours.
    - ⚙️ **Nouvelle option de config `world.structure-settings`** (`{}` par défaut) : active ou désactive individuellement des structures vanilla, en remplaçant la liste globale de BentoBox. Voir [config.yml](#configyml) pour les deux.
    - 🏠 **Maisons pour tout le monde.** `aoneblock.island.homes`, `aoneblock.island.renamehome` et `aoneblock.island.deletehome` sont désormais accordées par défaut à tous les joueurs au lieu des seuls opérateurs. Renommer et supprimer restent limités par le rang sur l'île. Refuse explicitement ces permissions dans ton plugin de permissions pour les réserver aux opérateurs.
    - **`/ob phases` pour les opérateurs.** `aoneblock.phases` n'était accordée par défaut à personne, si bien que même les opérateurs devaient se la voir attribuer. Elle est désormais accordée par défaut aux opérateurs.
    - ⚙️ **Nouveaux paramètres par défaut pour les nouvelles installations.** Huit paramètres liés aux dangers sont masqués aux joueurs (`TNT_DAMAGE`, `BLOCK_EXPLODE_DAMAGE`, `FIRE_BURNING`, `FIRE_IGNITE`, `FIRE_SPREAD`, `LEAF_DECAY`, `ENDERMAN_TELEPORT`, `SHULKER_TELEPORT`). Dix actions inoffensives sont autorisées en dehors des îles (`ITEM_DROP`, `ITEM_PICKUP`, `EXPERIENCE_PICKUP`, `HURT_MONSTERS`, `FISHING`, `BOAT`, `RIDING`, `ELYTRA`, `ENDER_PEARL`, `EXPERIENCE_BOTTLE_THROWING`). `EXPERIENCE_PICKUP` sur les îles passe de Membre à Visiteur, et `PISTON_PUSH` est activé : les pistons ne peuvent donc pas pousser de blocs hors d'une île.
    - 🐛 **Les drapeaux d'AOneBlock n'apparaissent plus que dans AOneBlock.** Des drapeaux comme Magic Block Protection apparaissaient dans les panneaux de paramètres de tous les modes de jeu, où ils ne faisaient rien.

    🔺 **Mets d'abord BentoBox à jour vers la 3.23.0 ou une version ultérieure.** Cette version ne se charge pas sur un BentoBox plus ancien, et le serveur doit tourner sous Java 25.

    ⚙️ **Les nouveaux paramètres par défaut ne s'appliquent pas aux serveurs existants.** Ton `config.yml` n'est pas écrasé. Pour les utiliser, copie les entrées `world.flags`, `world.default-island-flags` et `world.hidden-flags` du [config.yml fourni](https://github.com/BentoBoxWorld/AOneBlock/blob/master/src/main/resources/config.yml) dans le tien, ou modifie-les dans les panneaux de paramètres d'administration. Les deux nouvelles options de config sont ajoutées automatiquement avec des valeurs par défaut qui ne changent rien.

    Aucun changement de locale.

    [Release v1.30.0](https://github.com/BentoBoxWorld/AOneBlock/releases/tag/1.30.0)
