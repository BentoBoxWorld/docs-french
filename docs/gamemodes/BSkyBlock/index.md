# BSkyBlock

Le classique. Une minuscule île, un arbre, un coffre, et le vide s'étendant dans toutes les directions. C'est tout ce que reçoivent tes joueurs — et d'une manière ou d'une autre, c'est jamais assez. Ils passeront des heures à agrandir cette île, à chasser les ressources, à relever les défis, et à grimper dans les classements de niveau. Puis ils reviendront demain et recommenceront.

**BSkyBlock** est le mode de jeu SkyBlock pour BentoBox, et le successeur du légendaire **ASkyBlock** qui a popularisé le genre. Si tu veux exécuter SkyBlock, c'est par où commencer.

Créé et maintenu par [tastybento](https://github.com/tastybento).

{{ addon_description("BSkyBlock") }}

## Histoire
**BSkyBlock** est l'évolution d'**ASkyBlock** pour les versions de serveur Minecraft plus récentes.

## Installation

0. Installe BentoBox et exécute-le sur le serveur au moins une fois pour créer ses dossiers de données.
1. Place ce jar dans le dossier addons du plugin BentoBox.
2. Redémarre le serveur.
3. L'addon créera des mondes et un dossier de données contenant un fichier config.yml.
4. Arrête le serveur.
5. Modifie le fichier config.yml selon tes préférences.
6. Supprime tous les mondes créés par défaut si tu as apporté des modifications qui les affecteraient.
7. Redémarre le serveur.

## Config.yml

Le config.yml est similaire à ASkyBlock mais *pas le même*. Attention : la distance entre les îles et la portée de protection sont des **valeurs de rayon** donc la taille de l'île sera deux fois ces valeurs en blocs ! De plus, la distance entre les îles sera définie automatiquement à une limite de chunk (un multiple de 16 blocs).

!!! info "`island.teams-disabled`"
    Désactive le système d'équipes dans les mondes BSkyBlock. Les joueurs ne peuvent plus inviter, accepter une invitation, expulser, quitter, promouvoir, rétrograder ni changer le propriétaire de l'île. La confiance et la coop marchent toujours. Après l'avoir activé, lance une fois `/bsbadmin team disbandall` pour retirer les membres d'équipe existants.

    Par défaut : `false`. L'option est ajoutée automatiquement aux configs existantes (à partir de la 1.21.0).

!!! info "`world.structure-settings`"
    Active ou désactive des structures vanilla une par une dans les mondes BSkyBlock, en passant outre la liste globale `world.disabled-structures` du `config.yml` de BentoBox. La clé est l'identifiant vanilla de la structure ; `false` la désactive et `true` la force. Les structures que tu ne listes pas suivent le réglage de BentoBox. Ça touche aussi les recherches de structures : `/locate`, yeux de l'Ender, cartes d'exploration, dauphins et échanges des cartographes. Le générateur de vide de BSkyBlock ne place aucune structure, donc ça ne sert qu'avec `use-own-generator: true`.

    ```yaml
    world:
      structure-settings:
        monument: false
        trial_chambers: false
    ```

    Par défaut : `{}`. L'option est ajoutée automatiquement aux configs existantes (à partir de la 1.21.0).

## Permissions

Les permissions peuvent être trouvées [ici](Permissions).

## Commandes

Les commandes peuvent être trouvées [ici](Commands).

## Placeholders

Les placeholders peuvent être trouvés [ici](Placeholders).

## Journal des modifications

!!! warning "Nouveautés dans v1.21.0 — nécessite BentoBox 3.23.0 et Java 25"
    **Publié :** 12 décembre 2026

    Compatibilité : BentoBox API 3.23.0+ · Minecraft 1.21.5 – 26.4 · Java 25. Sur Paper 26.4, lis d'abord l'[avertissement sur la génération des mondes](../../BentoBox/Release-Notes.md).

    - 🔺 **Java 25 et BentoBox 3.23.0 sont obligatoires**, y compris sur les serveurs 1.21.x. Sur des versions plus anciennes, l'add-on ne se charge pas.
    - ⚙️ **Désactive les équipes** avec la nouvelle option `island.teams-disabled`. La confiance et la coop marchent toujours. Voir [Config.yml](#configyml).
    - ⚙️ **Contrôle les structures vanilla** avec la nouvelle option `world.structure-settings`. Voir [Config.yml](#configyml).
    - 🏠 **Les joueurs peuvent gérer leurs maisons.** `bskyblock.island.deletehome` et `bskyblock.island.renamehome` sont maintenant accordées à tout le monde par défaut ; elles étaient réservées aux opérateurs. Pour que ça reste le cas, refuse-les dans ton plugin de permissions.
    - ⚙️ **Nouveaux réglages de flags par défaut, pour les nouvelles installations seulement.** Les serveurs existants gardent leurs réglages. Copie ceux-ci dans `config.yml` si tu les veux :

    | Section sous `world` | Nouvelle valeur par défaut |
    | --- | --- |
    | `hidden-flags` | `TNT_DAMAGE`, `BLOCK_EXPLODE_DAMAGE`, `FIRE_BURNING`, `FIRE_IGNITE`, `FIRE_SPREAD`, `LEAF_DECAY`, `ENDERMAN_TELEPORT` et `SHULKER_TELEPORT` sont masqués aux joueurs. Un op peut les réafficher avec Maj + clic gauche dans le panneau des paramètres. |
    | `flags` (autorisés hors des îles) | `ITEM_DROP`, `ITEM_PICKUP`, `EXPERIENCE_PICKUP`, `HURT_MONSTERS`, `FISHING`, `BOAT`, `RIDING`, `ELYTRA`, `ENDER_PEARL` et `EXPERIENCE_BOTTLE_THROWING` sont à `true`. |
    | `flags` | `REMOVE_MOBS` et `PISTON_PUSH` sont à `true` : les monstres autour d'un joueur qui se téléporte chez lui sont retirés, et les pistons ne peuvent pas pousser de blocs hors d'une île. |
    | `default-island-flags` | `EXPERIENCE_PICKUP` passe de Membre à Visiteur. |

    [Release v1.21.0](https://github.com/BentoBoxWorld/BSkyBlock/releases/tag/1.21.0)

??? warning "Nouveautés dans v1.20.0 — requiert BentoBox 3.13.0 et Paper 1.21.11"
    **Publié le :** 2026-04-27

    - 🐛 **Correction de la génération des mobs.** Le générateur de chunk ne surchargeait pas `shouldGenerateMobs()`, ce qui supprimait silencieusement la génération de mobs vanille dans tous les mondes générés par BSkyBlock. Les mobs apparaissent à nouveau correctement.
    - 🐛 **Correction de la génération des animaux aquatiques (poissons, calamars).** Restaure l'apparition naturelle des poissons et calamars, brisée depuis la migration vers la plateforme 1.21. Corrige [BentoBox #2593](https://github.com/BentoBoxWorld/BentoBox/issues/2593).
    - ⚡ **Génération de chunks modernisée.** Le générateur de monde a été migré de l'ancienne approche `generateChunkData()` + `BiomeGrid` (dépréciée) vers l'API actuelle de Paper `generateNoise()` + `BiomeProvider`.
    - 🔡 Les 17 fichiers de locale de panneau de signe ont été migrés des codes couleur `&c` legacy vers le format MiniMessage.
    - Build modernisé : JDK 21, stack de tests JUnit 5 + MockBukkit.

    🔺 **Requiert BentoBox 3.13.0 ou plus récent et Paper 1.21.11.** Les anciennes versions de BentoBox ne chargeront pas cet addon.

    🔡 **Note locale :** le texte des panneaux utilise désormais des balises MiniMessage (par ex. `<red>…</red>` au lieu de `&c`). Les fichiers de locale personnalisés doivent être mis à jour.

    [Release v1.20.0](https://github.com/BentoBoxWorld/BSkyBlock/releases/tag/1.20.0)

## Traductions

{{ translations("BSkyBlock") }}
