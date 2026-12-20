# Biomes

**Biomes** permet à tes joueurs de **changer le biome** sur leur île.

Créé et maintenu par [BONNe](https://github.com/BONNe).

{{ addon_description("Biomes", beta=True) }}

## Installation

1. Place le fichier jar de l'addon dans le dossier `plugins/BentoBox/addons`.
2. Démarre et arrête le serveur pour laisser Biomes générer ses fichiers de configuration.
3. Modifie les fichiers [`config.yml`](#configyml) et [`biomesTemplate.yml`](#modele) (tu peux les trouver dans le dossier `plugins/BentoBox/addons/Biomes`).
4. Redémarre le serveur.
5. Importe les biomes dans le mode de jeu.

## Configuration

### config.yml

Une fois l'addon correctement installé, il créera un fichier config.yml. Chaque option dans ce fichier est accompagnée de commentaires. Vérifie le fichier pour plus d'infos.
Tu peux trouver le dernier fichier config : [config.yml](https://github.com/BentoBoxWorld/Biomes/blob/develop/src/main/resources/config.yml)

### Modèle

!!! warning
    Contrairement aux fichiers de configuration habituels, les modifications que tu apportes au fichier `biomesTemplate.yml` ne sont pas automatiquement prises en compte au démarrage du serveur.
    Tu dois importer manuellement les modifications que tu as apportées et éventuellement les remplacer si tu en avais déjà importé une configuration précédente.

Ce fichier contient toutes les informations nécessaires sur les biomes par défaut.
Si tu modifies les valeurs dans biomes.yml, alors pour les appliquer, tu dois exécuter **/[admin_command] biomes**.

Le fichier modèle par défaut se trouve ici : [biomesTemplate.yml](https://github.com/BentoBoxWorld/Biomes/blob/develop/src/main/resources/biomesTemplate.yml)

Sur un serveur antérieur à Minecraft 26.3, les biomes que le serveur n'a pas (comme Dappled Forest et Sulfur Caves, les biomes de la 26.3) sont ignorés à l'import d'un modèle, et la console liste ceux qui ont été ignorés (à partir de la 2.4.2).

**Modèles traduits.** À partir de la 2.4.0, le modèle par défaut existe aussi en allemand, espagnol, français, italien, japonais, coréen, chinois classique, néerlandais, portugais du Brésil, russe, thaï, ukrainien et chinois simplifié. Les biomes, niveaux de déblocage, coûts et bundles sont les mêmes que dans la version anglaise, avec les noms et descriptions traduits. Au démarrage, ils sont enregistrés dans `plugins/BentoBox/addons/Biomes/` sous le nom `biomesTemplate_<lang>.yml` ; les fichiers existants ne sont jamais écrasés. Pour en utiliser un, ouvre le panneau admin, choisis **Importer un modèle** et clique dessus, ou lance `/[admin_command] biomes import biomesTemplate_<lang>`. L'import remplace les biomes de ce mode de jeu.

**Coûts `PER_USAGE`.** L'incrément est ajouté une fois pour chaque utilisation précédente. Avec un coût de 100 et un incrément de 10, la troisième utilisation coûte 100 + 10 × 2 = 120. Avant la 2.4.0, l'incrément était multiplié par le coût.

**Les coûts en objets** peuvent dépasser une pile (99) : c'est la quantité qui est comptée, pas la taille de la pile.

!!! info "Ressources utiles sur les biomes"
    - [Liste complète des biomes disponibles sur Spigot](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/block/Biome.html)
    - [Page « Biome » sur le wiki officiel de Minecraft](https://minecraft.gamepedia.com/Biome)

??? Template file Structure
    ```
    biomes:                                      # Internal Data Structure. DO NOT CHANGE!
      <unique_name>:                             # Unique name for the biome. Required!
        biome: <BIOME>                           # Spigot BIOME TYPE. Valid values can be found in link below. Required!
        environment: <ENVIRONMENT>               # Spigot WORLD ENVIRONMENT TYPE. World environment value. Default Normal.
        name: <String>                           # String. Custom name for biome. Default <unique_name>.
        description: <String>                    # String. Some extra description in icon lore. Default empty.
        icon: <Item>                             # BentoBox ItemParser type. Write format can be found in: https://docs.bentobox.world/en/latest/BentoBox/ItemParser/. Default Paper.
        order: <Integer>                         # Integer. Order of current biome. Default -1.
        unlock:                                  # Section that configures biomes unlock/buy options. Not required.
          level: <Long>                          # Minimal island level for biome to be unlockable. Requires Level addon. Default 0.
          permission: [<String>]                 # Set of permissions for biome to be unlockable. Default empty.
          cost: <Double>                         # Purchase cost (once) for biome. Requires Vault and Economy plugins. Default 0.
          items: [<Item>]                        # Set of items for purchasing biome (once). Write format for each item can be found in: https://docs.bentobox.world/en/latest/BentoBox/ItemParser/. Default empty.
        change:                                  # Section that configures cost for each biome usage. Not required.
          mode: <Mode>                           # Mode how cost is applied. Supported values: STATIC - price never changes, PER_BLOCK - cost is applied for each block in area, PER_USAGE - cost increases by [increment] after each usage. Default STATIC.
          cost: <Double>                         # Biome change cost. Requires Vault and Economy plugins. Default 0.
          items: [<Item>]                        # Set of items for changing biome. Write format for each item can be found in: https://docs.bentobox.world/en/latest/BentoBox/ItemParser/. Default empty.
          increment: <Double>                    # Amount added to all costs (money and items) for each earlier usage if mode is PER_USAGE. Default 0. (works as static)
    # Here starts the Bundle List
    bundles:                                     # Internal Data Structure.
      <unique_name>:                             # Unique name for the bundle. Required!
        name: <String>                           # String. Custom name for bundle. Default <unique_name>.
        description: <String>                    # String. Some extra description in icon lore. Default empty.
        icon: <Item>                             # BentoBox ItemParser type. Write format can be found in: https://docs.bentobox.world/en/latest/BentoBox/ItemParser/. Default Paper.
        biomes: [<String>]                       # Set of <unique_names> that you used in biomes section. Default empty.
    ```

### Interfaces graphiques personnalisables

Cet addon utilise les modèles d'interfaces graphiques personnalisables de BentoBox. Nous avons essayé d'être aussi simples que possible pour la personnalisation, cependant, certaines fonctionnalités nécessitent une explication.
Tu peux trouver plus d'informations sur le fonctionnement des interfaces graphiques personnalisées de BentoBox ici : [Interfaces graphiques personnalisées](/en/latest/Tutorials/generic/Customizable-GUI/)

??? question "Comment puis-je personnaliser les interfaces graphiques"
    L'addon crée un nouveau répertoire sous `/plugins/BentoBox/addons/Biomes` portant le nom `panels`

    Actuellement, tu peux personnaliser 3 interfaces graphiques :

    - Panneau principal : `main_panel` - panneau qui contient tous les biomes que les utilisateurs peuvent acheter ou utiliser.
    - Panneau avancé : `advanced_panel` - panneau qui contient différentes façons dont le biome peut être appliqué sur l'île.
    - Panneau d'achat : `buy_panel` - panneau qui contient les biomes que le joueur peut acheter.

    Chaque interface graphique contient des fonctions qui ne sont supportées que par elle-même.

??? question "Que fait le type de bouton `PREVIOUS`|`NEXT` ?"
    Les types de bouton PREVIOUS et NEXT permettent de créer une pagination automatique, lorsque tu as plus de biomes que d'espace dans l'interface graphique.
    Ces types ont des paramètres supplémentaires sous les données :

    - `indexing` - indique si le bouton affichera le numéro de page.

    Exemple :
    ```yaml
        icon: tipped_arrow[potion_contents={custom_color:11546150}]
        title: biomes.gui.buttons.previous.name
        description: biomes.gui.buttons.previous.description
        data:
          type: PREVIOUS
          indexing: true
        action:
          left:
            tooltip: biomes.gui.tips.click-to-previous
    ```

??? question "Qu'est-ce que le type de bouton `RETURN` ?"
    Ce bouton est disponible dans tous les panneaux.
    Il crée un bouton qui permet de retourner au menu précédent ou de quitter l'interface graphique. La description est générée par l'addon, cependant, comme pour tous les boutons, tu peux spécifier ton propre texte dans le panneau.

    Exemple :
    ```yaml
        data:
          type: RETURN
    ```

??? question "Qu'est-ce que le type de bouton `BIOME` ?"
    Ce bouton est disponible dans main_panel et buy_panel.
    Le bouton BIOME crée une entrée dynamique pour un objet biome. Le bouton ne sera rempli que s'il existe un biome. Par exemple, si tu as seulement 3 biomes, mais que tu as défini 7 endroits pour eux dans l'interface graphique, alors seulement 3 endroits seront remplis. Les autres endroits seront laissés vides.

    Par défaut, les biomes seront triés par leurs numéros d'ordre, cependant, tu peux spécifier un biome spécifique à placer dans un emplacement spécifique avec le paramètre `id` sous les données.

    ```yaml
      data:
        type: BIOME
        id: example_biome
    ```

    Spécifier le titre, la description et l'icône remplacera la génération dynamique basée sur les données de la base de données. Par défaut, ces valeurs seront générées à partir des entrées de la base de données.
    Ce bouton supporte 3 types d'actions différentes :

    - CHANGE - change le biome selon le mode de mise à jour par défaut et les valeurs de plage par défaut. Disponible dans main_panel.
    - ADVANCED_PANEL - ouvre le panneau avancé qui permet de choisir différents modes de mise à jour du biome. Disponible dans main_panel.
    - BUY - achète le biome sélectionné. Disponible dans buy_panel.

    Exemple :
    ```yaml
      data:
        type: BIOME
      actions:
        left:
          type: CHANGE
          # Supports ISLAND | CHUNK:NUMBER | RANGE:NUMBER
          content: ISLAND
          tooltip: biomes.gui.tips.left-click-to-apply
        right:
          type: ADVANCED_PANEL
          tooltip: biomes.gui.tips.right-click-to-open
    ```

??? question "Qu'est-ce que le type de bouton `PURCHASE` ?"
    Ce bouton est disponible dans main_panel.
    Il crée un bouton qui ouvre un nouveau panneau contenant les biomes que le joueur peut acheter.

    Exemple :
    ```yaml
        data:
          type: PURCHASE
        action:
          left:
            tooltip: biomes.gui.tips.click-to-view
    ```


??? question "Qu'est-ce que le type de bouton `INCREASE|REDUCE` ?"
    Ce bouton est disponible dans advanced_panel.
    Il crée un bouton qui augmente/réduit la « plage » pour changer le biome. Le nombre par lequel il augmente/réduit peut être défini aux côtés du type de bouton.

    Exemple :
    ```yaml
        data:
          type: INCREASE
          value: 5
        actions:
          left:
            tooltip: biomes.gui.tips.click-to-increase
    ```

??? question "Qu'est-ce que le type de bouton `MODE` ?"
    Ce bouton est disponible dans advanced_panel.
    Il crée un bouton qui permet de changer le mode de mise à jour du biome entre les modes ISLAND, CHUNK et RANGE. Le mode est défini aux côtés du type de bouton.

    Exemple :
    ```yaml
        data:
          type: MODE
          value: CHUNK
        actions:
          left:
            tooltip: biomes.gui.tips.click-to-choose
    ```

??? question "Qu'est-ce que le type de bouton `ACCEPT` ?"
    Ce bouton est disponible dans advanced_panel.
    Il crée un bouton qui permet de démarrer la mise à jour du biome avec les paramètres sélectionnés. Il a deux actions :

       - ACCEPT : démarre la mise à jour du biome
       - INPUT : permet d'entrer manuellement un nombre via le chat.

    Exemple :
    ```yaml
        data:
          type: ACCEPT
        actions:
          left:
            type: ACCEPT
            tooltip: biomes.gui.tips.left-click-to-accept
          right:
            type: INPUT
            tooltip: biomes.gui.tips.right-click-to-write
    ```

## Commandes

!!! tip
    `[player_command]` et `[admin_command]` sont des commandes qui diffèrent selon le mode de jeu que tu exécutes.
    Le fichier `config.yml` des modes de jeu contient des options qui te permettent de modifier ces valeurs.
    Par exemple, sur BSkyBlock, la `[player_command]` par défaut est `island`, et la `[admin_command]` par défaut est `bsbadmin`.

!!! info
    Les commandes du joueur de l'addon Biomes sont complètement configurables. Tu peux les modifier dans le fichier de configuration de l'addon Biomes. Ci-dessous se trouvent seulement les noms par défaut de ces commandes.

=== "Commandes du joueur"
    - `/[player_command] biomes`: Ouvre une interface graphique pour changer le biome sur ton île.
    - `/[player_command] biomes help`: Affiche l'aide pour toutes les commandes
    - `/[player_command] biomes set <biome> [<type>] [<size>]`: Permet de changer le biome sur l'île sans ouvrir l'interface graphique. Si les paramètres < type> et < size> ne sont pas fournis, la commande utilise les valeurs par défaut de la configuration de l'addon.
    - `/[player_command] biomes buy <biome>`: Permet d'acheter un biome sans ouvrir l'interface graphique.

    !!! info
        - `<biome>` peut ne pas être le nom réel du biome Minecraft. Il est défini par l'administrateur.
        - `<type>` est l'un des trois types de changement de biome. Il offre de changer le biome sur l'île entière (`ISLAND`), dans le ou les chunks actuels (`CHUNK`) ou par distance autour du joueur (`RANGE`).


=== "Commandes Admin"
    - `/[admin_command] biomes`: ouvre l'interface graphique Admin Biomes.
    - `/[admin_command] biomes help`: affiche l'aide pour tous les commandes liées aux Biomes.
    - `/[admin_command] biomes import [<file>]`: importe les biomes du fichier de configuration `biomesTemplate.yml`, ou du fichier fourni.
    - `/[admin_command] biomes set <player> <biome> [<type>] [<size>]`: fonctionne comme la commande de biome utilisateur, mais il est nécessaire de fournir également le joueur dont l'île sera mise à jour du biome.
    - `/[admin_command] biomes migrate`: migre les données de l'addon biomes. Généralement utilisé lors de la mise à niveau d'une version plus ancienne à une version plus récente.
    - `/[admin_command] biomes unlock <player> <biome_id> [true]`: déverrouille (et achète si `true` est ajouté à la fin) le biome transmis pour une île du joueur.

## Permissions

!!! tip
    `[gamemode]` est un préfixe qui diffère selon le mode de jeu que tu exécutes.
    Le préfixe est le nom du mode de jeu en minuscules, c'est-à-dire que si tu utilises BSkyBlock, le préfixe est `bskyblock`.
    De même, si tu utilises AcidIsland, le préfixe est `acidisland`.

??? question "Quelque chose manque-t-il ?"
    Tu peux trouver la liste complète des permissions dans le fichier [addon.yml](https://github.com/BentoBoxWorld/Biomes/blob/develop/src/main/resources/addon.yml) de cet addon.
    Si quelque chose manque vraiment de la liste ci-dessous, fais-le nous savoir !

=== "Permissions du joueur"
    - `[gamemode].biomes` (défaut : `true`) : le joueur peut utiliser la commande biomes qui ouvre l'interface graphique.
    - `[gamemode].biomes.info` (défaut : `true`) : le joueur peut utiliser la commande biomes info.
    - `[gamemode].biomes.set` (défaut : `true`) : le joueur peut utiliser la commande biomes set.
    - `[gamemode].biomes.buy` (défaut : `true`) : le joueur peut utiliser la commande biomes buy.

=== "Permissions Admin"
    - `[gamemode].admin.biomes` (défaut : `op`) : le joueur peut utiliser la commande admin biomes qui ouvre l'interface graphique.

## Journal des modifications

!!! warning "Nouveautés dans v2.4.2 — les biomes de la 26.3 ne transforment plus les îles en vide sur les anciens serveurs"
    **Publié :** 4 décembre 2026

    Une version corrective pour les serveurs sous une version de Minecraft antérieure à la 26.3.

    - 🔺 **Les biomes inconnus sont ignorés à l'import du modèle.** Sur un serveur antérieur à la 26.3, les biomes de la 26.3 du modèle par défaut (**Dappled Forest** et **Sulfur Caves**) étaient importés en tant que `THE_VOID` : un joueur qui en choisissait un transformait son île en vide. Ils sont maintenant laissés de côté, et une ligne INFO par mode de jeu liste les biomes ignorés. Sur la 26.3, tout le modèle est importé comme avant.
    - 🐛 **Plus d'avalanche d'erreurs au premier démarrage.** Les objets que le serveur n'a pas sont retirés du modèle sans bruit, au lieu d'afficher une erreur pour chacun.

    🔺 **Tu as importé le modèle sur un ancien serveur avec la 2.4.0 ou la 2.4.1 ?** La mise à jour ne change pas les biomes déjà importés. Si Dappled Forest ou Sulfur Caves sont dans ta liste de biomes, retire-les : lance `/[admin_command] biomes`, ouvre **Gérer les biomes**, sélectionne-les et clique sur **Supprimer un biome**. Fais-le pour chaque mode de jeu.

    Compatibilité : BentoBox API 3.25.0+, Minecraft 26.3 et serveurs plus anciens (testé sur Paper 1.21.7), Java 25.

    [Release v2.4.2](https://github.com/BentoBoxWorld/Biomes/releases/tag/2.4.2)

??? warning "Nouveautés dans v2.4.1 — corrections pour les biomes, l'argent et les objets de la 2.4.0"
    **Publié :** 3 décembre 2026

    - **Les dialogues de modification s'ouvrent avec le texte actuel.** Le nom, la description et les permissions de déblocage dans l'éditeur de biome (ainsi que le nom et la description dans l'éditeur de bundle) s'ouvrent maintenant avec la valeur actuelle déjà remplie.
    - 🐛 **Les nouveaux biomes affichaient leur ID et une clé de locale.** Un nom de biome saisi avec des balises de couleur MiniMessage (comme `<blue>`) mettait la balise dans l'ID du biome. Les balises ne se retrouvent plus dans les nouveaux ID, et les descriptions s'affichent de nouveau pour les biomes qui en ont déjà une. Si un biome créé en 2.4.0 affiche son ID à la place de son nom, ouvre-le dans l'éditeur admin, clique sur le bouton du nom et enregistre.
    - 🐛 **Le nom d'un nouveau biome pouvait redevenir son ID** après un redémarrage. Il est maintenant enregistré tout de suite.
    - 🔡 **Questions de saisie reformulées** dans les 23 langues. Elles ne disent plus aux joueurs de taper dans le chat et de finir par `quit`.
    - 🐛 **Les paiements par la banque sont attendus.** Rien n'est accordé tant que la banque n'a pas confirmé le paiement. Un achat ou un changement raté ne coûte rien : les objets sont vérifiés avant de prendre l'argent, et l'argent est rendu si les objets ont disparu. Les erreurs de la banque sont signalées au joueur.
    - 🐛 **Les prix par bloc** comptent les blocs du bord, donc une portée de 1 n'est plus gratuite.
    - 🐛 **La réinitialisation des biomes au changement de propriétaire** (`reset-biomes`) marche de nouveau.
    - 🐛 Le mode chunk ne change plus un bloc de trop après le dernier chunk ; les changements d'un admin pour un joueur hors ligne marchent ; les modifications de bundles sont enregistrées ; l'onglet admin des îles **en ligne** ne montre que les îles où quelqu'un est connecté ; réimporter un modèle retire ses anciens bundles ; `migrate` enregistre ce qu'il migre.
    - ⚙️ **Les indications de clic** des boutons suivant, précédent et achat sont corrigées dans les fichiers de panneaux.
    - 🔺 **Pour les développeurs :** `BiomePreChangeEvent` est maintenant `Cancellable`, et le handler `biome-request-change` met le texte d'un refus sous `reason` au lieu d'écraser `status`.

    ⚙️ **Pour avoir les indications de clic**, renomme ou supprime `plugins/BentoBox/addons/Biomes/panels/`. 🔡 **Pour avoir les nouveaux textes**, renomme ou supprime `plugins/BentoBox/locales/Biomes/`. Puis redémarre.

    Compatibilité : BentoBox API 3.25.0+, Minecraft 26.3, Java 25.

    [Release v2.4.1](https://github.com/BentoBoxWorld/Biomes/releases/tag/2.4.1)

??? warning "Nouveautés dans v2.4.0 — nécessite BentoBox 3.25.0, Minecraft 26.3 et Java 25"
    **Publié :** 2 décembre 2026

    - 🌳 **Biomes de Minecraft 26.3.** **Dappled Forest** (débloqué au niveau d'île 38) et **Sulfur Caves** (niveau 68) sont dans le modèle par défaut. Tes biomes ne changent pas : ceux-là n'apparaissent qu'une fois que tu importes un modèle qui les contient.
    - 🔡 **Modèles de biomes en 14 langues.** Choisis-en un avec **Importer un modèle** dans le panneau admin. Voir [Modèle](#modele).
    - 💬 **Saisie dans des dialogues.** Les saisies utilisent les demandes de BentoBox : une boîte de dialogue avec un champ de texte si le serveur le permet, le chat sinon. Mets `island.dialogs.prompts: false` dans le `config.yml` de BentoBox pour tout garder dans le chat.
    - 🔺 **Les coûts en objets supérieurs à 99** marchent maintenant.
    - 🔺 **Les incréments `PER_USAGE` sont ajoutés, plus multipliés.** Avec un coût de 100 et un incrément de 10, après deux utilisations, le prix était de 2 100 ; il est maintenant de 120. Augmente tes incréments si tu comptais sur l'ancien comportement.
    - 🔡 **Messages plus propres :** plus d'espaces doublés ou perdus avant la ponctuation autour des noms de biomes. Ajout du chinois traditionnel (zh-TW).

    🔺 **Nécessite Java 25, Minecraft 26.3 et BentoBox 3.25.0** ou plus récent. Les serveurs plus anciens doivent rester sur Biomes 2.3.2, ou utiliser la 2.4.2, qui tourne aussi sur les versions de Minecraft antérieures à la 26.3.

    🔡 **Note sur les locales :** les fichiers de locale existants gardent leur ancien texte. Renomme ou supprime `plugins/BentoBox/locales/Biomes/` et redémarre pour avoir les corrections d'espaces. Les anciennes clés `conversations.*` ne sont plus utilisées.

    [Release v2.4.0](https://github.com/BentoBoxWorld/Biomes/releases/tag/2.4.0)

??? note "Nouveautés dans v2.3.2"
    **Publié le :** 15 juin 2026

    Une petite continuation de 2.3.1 qui complète le correctif des biomes océan et répare la manière dont l'addon écrit sa configuration.

    - ⚙️ **`change-ocean-biomes` est maintenant dans `config.yml`.** L'option (ajoutée en 2.3.0) n'a jamais été écrite au template de configuration fourni, donc elle n'apparaissait pas sur le disque et ne pouvait pas être configurée.
    - 🔧 **`config.yml` se répare maintenant automatiquement au chargement.** Les paramètres sont réécrits après le chargement, donc les options ajoutées dans les nouvelles versions sont ajoutées aux configurations existantes automatiquement avec leurs défauts — c'était la cause première du fait que l'option était invisible.

    🔺 **Mise à niveau depuis 2.3.0 / 2.3.1 — aucune modification de configuration nécessaire.** Au premier chargement, le fichier se répare : `change-ocean-biomes` est écrit sous la forme `true` automatiquement et les changements de biome fonctionnent directement. (Si tu avais défini `false` précédemment pour préserver les océans, cette valeur est conservée.)

    [Release v2.3.2](https://github.com/BentoBoxWorld/Biomes/releases/tag/2.3.2)

??? warning "Nouveautés dans v2.3.1 — îles océan fixes"
    **Publié le :** 14 juin 2026

    - ⚙️🔺 **Les changements de biome s'appliquent à nouveau aux îles océan.** L'option `change-ocean-biomes` (ajoutée en 2.3.0) était définie sur `false`, ce qui a fait que Biomes ignore chaque bloc déjà dans un biome océan — donc une île entièrement océan (mondes vides SkyBlock/AcidIsland, qui sont entièrement `warm_ocean`) était complètement ignorée tout en signalant le succès. **La valeur par défaut est maintenant `true`.** Corrige [#171](https://github.com/BentoBoxWorld/Biomes/issues/171).

    🔺 **Note :** Sur un serveur mettant à niveau depuis 2.3.0, la ligne `change-ocean-biomes` n'est pas écrite automatiquement à ton `config.yml` existant dans cette version, mais la nouvelle défaut (`true`) prend effet en mémoire, donc les changements de biome fonctionnent à nouveau. Cet écart de visibilité de configuration est entièrement corrigé en 2.3.2.

    [Release v2.3.1](https://github.com/BentoBoxWorld/Biomes/releases/tag/2.3.1)

??? warning "Nouveautés dans v2.3.0 — requiert BentoBox 3.14.0+ et Paper"
    **Publié le :** 2026-05-05

    - ⚙️ **Préservation des biomes océan.** Nouvelle option `change-ocean-biomes` dans `config.yml` (défaut : `false`) qui empêche les changements de biome d'écraser les blocs océan (`OCEAN`, `WARM_OCEAN`, `DEEP_OCEAN`, etc.), gardant intacts les rivages et les zones sous-marines de l'île. Mets à `true` pour rétablir l'ancien comportement.
    - **Type d'action de panneau `COMMAND`.** Les boutons de panneau peuvent désormais exécuter des commandes au clic, à la fois comme type de bouton autonome et comme action sur les boutons biome existants aux côtés de `CHANGE`/`BUY`/`ADVANCED_PANEL`. Pratique pour des boutons « Retour au panneau d'île » ou toute intégration personnalisée.
    - **`biomesTemplate.yml` retravaillé.** 44 biomes (contre ~29), coûts rééquilibrés, 9 nouveaux biomes dont Marais de mangrove, Jardin pâle (avec le mob The Creaking) et Jungle de bambou. 3 bundles de démarrage (Starter, Explorer, Nether & End) et démonstrations du mécanisme de coût `PER_USAGE`.
    - **Notifications de déblocage adaptées au mode de jeu.** Les joueurs dans le bon monde de mode de jeu reçoivent l'invite cliquable « utiliser maintenant » habituelle ; les joueurs ailleurs reçoivent un message simple indiquant le mode de jeu où le biome a été débloqué, évitant la confusion d'une commande exécutée dans le mauvais monde.
    - **Auto-import des biomes par défaut au premier démarrage.** Lorsqu'aucun biome n'est configuré pour un mode de jeu, l'addon importe désormais automatiquement `biomesTemplate.yml`. Plus besoin d'étape `import` manuelle sur les installations neuves.
    - **Annulation de la file de biomes lors de la suppression/réinitialisation d'île.** Les tâches de mise à jour de biome en file d'attente et en cours sont annulées sur `IslandDeleteEvent` et `IslandResettedEvent`, les tâches en cours s'arrêtant à la prochaine limite de chunk grâce à un drapeau `AtomicBoolean`.
    - 🐛 Correction de l'imprécision d'affichage en virgule flottante dans les infobulles GUI admin (par ex. `0.0299999999329447746` → `0.03`).
    - 🐛 Le formateur décimal est désormais figé sur `Locale.ROOT`, ce qui fait que les locales utilisant la virgule décimale (par ex. l'allemand) affichent `0.5` comme `0.5` et non `0,5`.
    - 🐛 Les objets du template de biomes au-dessus de la limite de pile de 99 sont maintenant fractionnés en piles valides au lieu d'échouer au chargement.
    - 🔡 Les 23 fichiers de locale, YAMLs de panneau et chaînes Java codées en dur ont été migrés des codes couleur `&` vers MiniMessage. 14 nouvelles traductions ajoutées (cs, de, hr, hu, id, it, ko, pt, pt-BR, ro, ru, tr, vi, zh-HK).

    🔺 **Rupture :** cette version requiert **BentoBox 3.14.0+**, **Paper** (Spigot n'est plus supporté) et **Java 21**. L'addon ne se chargera pas sur les anciennes versions.

    🔡 **Note locale :** les fichiers de locale personnalisés doivent être mis à jour — convertis `&c`/`&l`/etc. en balises MiniMessage (`<red>`, `<bold>`), ou supprime tes personnalisations pour récupérer les valeurs par défaut.

    ⚙️ **Note config :** vérifie `config.yml` pour la nouvelle option `change-ocean-biomes` (défaut `false`).

    [Release v2.3.0](https://github.com/BentoBoxWorld/Biomes/releases/tag/2.3.0)

## Traductions

{{ translations("Biomes") }}

## API

D'autres plugins peuvent accéder directement aux données de l'addon Biomes. Cependant, les demandes d'addon sont toujours une bonne solution pour les plugins qui ne veulent pas utiliser trop de dépendances.

### Dépendance Maven

Biomes fournit une API pour d'autres plugins. Cela couvre la version 2.1.0 et ultérieures.

!!! note
    Ajoute la dépendance Biomes à ton Maven POM.xml :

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
                <artifactId>biomes</artifactId>
                <version>2.1.0</version>
                <scope>provided</scope>
            </dependency>
        </dependencies>
    ```

Utilise la dernière version de Biomes.

Les JavaDocs pour Biomes peuvent être trouvés [ici](https://ci.codemc.io/job/BentoBoxWorld/job/Biomes/ws/target/apidocs/index.html).

### Événements

=== "BiomeUnlockedEvent"
    !!! summary "Description"
        Événement déclenché lorsqu'un joueur déverrouille un nouveau biome.

        L'événement est annulable. L'annulation de l'événement empêchera l'utilisateur de déverrouiller l'objet biomesObject.

        Lien vers la classe : [BiomeUnlockedEvent](https://github.com/BentoBoxWorld/Biomes/blob/develop/src/main/java/world/bentobox/biomes/events/BiomeUnlockedEvent.java)

    !!! question "Variables"
        - `@NotNull BiomesObject biomesObject` - l'objet biomesObject qui est déverrouillé.
        - `@Nullable User user` - l'utilisateur qui déverrouille le biomesObject.
        - `@NotNull Island island` - l'île sur laquelle le biomesObject est déverrouillé.

    !!! example "Exemple de code"
        ```java
        @EventHandler(priority = EventPriority.LOW)
        public void onBiomesUnlock(BiomeUnlockedEvent event) {
            User user = event.getUser();
            BiomesObject biomesOjbect = event.getBiomesObject();
            Island island = event.getIsland();

            // There is also converted methods, that do not use Biomes Addon objects.
            UUID userUUID = event.getUserUUID();
            String islandUUID = event.getIslandUUID();
            String biomeId = event.getBiomeId();
            Biome biome = event.getBiome();

            event.setCancelled(false);
        }
        ```

=== "BiomePurchasedEvent"
    !!! summary "Description"
        Événement déclenché lorsqu'un joueur achète un nouveau biome.

        L'événement est uniquement informatif. Impossible à annuler.

        Lien vers la classe : [BiomePurchasedEvent](https://github.com/BentoBoxWorld/Biomes/blob/develop/src/main/java/world/bentobox/biomes/events/BiomePurchasedEvent.java)

    !!! question "Variables"
        - `@NotNull BiomesObject biomesObject` - l'objet biomesObject qui est acheté.
        - `@NotNull User user` - l'utilisateur qui achète le biomesObject.
        - `@NotNull Island island` - l'île sur laquelle le biomesObject est acheté.

    !!! example "Exemple de code"
        ```java
        @EventHandler(priority = EventPriority.MONITOR)
        public void onBiomesPurchase(BiomePurchasedEvent event) {
            User user = event.getUser();
            BiomesObject biomesOjbect = event.getBiomesObject();
            Island island = event.getIsland();

            // There is also converted methods, that do not use Biomes Addon objects.
            UUID userUUID = event.getUserUUID();
            String islandUUID = event.getIslandUUID();
            String biomeId = event.getBiomeId();
            Biome biome = event.getBiome();
        }
        ```

=== "BiomePreChangeEvent"
    !!! summary "Description"
        Événement déclenché avant le retrait des éléments et le changement du biome dans la zone.

        À partir de la 2.4.1, cet événement est annulable. L'annuler arrête le changement avant tout paiement.

        Lien vers la classe : [BiomePreChangeEvent](https://github.com/BentoBoxWorld/Biomes/blob/develop/src/main/java/world/bentobox/biomes/events/BiomePreChangeEvent.java)

    !!! question "Variables"
        - `@NotNull BiomesObject biomesObject` - l'objet biomesObject qui est utilisé.
        - `@Nullable User user` - l'utilisateur qui a déclenché le changement de biome.
        - `@NotNull Island island` - l'île sur laquelle le biome est modifié.
        - `@NotNull BlockVector minCoordinate` - la coordonnée minimale pour le changement de biome.
        - `@NotNull BlockVector maxCoordinate` - la coordonnée maximale pour le changement de biome.

    !!! example "Exemple de code"
        ```java
        @EventHandler(priority = EventPriority.MONITOR)
        public void onBiomesPreChange(BiomePreChangeEvent event) {
            User user = event.getUser();
            BiomesObject biomesOjbect = event.getBiomesObject();
            Island island = event.getIsland();

            BlockVector minCoordinate = event.getMinCoordinate();
            BlockVector maxCoordinate = event.getMaxCoordinate();

            // There is also converted methods, that do not use Biomes Addon objects.
            UUID userUUID = event.getUserUUID();
            String islandUUID = event.getIslandUUID();
            String biomeId = event.getBiomeId();
            Biome biome = event.getBiome();

            int minX = event.getMinX();
            int minY = event.getMinY();
            int minZ = event.getMinZ();

            int maxX = event.getMaxX();
            int maxY = event.getMaxY();
            int maxZ = event.getMaxZ();
        }
        ```


=== "BiomeChangedEvent"
    !!! summary "Description"
        Événement déclenché après que le biome soit modifié sur toute la zone. Il est déclenché même si le changement de biome a échoué.

        L'événement est uniquement informatif. Impossible à annuler.

        Lien vers la classe : [BiomeChangedEvent](https://github.com/BentoBoxWorld/Biomes/blob/develop/src/main/java/world/bentobox/biomes/events/BiomeChangedEvent.java)

    !!! question "Variables"
        - `@NotNull BiomesObject biomesObject` - l'objet biomesObject qui a été utilisé.
        - `@Nullable User user` - l'utilisateur qui a déclenché le changement de biome.
        - `@NotNull Island island` - l'île sur laquelle le biome a été modifié.
        - `@NotNull BlockVector minCoordinate` - la coordonnée minimale pour le changement de biome.
        - `@NotNull BlockVector maxCoordinate` - la coordonnée maximale pour le changement de biome.
        - `@Nullable Result result` - la valeur du résultat après le changement de biome. Les valeurs du résultat peuvent être :
                                        - FINISHED : le changement de biomes a été réussi.
                                        - TIMEOUT : le changement de biomes a pris plus longtemps que la valeur du délai d'expiration et a échoué.
                                        - FAILED : le changement de biomes a échoué pour une autre raison.

    !!! example "Exemple de code"
        ```java
        @EventHandler(priority = EventPriority.MONITOR)
        public void onBiomeChanged(BiomeChangedEvent event) {
            User user = event.getUser();
            BiomesObject biomesOjbect = event.getBiomesObject();
            Island island = event.getIsland();

            BlockVector minCoordinate = event.getMinCoordinate();
            BlockVector maxCoordinate = event.getMaxCoordinate();

            Result result = event.getResult();

            // There is also converted methods, that do not use Biomes Addon objects.
            UUID userUUID = event.getUserUUID();
            String islandUUID = event.getIslandUUID();
            String biomeId = event.getBiomeId();
            Biome biome = event.getBiome();

            int minX = event.getMinX();
            int minY = event.getMinY();
            int minZ = event.getMinZ();

            int maxX = event.getMaxX();
            int maxY = event.getMaxY();
            int maxZ = event.getMaxZ();

            String resultName = event.getResultName();
        }
        ```

### Gestionnaires de demandes d'addon

Les addons sont chargés en tant que Pladdons : les plugins peuvent donc utiliser directement l'API de l'addon, et les gestionnaires de requêtes sont facultatifs. Ils restent disponibles pour les plugins qui préfèrent ne pas ajouter de dépendance.


=== "biome-data"
    !!! summary "Description"
        Renvoie une `Map<String, Object>` contenant toutes les informations sur le biome demandé.

    !!! question "Entrée"
        - `biomeId`: String - l'ID unique du biome demandé.

    !!! success "Sortie"
        La sortie est une `Map<String, Object>` avec les clés suivantes :

        - `uniqueId`: String - l'ID unique du biome demandé.
        - `world`: String - le nom du monde où le biome est disponible.
        - `biome`: String - le nom du biome Minecraft correspondant.
        - `name`: String - le nom d'affichage pour le biome.
        - `deployed`: Boolean - `true` si le biome est déployé, `false` sinon.
        - `description`: List&lt;String&gt; - la description pour le biome.
        - `icon`: ItemStack - l'élément qui représente le biome dans les interfaces graphiques.
        - `order`: Integer - le numéro de commande pour le biome donné.
        - `cost`: Integer - le coût d'utilisation du biome.
        - `level`: Long - le niveau d'île minimum requis pour utiliser le biome.
        - `permissions`: Set&lt;String&gt; - la liste des permissions requises pour utiliser le biome.

    !!! failure
        Ce gestionnaire retournera une carte vide si le `biomeId` n'a pas été fourni ou si le `biomeId` n'a pas pu être trouvé dans la base de données.

    !!! example "Exemple de code"
        ```java
        public Map<String, Object> getBiomeData(String biomeId) {
            return (Map<String, Object>) new AddonRequestBuilder()
                .addon("Biomes")
                .label("biome-data")
                .addMetaData("biomeId", biomeId)
                .request();
        }
        ```

=== "biomes-list"
    !!! summary "Description"
        Renvoie une liste de tous les ID uniques des biomes définis dans un monde donné.

    !!! question "Entrée"
        - `world-name`: String - le nom du monde.

    !!! success "Sortie"
        La sortie est une `List<String>` contenant la liste des uniqueIds des biomes définis pour le monde spécifié.

    !!! failure
        Ce gestionnaire retournera une liste vide si le `world-name` n'a pas été fourni ou si le `world-name` n'existe pas ou n'est pas un monde du mode de jeu.

    !!! example "Exemple de code"
        ```java
        public List<String> getBiomesList(String worldName) {
            return (List<String>) new AddonRequestBuilder()
                .addon("Biomes")
                .label("biomes-list")
                .addMetaData("world-name", worldName)
                .request();
        }
        ```

=== "biome-request-change"
    !!! summary "Description"
        Demande un changement de biome avec les paramètres fournis.

    !!! question "Entrée"
        - Paramètres obligatoires :
            - `player`: UUID - l'UUID du joueur ciblé.
            - `world-name`: String - le nom du monde où le biome sera modifié.
            - `biomeId`: String - l'uniqueId du biome.
        - Paramètres optionnels :
            - `updateMode`: String - le mode à utiliser lors de la modification du biome.
                                     Peut être ISLAND, RANGE ou CHUNK.
                                     (Défaut : config)
            - `range`: Integer - la plage dans laquelle le biome sera modifié.
                                 (Défaut : config)
            - `checkRequirements`: Boolean - si `true`, le joueur devra remplir toutes les conditions du biome spécifié.
                                   (Défaut : true)
            - `withdraw`: Boolean - si `true`, l'argent sera retiré du compte bancaire du joueur.
                          (Défaut : true)

    !!! success "Sortie"
        La sortie est une `Map<String, Object>` avec les clés suivantes :

        - `status`: Boolean - `true` si le biome a été modifié avec succès, `false` sinon.
        - `reason`: String - message expliquant ce qui s'est passé (si la modification a réussi ou non).

    !!! failure
        Ce gestionnaire retournera `false` comme son statut avec une raison appropriée s'il a échoué.

    !!! example "Exemple de code"
        ```java
        public Map<String, Object> requestBiomeChange(UUID player, String worldName, String biomeId, String mode, int range, boolean requirements, boolean withdraw) {
            return (Map<String, Object>) new AddonRequestBuilder()
                .addon("Biomes")
                .label("biome-request-change")
                .addMetaData("player", player)
                .addMetaData("world-name", worldName)
                .addMetaData("biomeId", biomeId)
                .addMetaData("updateMode", mode)
                .addMetaData("range", range)
                .addMetaData("checkRequirements", requirements)
                .addMetaData("withdraw", withdraw)
                .request();
        }
        ```
