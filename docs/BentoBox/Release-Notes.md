# Notes de Version BentoBox

Points forts des versions récentes de BentoBox pour les administrateurs de serveur. Pour chaque changement, voir les [versions GitHub](https://github.com/BentoBoxWorld/BentoBox/releases). Les modes de jeu et les add-ons listent leurs propres changements en bas de leurs pages.

!!! warning "Nouveautés dans v3.26.0 — prise en charge de Minecraft 26.4 et progression dans la barre d'action"
    **Publié :** 12 décembre 2026

    Une version de fonctionnalités. Compatibilité : Paper Minecraft 1.21.5 – 26.4, Java 25+.

    🔺 **Paper 26.4 : les mondes d'îles peuvent se retrouver avec du terrain vanilla.** Paper 26.4 ignorait le terrain généré par les plugins : les nouveaux mondes d'îles, ou les nouveaux chunks des mondes existants, peuvent donc sortir en terrain d'overworld normal ([PaperMC/Paper#14561](https://github.com/PaperMC/Paper/issues/14561)). Paper a intégré un correctif le 20 décembre 2026, présent à partir de **Paper 26.4.1 build 79**, qui est encore un build alpha. Ne fais pas tourner de mondes d'îles sur un build 26.4 antérieur. Paper 26.3 n'est pas touché et reste le choix sûr tant que tu n'as pas testé un build corrigé sur une copie de ton serveur.

    🔺 **Les générateurs de monde ont changé de place sur Paper 26.4.** Paper les lit dans `world-generators:` de `config/paper-global.yml` et ne lit plus `bukkit.yml`. Ça te concerne si un monde BentoBox est le monde par défaut de ton serveur. Voir [Paper 26.4 et plus](Set-a-BentoBox-world-as-the-server-default-world.md#paper-264-and-later).

    - **Minecraft 26.4.** Les nouveaux mobs et objets sont couverts par les flags de protection existants : Frostbite compte comme un mob hostile, et les Ice Balls passent par les vérifications habituelles des projectiles.
    - 🔡 **Progression dans la barre d'action.** La création d'île affiche un simple `Construction : N %` au-dessus de la barre d'accès rapide, au lieu de lignes de chat avec des estimations et des nombres de blocs. La copie d'un blueprint affiche `Copie : N %`, et les admins voient maintenant la progression quand ils collent un blueprint.
    - 🔡 **Traduction française relue.** Les messages utilisent maintenant le tutoiement, et la confirmation de purge dit aux admins de taper `confirm`, le mot qui marche.
    - **Pour les développeurs d'add-ons :** `User.sendActionBar(...)` et `BlueprintPaster.withProgress(user)`. Voir [Messages dans la barre d'action](Developer-Documentation.md#action-bar-messages).

    ⚠️ **Limite connue sur la 26.4 :** la Brittle Ice casse quand n'importe quelle entité vivante marche dessus, et le serveur ne dit pas qui en est la cause. BentoBox ne peut donc pas empêcher les visiteurs de casser la Brittle Ice d'une île.

    🔡 **Note sur les locales :** `commands.island.create.pasting.progress` remplace `estimated-time`, `blocks` et `entities` dans la même section. La clé est traduite dans toutes les langues fournies. Si tu as modifié `fr.yml`, compare-le au nouveau fichier, car presque tous les messages ont changé.

    [Release v3.26.0](https://github.com/BentoBoxWorld/BentoBox/releases/tag/3.26.0)

??? warning "Nouveautés dans v3.25.1 — faux avertissement « not a standalone plugin » sur Paper 1.21.x"
    **Publié :** 4 décembre 2026

    Une version corrective pour la 3.25.0. Compatibilité : Paper Minecraft 1.21.5 – 26.3, Java 25+.

    - 🔺 **Faux avertissement « not a standalone plugin » sur Paper 1.21.x.** Avant la 26.1, Paper charge une copie remappée de chaque jar de plugin depuis `plugins/.paper-remapped`. La vérification des add-ons rangés dans le mauvais dossier, ajoutée en 3.25.0, regardait cette copie : elle signalait chaque add-on comme mal placé à chaque démarrage et déplaçait la copie en cache de Paper. BentoBox vérifie maintenant le jar que tu as installé, donc seul un add-on vraiment déposé dans `plugins/` est signalé et déplacé.

    🔺 **Si tu as utilisé la 3.25.0 sur Paper 1.21.x :** cherche les copies en double d'un jar d'add-on dans `plugins/BentoBox/addons/` et n'en garde qu'une par add-on. Les serveurs sous Paper 26.x n'étaient pas touchés.

    [Release v3.25.1](https://github.com/BentoBoxWorld/BentoBox/releases/tag/3.25.1)

??? note "Nouveautés dans v3.25.0 — aperçu des bundles, saisie dans des dialogues et panneaux d'équipe utilisables au toucher"
    **Publié :** 2 décembre 2026

    Une version de fonctionnalités consacrée au choix et au démarrage d'une île. Compatibilité : Paper Minecraft 1.21.5 – 26.3, Java 25+.

    - ⚙️🔡 **Aperçu d'un bundle avant de le choisir.** Un clic droit sur un bundle dans le menu Créer une Île laisse le joueur voler autour de son blueprint Overworld en taille réelle, dans un monde vide que lui seul voit. Seul le bundle `default` peut être prévisualisé tant que tu n'en autorises pas d'autres avec la longue-vue du Gestionnaire de Blueprint. Voir [Laisser les joueurs prévisualiser un bundle](Blueprints.md#letting-players-preview-a-bundle).
    - ⚙️🔡 **Saisie dans des dialogues.** Renommer une maison, chercher un joueur à inviter, nommer un bundle de blueprints et d'autres questions ouvrent maintenant une boîte de dialogue avec un champ de texte au lieu de passer par le chat. Mets `island.dialogs.prompts` sur `false` pour continuer à utiliser le chat.
    - ⚙️🔡 **Panneaux d'équipe en un simple clic.** Un clic sur un membre ou une invitation ouvre un menu d'actions (expulser, nommer propriétaire, quitter, accepter, refuser) : ceux qui ne peuvent que toucher l'écran, comme les joueurs Bedrock sur mobile, peuvent gérer leur équipe. Le panneau d'invitation a un nouveau bouton `MODE` : inviter, coop ou confiance. Voir [Équipes](About/Teams.md#what-players-can-do).
    - **Livres dans les blueprints.** Un livre dont la première page ne contient qu'une balise, comme `[welcome]`, est rempli à partir des fichiers de locale du mode de jeu quand l'île est collée, dans la langue du propriétaire. Voir [Livres](Blueprints.md#books).
    - 🔡 **Jars d'add-ons dans le mauvais dossier.** Un add-on déposé dans `plugins/` au lieu de `plugins/BentoBox/addons/` est déplacé dans le bon dossier, et les admins sont invités à redémarrer. Voir [Compléments](About/Addons.md).
    - **Hooks de mode de jeu** pour les développeurs : les modes de jeu peuvent placer les îles selon le bundle, verrouiller ou masquer des bundles, nommer des îles et demander des réglages à d'autres add-ons (InvSwitcher, Border) dans leurs mondes. Les conversations Bukkit sont remplacées par une nouvelle API de saisie. Voir [Demandes de saisie](Developer-Documentation.md#prompts) et [Hooks de mode de jeu](Developer-Documentation.md#game-mode-hooks).
    - 🐛 **Téléportation vers une maison creusée.** Quand une maison n'est pas sûre, la recherche d'un endroit sûr part de la maison et prend l'endroit le plus proche : les joueurs de Boxed ne se retrouvent plus dans une grotte.
    - 🐛 **Une réinitialisation pouvait laisser un joueur sans île.** Elle vérifie maintenant le bundle choisi avant de toucher à l'ancienne île.

    ⚙️ **Note sur la configuration :** trois paramètres sont ajoutés sous `island` dans `config.yml`. Chacun prend sa valeur par défaut si tu ne fais rien.

    | Paramètre | Par défaut | Ce qu'il fait |
    | --- | --- | --- |
    | `blueprint-preview.enabled` | `true` | Laisse les joueurs prévisualiser un bundle de blueprints avant de le choisir. |
    | `blueprint-preview.duration` | `60` | Durée d'un aperçu, en secondes. |
    | `dialogs.prompts` | `true` | Demande les saisies dans une boîte de dialogue. Mets `false` pour toujours passer par le chat. |

    ⚙️ **Note sur les panneaux :** `panels/team_invite_panel.yml` gagne un bouton `MODE` en ligne 1, colonne 7. Si tu as ta propre copie de ce fichier, ajoute le bouton ou régénère le fichier. Le menu d'actions du panneau d'équipe ne demande aucun changement de modèle.

    🔡 **Note sur les locales :** nouvelles clés pour les demandes de saisie, les actions du panneau d'équipe et le mode d'invitation, l'aperçu des blueprints et l'avertissement d'add-on mal placé. Elles sont ajoutées automatiquement aux fichiers de locale existants et sont traduites dans toutes les langues fournies.

    🔺 **Pour les développeurs d'add-ons :** les anciennes classes de conversation (`blueprints.conversation.*`, `NamePrompt`, `ConfirmPrompt`) et les surcharges `Conversable` de `BlueprintManagementPanel` marchent encore, mais sont dépréciées et seront supprimées. Passe à `world.bentobox.bentobox.api.prompts`.

    [Release v3.25.0](https://github.com/BentoBoxWorld/BentoBox/releases/tag/3.25.0)

??? note "Nouveautés dans v3.24.0 — blueprints plus petits, collage plus rapide, expiration des invitations et PVP en dehors des îles"
    **Publié :** 22 novembre 2026

    Une version apportant de nouvelles fonctionnalités. Compatibilité : Paper Minecraft 1.21.5 – 26.3, Java 25+.

    - 🔺 **Blueprints plus petits.** Un blueprint enregistre désormais son air (ou son eau) une seule fois comme « remplissage » au lieu d'une fois par bloc, donc les fichiers de blueprint sont beaucoup plus petits et se chargent plus rapidement. Les anciens blueprints se chargent comme avant et ne sont convertis que lorsqu'ils sont de nouveau enregistrés. Voir [Blueprints](Blueprints.md) et le [format de fichier](Blueprint-Format.md#compact-blueprints-fill).
    - ⚙️ **Collage d'îles plus rapide.** Le collage et la copie s'exécutent désormais pendant `island.paste-time-budget` millisecondes à chaque tick (10 par défaut) au lieu de placer un seul lot par tick, si bien que les grandes îles apparaissent beaucoup plus tôt quand le serveur a du temps disponible. Voir [Vitesse de collage](Blueprints.md#pasting-speed).
    - ⚙️ **Les véhicules sont renvoyés des îles verrouillées et bannies.** Un joueur qui entre en bateau, en wagonnet ou sur une monture dans une île où il n'a pas le droit d'entrer est renvoyé avec son véhicule au lieu d'en être éjecté et de se retrouver bloqué. Une île verrouillée affiche brièvement sa bordure au joueur refoulé. Voir [Verrous, bannissements et expulsions](Island-Protection,-Flags-&-Ranks.md#locks-bans-and-expels).
    - ⚙️🔡 **Retrait et expiration des invitations d'équipe.** `/island team uninvite <player>` retire une invitation d'équipe, de confiance ou de coopération, et les invitations expirent désormais après 24 heures par défaut. Voir [Équipes](About/Teams.md#what-players-can-do).
    - 🔡 **PVP en dehors des îles.** Un nouveau paramètre mondial, `PVP_OUTSIDE_ISLANDS`, désactivé par défaut, autorise le PVP là où il n'y a pas d'île. Voir [Paramètres Mondiaux](Island-Protection,-Flags-&-Ranks.md#what-each-world-setting-does).
    - 🔡 **Dégâts de creeper aux blocs par île.** Un nouveau paramètre d'île, `CREEPER_BLOCK_DAMAGE`, masqué tant qu'un admin ne l'affiche pas. Voir [Onglet Paramètres](Island-Protection,-Flags-&-Ranks.md#settings-tab).
    - **Boutons COMMAND et CLOSE dans tous les menus.** Les modèles de menu peuvent comporter un bouton qui exécute une commande en tant que joueur ou qui ferme le menu, dans BentoBox et dans tous les addons. Voir [Personnalisation des Menus](../Tutorials/generic/Customizable-GUI.md#command-and-close-buttons).
    - **Placeholders de liste de visiteurs.** `%[gamemode]_island_visitors_list%` et `%[gamemode]_visited_island_visitors_list%` donnent les noms des joueurs qui visitent une île. Voir [Placeholders](Placeholders.md).
    - 🔡 **Formulaires de dialogue, panneaux paginés et sélecteurs de valeur** pour les développeurs d'addons. Voir [Documentation du Développeur](Developer-Documentation.md#dialog-forms).
    - **Noms de MythicMobs conservés.** Un mob MythicMobs qu'un addon fait apparaître sans nom conserve le nom d'affichage défini dans sa config MythicMobs.
    - 🐛 **Les objets avec composants de données** (comme les modificateurs d'attribut) ne sont plus remplacés par de l'air lors de leur relecture depuis la base de données.
    - 🐛 **Le nettoyage automatique (housekeeping) ne bloque plus le serveur.** Il n'enregistre que les mondes qu'il purge, un par tick, et ne fait rien sur le thread principal quand il n'y a rien à purger.
    - 🐛 **Corrections de protection.** Lancer des bouteilles d'expérience vérifie `EXPERIENCE_BOTTLE_THROWING` ; poser des objets sur des blocs vérifie le bloc cliqué ; la vérification de bannissement tient compte de l'équipe de l'île visée par le bannissement ; les événements de changement de rang indiquent le bon joueur et le bon rang précédent.
    - 🐛 **Un bundle de blueprints `default` manquant ou cassé** est signalé au démarrage, avec le nom du fichier à corriger.
    - 🐛 Également corrigés : la taille des copies de blueprints et les bateaux qui coulent après un collage ; les données de blocs Slimefun laissées par une purge (pas encore testé sur un vrai serveur Slimefun) ; l'ancien nom de matériau `GRASS` est désormais chargé comme `SHORT_GRASS` ; un message d'erreur trompeur « Could not hook with Vault » au démarrage.

    🔺 **Les blueprints enregistrés par cette version ne sont pas destinés aux anciens serveurs.** Un blueprint enregistré par la 3.24.0 se charge toujours dans un ancien BentoBox, mais il est collé sans son remplissage d'air ou d'eau. Ne partage pas de blueprints nouvellement enregistrés avec des serveurs sous la 3.23.7 ou une version antérieure.

    🔺 **Les invitations d'équipe expirent désormais.** Les invitations ouvertes au moment de la mise à niveau disposent d'une période d'expiration complète à compter de leur première vérification. Règle `island.invite-expiry-hours` sur `0` pour que les invitations restent ouvertes indéfiniment, comme avant.

    ⚙️ **Note sur la configuration :** quatre paramètres sont ajoutés sous `island` dans `config.yml`. Chacun prend sa valeur par défaut si tu ne fais rien.

    | Paramètre | Par défaut | Ce qu'il fait |
    | --- | --- | --- |
    | `invite-expiry-hours` | `24` | Nombre d'heures pendant lesquelles une invitation d'équipe, de confiance ou de coopération reste ouverte. Avec `0`, elle n'expire jamais. |
    | `locked-border.show` | `true` | Afficher la bordure d'une île verrouillée au joueur qui en est refoulé. |
    | `locked-border.color` | `RED` | Couleur de cette bordure : `RED`, `GREEN` ou `BLUE`. |
    | `paste-time-budget` | `10` | Millisecondes par tick pour le collage et la copie de blueprints. Baisse-le si la création d'îles cause du lag ; `0` reproduit l'ancien comportement. |

    🔡 **Note sur les locales :** nouvelles clés pour la commande uninvite, les drapeaux `CREEPER_BLOCK_DAMAGE` et `PVP_OUTSIDE_ISLANDS` et les sélecteurs de valeur (`panels.picker`). Elles sont ajoutées automatiquement aux fichiers de locale existants et sont traduites dans toutes les langues fournies.

    [Release v3.24.0](https://github.com/BentoBoxWorld/BentoBox/releases/tag/3.24.0)

??? note "Nouveautés dans v3.23.7 — couleurs des rangs avec les anciens fichiers de locale & indications de clic"
    **Publié :** 11 novembre 2026

    Une petite version de correction. Aucun changement de `config.yml` ou de modèle de panneau. Compatibilité : Paper Minecraft 1.21.5 – 26.3, Java 25+.

    - 🔺 **Les drapeaux de protection semblaient impossibles à modifier.** Sur les serveurs dont les fichiers de locale ont été écrits à l'origine par BentoBox 3.12 ou une version antérieure, tous les rangs de l'info-bulle d'un drapeau de protection s'affichaient dans le même cyan : les rangs autorisés, bloqués et minimaux paraissaient identiques et un clic semblait sans effet. Avec les anciens fichiers de locale, les rangs s'affichent de nouveau en vert, rouge et vert foncé. Cela a également affecté le filtre de rang du menu d'équipe et le panneau des Rangs de Commande.
    - 🔡 **Indications de clic rétablies dans neuf langues.** Le tchèque, l'allemand, l'espagnol, le français, l'italien, le japonais, le letton, le polonais et le turc n'avaient pas les indications « Clic gauche / Clic droit » sur les drapeaux de protection ni les indications « Cliquer pour basculer / ouvrir » sur les paramètres. Les mises en page italiennes et la ligne turque du rang bloqué sont également corrigées.

    🔡 **Rafraîchis tes fichiers de locale** si tu as effectué une mise à niveau depuis une ancienne version de BentoBox. BentoBox n'écrase jamais le texte de locale existant : un serveur mis à niveau au fil de nombreuses versions conserve donc les formulations de sa première installation. Voir [Langues et Messages](About/Multilingual.md#troubleshooting) pour la marche à suivre.

    [Release v3.23.7](https://github.com/BentoBoxWorld/BentoBox/releases/tag/3.23.7)

??? note "Nouveautés dans v3.23.6 — types d'entités toujours autorisés & correctif du chargement des blueprints"
    **Publié :** 7 novembre 2026

    Aucun changement de `config.yml`. Compatibilité : Paper Minecraft 1.21.5 – 26.3, Java 25+.

    - 🔡 **Types d'entités toujours autorisés (`ALLOW_MOBS`).** Un nouveau paramètre de monde dans le panneau des paramètres d'administration de chaque mode de jeu (icône lingot de fer) liste les types d'entités qui apparaissent même lorsque l'apparition des animaux ou des monstres est désactivée, au niveau du monde et de l'île. Le Golem de fer figure sur la liste par défaut, afin que les fermes à fer des villages continuent de fonctionner. La liste de blocage **Génération de Mobs Global** reste prioritaire si un type figure sur les deux. Permission : `[gamemode].admin.settings.ALLOW_MOBS`. Voir [Priorité d'apparition des mobs](Island-Protection,-Flags-&-Ranks.md#mob-spawning-precedence).
    - 🔺 **« All blueprints loaded » pouvait ne jamais se déclencher.** Lorsque plusieurs modes de jeu chargeaient leurs blueprints en même temps, BentoBox pouvait manquer une fin de chargement et ne jamais atteindre son état prêt : les hooks `allLoaded()` des addons, les commandes qui attendent cet état et `BentoBoxReadyEvent` ne s'exécutaient jamais. Corrigé, ainsi que quatre conflits similaires entre le thread principal et les tâches asynchrones.
    - 📊 **bStats :** les commandes échouées indiquent désormais comme raison la clé de locale vue par le joueur et sont comptées par serveur ; un nouveau graphique `worldSize` indique la taille sur disque des mondes d'îles par tranche.
    - Correction d'un faux message `File not found` au premier démarrage, provenant du nouveau stockage des paramètres de monde du cœur.

    🔺 **Fermes à fer :** là où l'apparition des animaux avait été désactivée pour arrêter les golems, les golems apparaîtront de nouveau. Retire le Golem de fer des « Types d'entités toujours autorisés » pour retrouver l'ancien comportement.

    🔺 **Nouveau stockage de données :** la liste d'autorisation est enregistrée par BentoBox pour chaque mode de jeu, et non dans le `config.yml` du mode de jeu — `plugins/BentoBox/database/CoreWorldSettings/<GameMode>.json` en fichier plat, la table `WorldSettings` en SQL/Mongo.

    🔡 **Note sur les locales :** nouvelles clés sous `protection.flags.ALLOW_MOBS` (`name`, `description`, `always`, `flags`). Les fichiers de locale personnalisés qui ne les contiennent pas affichent le nom des clés.

    [Release v3.23.6](https://github.com/BentoBoxWorld/BentoBox/releases/tag/3.23.6)

??? note "Nouveautés dans v3.23.5 — protection TNT du Sulfur Cube & tirets bas dans `/island go`"
    **Publié :** 31 octobre 2026

    Une version de correction de bugs. Aucun changement de `config.yml`, de locale ou de modèle de panneau. Compatibilité : Paper Minecraft 1.21.5 – 26.3, Java 25+.

    - 🔺 **Les explosions du Sulfur Cube suivent désormais les flags TNT.** Un Sulfur Cube ayant absorbé de la TNT explosait en tant que lui-même et non en tant que TNT amorcée : il n'était donc pas vérifié par `TNT_DAMAGE` et pouvait détruire des constructions sur des îles où les dégâts de TNT sont désactivés. Ses explosions suivent désormais `TNT_DAMAGE` sur les îles et `WORLD_TNT_DAMAGE` en dehors, pour les dégâts aux blocs comme aux entités. Un joueur qui allume un Sulfur Cube avec un briquet ou une boule de feu est vérifié par `TNT_PRIMING`, comme pour un bloc de TNT. L'allumage par la redstone, les distributeurs ou d'autres explosions n'a pas de joueur, donc `TNT_PRIMING` ne peut pas s'appliquer, mais l'explosion suit toujours `TNT_DAMAGE`. Les serveurs antérieurs à Minecraft 26.2 n'ont pas de Sulfur Cube, donc rien ne change pour eux.
    - 🐛 **`/island go` traite les tirets bas comme des espaces.** `/island go happy_place` trouve désormais un foyer nommé `Happy Place`. Une correspondance exacte reste prioritaire, et un nom qui correspond à plusieurs destinations est refusé plutôt que deviné. Voir [Trouver le bon foyer](About/IslandManagement.md#homes).

    **Note AOneBlock :** AOneBlock est livré avec `TNT_DAMAGE: true` par défaut, donc les explosions de Sulfur Cube y font toujours des dégâts, sauf si tu le régles sur `false`.

    [Release v3.23.5](https://github.com/BentoBoxWorld/BentoBox/releases/tag/3.23.5)

??? note "Nouveautés dans v3.23.4 — arrivée sûre dans l'End & utilisation de l'inventaire dans les panneaux"
    **Publié :** 17 octobre 2026

    Une version de correction de bugs. Aucun changement de `config.yml`, de locale ou de modèle de panneau. Compatibilité : Paper Minecraft 1.21.5 – 26.3, Java 25+.

    - 🐛 **Le portail de l'End ne fait plus tomber les joueurs dans le vide.** Avec `create-obsidian-platform: false`, le joueur était envoyé directement à la destination du portail, qu'il y ait un sol ou non. Les arrivées dangereuses dans l'End mènent désormais à l'emplacement sûr le plus proche, puis au bloc le plus haut, puis à une capsule. Les événements de portail répétés pendant que le joueur se tient dans le portail sont annulés, afin qu'il ne soit pas envoyé au spawn vanilla de l'End. Les arrivées déjà sûres téléportent toujours instantanément, et rien ne change lorsque la plateforme est activée. Les capsules de sécurité placent désormais le joueur au centre du bloc.
    - ✨ **Utilise ton propre inventaire pendant qu'un panneau est ouvert.** Les joueurs peuvent prendre, poser, échanger et jeter des objets (Q / Ctrl+Q) et utiliser des sacs dans leur propre inventaire pendant qu'un panneau BentoBox comme `/island settings` est ouvert. Les clics avec Maj, la collecte par double-clic et les glissements qui touchent un emplacement du panneau restent bloqués, pour que les objets ne puissent pas se retrouver dans le panneau.
    - 🧩 **API des addons :** `PanelListener` a une nouvelle méthode par défaut, `allowsPlayerInventoryClicks()`, qui retourne `false`, donc les panneaux dotés d'un écouteur (comme les sélecteurs d'icône de Challenges et Biomes) se comportent comme avant. Retourne `true` pour l'activer. Voir [Templated Panel](../Tutorials/api/Templated-Panel.md#listener-method). `Addon.getConfig()` retourne désormais une configuration vide au lieu de `null` lorsque l'addon n'a pas de `config.yml`, donc `saveConfig()` ne lève plus d'exception.

    [Release v3.23.4](https://github.com/BentoBoxWorld/BentoBox/releases/tag/3.23.4)

??? note "Nouveautés dans v3.23.3 — correction de la duplication d'obsidienne & modèle Command Ranks"
    **Publié :** 3 octobre 2026

    Une version de correction de bugs et de panneaux. Aucun changement dans `config.yml` ou les locales. Compatibilité : Paper Minecraft 1.21.5 – 26.3, Java 25+.

    - 🐛 **La duplication par trempage d'obsidienne corrigée.** Avec OBSIDIAN_SCOOPING, la lave était distribuée une tick après le clic sans revérification, donc miner l'obsidienne dans cette tick donnait à la fois l'obsidienne et la lave, et déplacer le seau de la main pouvait donner de la lave sans utiliser de seau. Les deux sont maintenant revérifiées d'abord. **La mise à jour est recommandée pour chaque serveur avec OBSIDIAN_SCOOPING activé.**
    - ⚙️ **Panneau Command Ranks personnalisable.** Présenté par le nouveau `panels/command_ranks_panel.yml` (écrit au premier démarrage ; la copie propre d'un mode de jeu prend précédence), avec les boutons `COMMAND`, `NEXT` et `PREVIOUS`. Il pagine maintenant à 45 commandes — l'ancien panneau laissait silencieusement tomber chaque commande après la 49e. Voir [Personnalisation du panneau Command Ranks](Island-Protection,-Flags-&-Ranks.md#customizing-the-command-ranks-panel).
    - ✨ **Améliorations du panneau de paramètres.** `/island settings` s'ouvre dans le mode Basic/Advanced/Expert que le joueur a choisi en dernier, et les onglets Protection et Paramètres partagent un mode (le panneau admin s'ouvre toujours en Expert). Command Ranks cache les sous-commandes pour lesquelles le joueur n'a pas la permission (les ops voient tout). L'icône Break Spawners n'affiche plus l'infobulle de l'œuf de reproduction du jeu.
    - 🐛 **L'`auto-load` de Multiverse respectée.** Depuis 3.22.0, le crochet Multiverse réinitialisait `auto-load: false` sur chaque monde BentoBox à chaque démarrage. Il est maintenant défini uniquement lorsque BentoBox importe un monde pour la première fois ; les entrées Multiverse existantes sont laissées telles que configurées.
    - 🧩 **API Addon :** les commandes administrateur `deaths set|add|remove|reset` déclenchent `PlayerDeathsChangedEvent` (monde, joueur, action, montant, anciens et nouveaux décomptes), donc Level peut suivre les changements administrateur. Il n'est pas déclenché pour les morts naturelles.

    [Release v3.23.3](https://github.com/BentoBoxWorld/BentoBox/releases/tag/3.23.3)

??? note "Nouveautés dans v3.23.1 — Support Minecraft 26.3 & panneaux de paramètres basés sur des modèles"
    **Publié :** 25 septembre 2026

    Compatibilité : Paper Minecraft 1.21.5 – 26.3, Java 25+.

    - 🎮 **Support Minecraft 26.3 « Wilderness Bound ».** Les nouveaux coussins sont protégés par les drapeaux existants — placer nécessite PLACE_BLOCKS, frapper ou tirer nécessite BREAK_BLOCKS, et s'asseoir nécessite RIDING — et les lits de paille sont protégés par BED, donc les visiteurs ne peuvent plus dormir dans (et utiliser) les lits de paille d'une île. Aucun nouveau drapeau. À la sortie, Paper 26.3 n'était disponible qu'en builds alpha (testé sur la build 41).
    - ⚙️🔡 **Panneaux de paramètres personnalisables.** `/island settings` et `/admin settings` sont construits à partir de `panels/settings_panel.yml` et `panels/admin_settings_panel.yml`, écrits au premier démarrage. La disposition des onglets, les drapeaux épinglés, le titre du panneau et l'ordre de la description d'un drapeau peuvent être personnalisés ; les valeurs par défaut ressemblent exactement aux anciens panneaux. Voir [Personnalisation du Panneau de Paramètres](Island-Protection,-Flags-&-Ranks.md#customizing-the-settings-panel).
    - 🐛 **Les îles supprimées ne comptent plus contre un joueur.** Après une réinitialisation ou `/[admin] delete`, l'île restait dans l'index par joueur jusqu'au redémarrage, qui bloquait les transferts (« le joueur possède déjà N îles ») et confondait `/[admin] delete`.
    - 🐛 Le `fallback:` d'un bouton modèle s'affiche maintenant correctement.

    🔡 **Note sur les locales :** Une nouvelle clé, `panels.settings.title`, définit le titre du panneau de paramètres séparément des noms de tabs. Les fichiers de locale personnalisés sans elle reviennent au texte fourni. La disposition du descriptif des drapeaux (`protection.panel.flag-item.description-layout`) peut maintenant utiliser les espaces réservés `[ranks]` et `[tooltips]`, mais reste inchangée à moins que tu n'optes.

    [Release v3.23.1](https://github.com/BentoBoxWorld/BentoBox/releases/tag/3.23.1)

??? note "Nouveautés dans v3.23.0 — setrank prêt pour la console"
    **Publié :** 19 septembre 2026

    Compatibilité : Paper Minecraft 1.21.x – 26.2, Java 25+.

    - 🔡 **`/[admin] setrank` fonctionne depuis la console.** Nouvelle syntaxe `/[admin] setrank <player> <rank> [island owner | x,y,z]`, rétrocompatible. Les rangs peuvent être donnés par mot-clé, nom traduit ou numéro ; la bonne île est choisie lorsque le joueur possède une île et est membre d'une autre ; et une île peut être nommée par son centre. La complètion par tab était décalée d'un et est corrigée. Le joueur affecté est informé que son rang a changé — voir le [tableau de commandes](Commands.md#admin-commands) ci-dessus.
    - 💡 **Changement de comportement :** sans argument d'île, `setrank` agit maintenant sur l'île dont le joueur est *membre* plutôt que sur sa propre île, donc ne peut plus accidentellement rétrograder un propriétaire. Définir `owner` est refusé avec un pointeur vers `setowner`.
    - 🐛 **Spam de métadonnées de console corrigé.** Les cartes de métadonnées de joueur et d'île sont maintenant thread-safe. Une carte corrompue levait auparavant `NoSuchElementException` à chaque mouvement de joueur (vu via Border) jusqu'au redémarrage.

    🔡 **Note sur les locales :** `commands.admin.setrank` a gagné `cannot-set-owner`, `already-rank` et `admin-changed-rank` ; `unknown-rank` prend maintenant `[rank]` et `[ranks]`. Toutes les 24 locales fournies sont mises à jour ; ajoute les nouvelles clés à tout fichier de locale personnalisé.

    [Release v3.23.0](https://github.com/BentoBoxWorld/BentoBox/releases/tag/3.23.0)

??? note "Nouveautés dans v3.22.4"
    **Publié :** 6 septembre 2026

    Une version de correction de bugs et de performance. Compatibilité : Paper Minecraft 1.21.x – 26.2, Java 25+.

    - 🔡 **`/[admin] info <player>` affiche toutes les îles.** Toutes les îles d'un joueur dans le monde (possédées et équipe) sont listées, chaque bloc précédé du nom de l'île, et un nouvel argument optionnel `[island name]` en choisit une — voir le [tableau de commandes](Commands.md#admin-commands) ci-dessus. L'appariement des noms est indulgent (exact, puis insensible à la casse et aux espaces, puis préfixe unique), les noms multi-mots n'ont pas besoin de guillemets, et la complètion par tab offre les noms d'îles et de foyers du joueur.
    - ⚙️ **Limite d'historique d'îles.** Une nouvelle option `island.history.max-entries` dans `config.yml` limite le nombre d'entrées d'historique (journal) que chaque île conserve ; les plus anciennes sont supprimées en premier. La valeur par défaut **`0`** signifie illimitée, donc les serveurs existants conservent leur comportement actuel. Le plafonnement peut sous-compter l'espace réservé des membres historiques une fois que les anciennes entrées `JOINED` sont supprimées.
    - 🐛 **La purge ne plante plus.** `/[admin] purge <days> confirm` échouait avec `IslandEvent may only be triggered synchronously` sur la première île complètement récoltée et laissait sa ligne de base de données derrière elle. Les événements d'îles sont maintenant déclenchés sur le thread principal après la suppression de région asynchrone.
    - 🐛 **Les étiquettes de sous-commande ne changent plus.** Taper un alias tel que `/ob h` renommait la commande `go` partagée en `h` dans la complètion par tab et l'aide de tout le monde — beaucoup plus visible depuis l'enregistrement Brigadier en 3.22.0. Corrigé ; les alias `home` / `h` ne changent pas.
    - 🐛 **Les têtes des joueurs se résolvent via le serveur.** Les têtes des joueurs en ligne proviennent de leur profil vivant et tout le monde d'autre est recherché dans le cache de profil propre de Paper avant de revenir à mc-heads ou Mojang, donc les panneaux comme TopBlock affichent les vraies têtes au lieu de Steve après les limites de débit.
    - ⚡ Performance : les vérifications de limites n'allouent plus, les balayages de cartes utilisent des itérateurs, et une instance GSON partagée remplace la construction par appel.

    🔡 **Note sur les locales :** `commands.admin.info.parameters` lit maintenant `<player> [island name]` et une nouvelle clé `commands.admin.info.island-name` a été ajoutée. Toutes les 24 locales fournies sont mises à jour ; si tu maintiens un fichier de locale personnalisé, ajoute la nouvelle clé ou le bloc d'info administrateur affichera la clé brute pour la ligne du nom de l'île.

    [Release v3.22.4](https://github.com/BentoBoxWorld/BentoBox/releases/tag/3.22.4)

??? note "Nouveautés dans v3.22.3 — désactivation de bStats et Paper 26.2"
    **Publié :** 22 août 2026

    Principalement une version de correction de bugs et d'API. Compatibilité : Paper Minecraft 1.21.5 – 26.2, Java 25+.

    - ⚙️ **Désactivation des métriques bStats.** Une nouvelle option `general.metrics` dans `config.yml` (par défaut **`true`**) te permet de désactiver les statistiques d'utilisation anonymes et agrégées de BentoBox sans toucher au commutateur global dans `plugins/bStats/config.yml`, qui désactive bStats pour tous les plugins du serveur. Règle-la à `false` et **redémarre** — le collecteur est enregistré au démarrage, donc `/bbox reload` ne suffit pas. Aucune donnée personnelle n'est jamais envoyée ; consulte [Confidentialité et collecte de données](Privacy.md).
    - 🔺 **Construit contre Paper 26.2 et Adventure 5.** Auteurs d'addons : Adventure 5 scelle `Component` (Mockito ne peut plus le simuler) et remplace `ClickEvent.value()` par `payload()`. Les addons déjà déployés sur un serveur 26.2 peuvent être affectés à l'exécution ; recompiler contre BentoBox 3.22.3 met à surface les problèmes à la compilation — consulte [PR #3067](https://github.com/BentoBoxWorld/BentoBox/pull/3067) pour la liste complète des suppressions. Les administrateurs du serveur n'ont rien à faire.
    - 🔲 **Disposition de grille de dialogue pour les développeurs d'addons.** `DialogBuilder#columns(int)` dispose les boutons d'un dialogue multi-action dans une grille au lieu de la liste par défaut de deux colonnes, et `DialogButton` gagne une largeur (1–1024) plus `withWidth(int)`. Les appelants existants ne sont pas affectés.
    - 🐛 **Les erreurs HTTP 429 des têtes de joueur arrêtées.** L'ouverture d'un panneau avec des têtes de joueur (une liste top-dix, par exemple) pouvait inonder la console d'erreurs HTTP 429 de `sessionserver.mojang.com`, car les têtes livrées sans données de texture étaient re-résolues à chaque ouverture. Les têtes sans texture se dégradent maintenant en une tête simple, et une récupération échouée n'évince plus une tête en cache qui fonctionne déjà.
    - 🐛 **Les nombres YAML se chargent dans le type de champ déclaré.** Une valeur de configuration telle que `20`, écrite sans point décimal, se charge maintenant correctement dans les champs `double`, `float` et `long` au lieu de lever `ClassCastException`.
    - 🐛 **Les noms de couleur littéraux dans les panneaux.** Le panneau de gestion affichait les noms d'addons comme `whiteChallenges` après une refonte des couleurs ; corrigé.
    - 📄 Schémas JSON publiés (brouillon 2020-12) pour les formats de fichier `.blueprint` et bundle de modèles.

    [Release v3.22.3](https://github.com/BentoBoxWorld/BentoBox/releases/tag/3.22.3)

??? note "Nouveautés dans v3.22.2"
    **Publié :** 10 août 2026

    Un correctif de bug au-dessus de la 3.22.0 — pas de nouvelles fonctionnalités, clés de configuration ou modifications de locale ; un remplacement sans problème. Il n'y a pas de version 3.22.1. Compatibilité : Paper Minecraft 1.21.5 – 26.2, Java 25+.

    - 🔺 🐛 **Les recherches de noms de joueurs se résolvent au bon compte.** `/[player_command] team trust <name>` et `/[player_command] info <name>` pouvaient répondre silencieusement pour un UUID qui n'avait pas porté ce nom depuis des mois : les enregistrements de noms remplacés n'étaient jamais supprimés de la base de données, et la recherche prenait la première correspondance. Les noms sont maintenant appairés sans tenir compte de la casse, les enregistrements périmés sont supprimés, et les joueurs en ligne sont vérifiés en premier. **Fais une sauvegarde avant la mise à jour** — les bases de données existantes se réparent au fil de la connexion des joueurs (la purge s'exécute une fois par renommage, pas par connexion) et aucune migration manuelle n'est nécessaire.
    - 🐛 **Les joueurs Bedrock peuvent à nouveau utiliser les panneaux.** Geyser développe un appui en plusieurs paquets de clic Java dans le même tick, et la vérification `panel.click-cooldown-ms` introduite dans 3.22.0 avalait celle qui importait — chaque appui recevait `slow-down` et rien ne se produisait. Les clics du même tick sont maintenant traités comme un geste ; la protection contre les abus reste inchangée à un clic porteur d'action par tick.
    - 🐛 **Un addon désactivé ne laisse plus les commandes cassées derrière lui.** Un mode de jeu abandonné pour une dépendance manquante (ChunkBlock sans Level, par exemple) conservait ses commandes enregistrées, et chaque sous-commande levait une NPE. Les commandes, les drapeaux et les écouteurs sont maintenant tous retirés quand un addon échoue à s'activer.
    - 🐛 **Revenir d'un nether standard te débarque sur ton propre île.** Avec un nether partagé et `create-and-link-portals: false` (le défaut d'AOneBlock), les joueurs revenant par un portail étaient débarqués sur l'île qui s'assied la plus proche de 0,0. La destination tombe maintenant sur l'emplacement personnel de l'île.

    [Release v3.22.2](https://github.com/BentoBoxWorld/BentoBox/releases/tag/3.22.2)

??? note "Nouveautés dans v3.22.0 — commandes Brigadier"
    **Publié :** 1er août 2026

    Une version consacrée aux commandes et à leur visibilité. Compatibilité : Paper Minecraft 1.21.5 – 26.2, Java 25+.

    - ⚙️ 🔺 **Les commandes sont désormais enregistrées via l'API Brigadier de Paper.** Les joueurs voient les sous-commandes et les complétions de BentoBox *pendant* qu'ils tapent — `/island t…` propose `team` directement dans la barre de chat — au lieu que le client ne sache rien avant la touche entrée ou TAB. L'arbre des sous-commandes est annoncé jusqu'à une profondeur de 4 ; les sous-commandes plus profondes fonctionnent toujours, elles ne sont simplement pas annoncées à l'avance. Les alias et la forme `plugin:label` sont envoyés comme des redirections plutôt que comme des arbres dupliqués. Une nouvelle option `general.brigadier-commands` dans `config.yml` est activée **par défaut** ; passe-la à `false` puis lance `/bbox reload` pour revenir à l'ancienne command map si un autre plugin entre en conflit. BentoBox bascule également automatiquement s'il ne parvient pas à s'accrocher au registrar.
    - 🔺 **Les recherches de structures sont supprimées automatiquement dans les mondes qui n'en génèrent pas.** Un cartographe tirant un échange de carte d'explorateur — ou un Œil de l'Ender, un dauphin, une carte au trésor — lançait une recherche de structure synchrone qui ne pouvait jamais aboutir dans un monde vide : elle balayait jusqu'à la limite du rayon et dépassait le chien de garde de 60 secondes. BentoBox demande maintenant au générateur du monde s'il place des structures et saute la recherche dans le cas contraire, **sans aucune configuration**. AOneBlock et BSkyBlock en bénéficient automatiquement ; SkyGrid, Boxed, CaveBlock et AcidIsland ne sont pas concernés puisqu'ils génèrent bien des structures. Une entrée `structures` à `true` par monde force toujours l'activation d'une structure, ce qui sert de porte de sortie pour les mondes convertis contenant des structures préexistantes. Cela complète la liste `world.disabled-structures`, optionnelle, ajoutée en 3.20.0.
    - **`/island settings` s'ouvre désormais en plein monde.** Les joueurs qui ne se trouvaient sur aucune île et n'en possédaient pas obtenaient auparavant « Tu n'as pas d'île ! ». Le panneau s'ouvre maintenant avec un onglet **Protections du monde** en lecture seule, indiquant quels drapeaux de protection sont actifs pour le monde — c'est-à-dire exactement ce qui régit le joueur là où il se tient. Voir [Protection](Island-Protection,-Flags-&-Ranks.md#world-protection-view).
    - 🐛 **Les données mises en file d'attente par les addons pendant l'arrêt ne sont plus jetées.** Tout ce qu'un addon enregistrait depuis `onDisable()` était mis en file dans un pipeline de base de données qui avait déjà cessé de se vider, ce qui provoquait une perte de données silencieuse et intermittente à chaque redémarrage. Neuf addons fournis enregistrent leur état à la désactivation : Boxed, AOneBlock, Raft, Challenges, Limits, DragonFights, CheckMeOut, ControlPanel et InvSwitcher. Avec InvSwitcher, l'inventaire stocké périmé était ensuite réappliqué à la connexion, ce qui en faisait un retour en arrière et non une simple écriture perdue. Les écritures d'arrêt sont maintenant vidées avant la fermeture de la base de données.
    - 🐛 **Les commandes BentoBox fonctionnent de nouveau depuis les PNJ, les panneaux et les plugins d'interface.** L'enregistrement Brigadier avait sorti les commandes BentoBox de la command map Bukkit par laquelle les autres plugins passent, si bien qu'un PNJ exécutant `/oneblock go` renvoyait le message de permission refusée du serveur sans rien exécuter. Les commandes sont désormais également enregistrées dans la command map. Cela n'a affecté que les builds de développement de la 3.22.0.
    - 🐛 **`Island.setFlag` ne jette plus les écritures.** Définir un rang de protection sur une île qui n'avait pas encore d'entrée pour ce drapeau — c'est-à-dire toute île fraîchement créée — ne faisait silencieusement rien. Les drapeaux `SETTING` et `WORLD_SETTING` n'étaient pas concernés.
    - 🐛 **Les avertissements répétés restent limités.** Un joueur alternant entre deux messages de limite différents contournait entièrement le délai de 4 secondes entre notifications. Chaque message distinct est maintenant limité indépendamment.
    - 🐛 **Les jeux de marqueurs BlueMap restent dans leur propre monde.** Le jeu de marqueurs d'un addon n'apparaît plus dans la barre latérale de toutes les autres cartes du serveur, et `createMarkerSet()` / `removeMarkerSet()` ne lèvent plus d'exception pendant un `/bluemap reload`.
    - 🐛 **Ménage côté Multiverse.** Les mondes BentoBox reçoivent désormais `auto-load: false` même lorsque Multiverse les connaissait déjà, et l'enregistrement obsolète du monde de graine (`<world>/bentobox`) a été supprimé. Les entrées résiduelles existantes nécessitent toujours `/mv remove`.
    - 🐛 **Les drapeaux des addons écartés faute de dépendance sont nettoyés.** Un addon dont la dépendance obligatoire était absente avait déjà enregistré ses drapeaux et ses écouteurs avant d'être écarté, laissant des écouteurs se déclencher pour un monde qui n'a jamais existé.
    - **Six nouveaux graphiques bStats** indiquent les versions des addons et des modes de jeu, les niveaux d'API des addons, les paramètres modifiés par rapport à leurs valeurs par défaut, ainsi que comment et où les commandes échouent. Seuls le type d'échec et une clé de commande stable dérivée de la permission sont transmis — jamais les arguments ni les noms de joueurs.
    - 🔡 **Ajout de la traduction en chinois traditionnel (`zh-TW`)**, contribuée par @qwe664. Aucune clé de traduction existante n'a changé, les fichiers de langue personnalisés ne demandent donc aucun travail.

    [Release v3.22.0](https://github.com/BentoBoxWorld/BentoBox/releases/tag/3.22.0)

??? note "Nouveautés dans v3.21.0 — boîtes de dialogue modales"
    **Publié :** 22 juillet 2026

    Une version axée sur l'expérience joueur. Compatibilité : Paper Minecraft 1.21.5 – 26.2, Java 25+.

    - ⚙️ 🔡 **Boîtes de dialogue modales pour les actions à friction élevée.** Les confirmations de commandes sensibles, le sélecteur de destination de `/island go`, les invitations d'équipe et le choix du mode de jeu à la première connexion peuvent désormais apparaître sous forme de véritables boîtes de dialogue modales, que le joueur ne peut ni mal lire ni faire défiler sans les voir. Une nouvelle section `island.dialogs` dans `config.yml` contient un commutateur par flux — `confirmations`, `go-picker` et `team-invites` sont **activés** par défaut, `game-mode-selection` est **désactivé** par défaut car il est intrusif par conception. Les boîtes de dialogue nécessitent un serveur Minecraft 26+ ; sur toute version antérieure, chaque commutateur est ignoré et le comportement classique en chat/commande est utilisé, donc aucune action n'est nécessaire.
    - **Correspondance tolérante pour `/island go`.** `/island go myisland`, `hom`, ou un nom saisi avec la mauvaise casse ou une double espace parasite téléporte désormais le joueur là où il le souhaitait, au lieu d'échouer sur une correspondance exacte et d'afficher la liste complète. Voir [Emplacements du Foyer](About/IslandManagement.md#homes).
    - 🔡 **Note sur les locales :** de nouvelles clés de dialogue (`general.dialogs.*`, ainsi que des clés de dialogue et de sélecteur sous les commandes de confirmation, `island go` et d'invitation d'équipe) ont été ajoutées aux 22 locales fournies. Régénère ou mets à jour tout fichier de locale personnalisé.
    - 🔧 **Les développeurs de compléments** disposent de la même API `world.bentobox.bentobox.api.dialogs` que celle utilisée par le cœur — voir [Boîtes de dialogue modales](Developer-Documentation.md#modal-dialogs).

    [Release v3.21.0](https://github.com/BentoBoxWorld/BentoBox/releases/tag/3.21.0)

??? note "Nouveautés dans v3.20.0 — suggestions de commandes & suppression des structures dans le cœur"
    **Publié :** 11 juillet 2026

    Une version de confort. Compatibilité : Paper Minecraft 1.21.5 – 26.2, Java 25+. Rien ne change à la mise à niveau, sauf si tu activises explicitement une option.

    - 🔡 ⚙️ **Suggestions de commandes « voulais-tu dire ».** Une commande mal tapée comme `/teams` ou `/island invit Floris` propose désormais la commande BentoBox la plus proche — cliquable, ou acceptée en tapant `yes`/`y` dans les 30 secondes — au lieu d'afficher le texte d'aide. Les suggestions correspondent aux libellés et aux alias de toutes les arborescences de commandes, sont filtrées par permission, et utilisent le monde du mode de jeu où se trouve le joueur pour lever l'ambiguïté. Deux nouveaux commutateurs sous `general.did-you-mean` dans `config.yml` — `unknown-commands` et `subcommands` — tous deux **activés** par défaut ; mets l'un ou l'autre à `false` puis `/bbox reload` pour désactiver.
    - ⚙️ 🔺 **Suppression des structures vanilla au niveau du cœur pour chaque mode de jeu.** Désactiver une structure vanilla est désormais un unique paramètre du cœur au lieu d'une tâche par complément. Une nouvelle liste `world.disabled-structures` dans `config.yml` (appliquée à chaque Overworld/Nether/End BentoBox) empêche les structures listées de se générer **et** les ignore dans les recherches de structures — `/locate`, Yeux de l'Ender, cartes d'explorateur/au trésor, dauphins et échanges de cartographe villageois — corrigeant le gel du thread principal de `/locate` de longue date et les fuites de structures près du spawn. Les clés sont insensibles à la casse et aux séparateurs (`trial_chambers`, `ancient-city`). Un mode de jeu peut surcharger la liste structure par structure. **La liste est vide par défaut, donc le comportement est inchangé jusqu'à ce que tu l'activises.**
    - 🔌 **Hook Nexo.** BentoBox peut désormais placer et détecter les blocs et objets personnalisés [Nexo](https://nexomc.com/), aux côtés des autres intégrations d'objets personnalisés.
    - 🔌 **Placement de blocs Oraxen.** `OraxenHook.placeBlock` expose le placement de blocs personnalisés Oraxen aux compléments, à l'image des autres hooks de blocs personnalisés.
    - 🔡 **Note sur les locales :** trois nouvelles clés `general.did-you-mean` ont été ajoutées aux 22 locales fournies, et la clé manquante préexistante `commands.admin.team.setowner.specify-island` a été remplie dans chaque fichier non anglais. Régénère ou mets à jour tout fichier de locale personnalisé.

    [Release v3.20.0](https://github.com/BentoBoxWorld/BentoBox/releases/tag/3.20.0)

??? warning "Nouveautés dans v3.19.0 — Lits/ancres de respawn maintenant honorées"
    **Publié :** 8 juillet 2026

    Compatibilité : Paper Minecraft 1.21.5 – 26.2, Java 25+.

    - 🔡 **Nouveau drapeau de protection `FISHING`.** Empêche les joueurs de pêcher dans les zones protégées depuis l'extérieur de l'île (le drapeau vérifie la position du crochet). Par défaut au rang visiteur, donc rien ne change jusqu'à ce que tu l'augmentes.
    - 🔺 **Les respawns au lit et à l'ancre de respawn sont maintenant honorés.** Mourir sur une île te rend désormais à ton lit ou à ton ancre de respawn chargée si elle se trouve sur une île dont tu es membre. Contrôlé par le nouveau paramètre mondial `BED_ANCHOR_RESPAWN` (**activé par défaut**) ; les serveurs sensibles à l'économie qui veulent l'ancien comportement « toujours respawn à l'accueil de l'île » devraient le désactiver.
    - 🐛 **Le portail de sortie de l'End ne te jette plus au spawn du monde.** Sauter par le portail de sortie de l'End t'achemine maintenant vers ton accueil d'île sûr sur les serveurs multi-modes de jeu.
    - 🐛 **Les cadres et peintures survivent aux plans.** Les cadres conservent leur orientation et leur contenu, et les peintures restaurent leur œuvre d'art, au lieu de disparaître ou de faire face à la mauvaise direction.
    - 🔡 **Récupérer les îles en attente de suppression.** Le nouveau `/[admin] undelete`, un `/[admin] delete` debout (sans argument joueur), et une invite de confirmation sur `/[admin] register` peuvent maintenant sauver les îles supprimées en douceur avant que leurs fichiers de région soient purgés (voir le tableau Commandes d'Administration par Mode de Jeu ci-dessus).
    - ⚙️ **La couche d'île BlueMap survit aux recharges.** Les épingles de propriétaire et les boîtes de zone ne disparaissent plus après `/bluemap reload`. Une nouvelle section `bluemap` dans `config.yml` ajoute les commutateurs `island-markers` et `island-areas` (tous deux par défaut `true`), reflétant les commutateurs Dynmap, plus la personnalisation des marqueurs.
    - ⚙️ **Icônes de bouton de panneau d'équipe configurables + texte membre/prospect.** Les boutons STATUS, RANK-filter et INVITE du panneau d'équipe honorent désormais le `icon:` défini dans `team_panel.yml`, et le nom et la description du bouton membre/prospect sont maintenant commandés par les clés de locale. Les valeurs par défaut reproduisent exactement l'apparence précédente.
    - ⚡ **Le spam de clic GUI Paramètres n'augmente plus le MSPT.** Le spam de clic `/is settings` est passé de ~30-40 MSPT à négligeable via l'actualisation du panneau en place et un cache de traduction.

    [Release v3.19.0](https://github.com/BentoBoxWorld/BentoBox/releases/tag/3.19.0)

??? warning "Nouveautés dans v3.18.0 — Support Minecraft 26.2 nécessite Java 25 (serveur)"
    **Publié :** 27 juin 2026

    - 🔺 **Support Minecraft 26.2 + Java 25.** BentoBox fonctionne désormais sur la ligne Minecraft 26.x (26.2 supporté à l'exécution) et la compilation a migré vers la chaîne d'outils Java 25. **Ton serveur doit fonctionner sur une build Paper capable de Java 25 pour la ligne 26.x.** Les jars d'addon déjà compilés continuent à fonctionner sans modification — seuls les *développeurs* d'addon recompilant contre cette version doivent passer leur propre compilation à Java 25. Compatibilité : Paper Minecraft 1.21.5 – 26.2, Java 25+.
    - ⚙️ **Bascules de marqueur/zone Dynmap pour île.** Une nouvelle section `dynmap` dans `config.yml` ajoute les interrupteurs `island-markers` (l'icône maison au centre de chaque île) et `island-areas` (la boîte de bordure de zone protégée). Les deux sont par défaut `true`, préservant le comportement existant ; règle l'un d'eux à `false` et exécute `/bbox reload` pour masquer ces superpositions sur les serveurs où les îles denses inondent la carte.
    - **Gestion des bonus de plage d'administration.** Nouvelles commandes `/[admin] range removebonus` et `/[admin] range purgebonus` qui effacent les bonus de plages de protection d'une île ou de toutes les îles — idéal après désinstallation d'un addon qui les accordait (voir le tableau des Commandes d'Administration par Mode de Jeu ci-dessus).
    - 🐛 `/is team setowner` n'est plus bloqué par la limite d'île lors du transfert à un membre d'équipe existant.
    - 🐛 Le crochet Vault réessaye maintenant après l'activation des addons, corrigeant l'intégration d'économie qui dépendait de l'ordre de chargement.

    [Release v3.18.0](https://github.com/BentoBoxWorld/BentoBox/releases/tag/3.18.0)

??? note "Nouveautés dans v3.18.1"
    **Publié :** 1er juillet 2026

    Maintenance release.

    - 🐛 **Les titres et noms multilignes conservent leur couleur.** Le texte après la première ligne d'une infobulle GUI ne retombe plus sur le violet par défaut — le sérialiseur réémet désormais la couleur active (et les décorations) après chaque nouvelle ligne, corrigeant les infobulles sur tous les addons.

    [Release v3.18.1](https://github.com/BentoBoxWorld/BentoBox/releases/tag/3.18.1)
