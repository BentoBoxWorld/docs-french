# Limits

**Limits** te permet de limiter les blocs et les entités de ton île dans les modes de jeu comme BSkyBlock et AcidIsland.

Cet addon a été créé pour aider à limiter les entités ou les blocs qui causent du lag, par exemple les entonnoirs. Il peut limiter les blocs et les entités réguliers, mais pas tous peuvent être limités.

Créé et maintenu par [tastybento](https://github.com/tastybento).

{{ addon_description("Limits") }}

## Installation

!!! note "Prérequis"
    Limits 1.33.1 et versions ultérieures nécessitent **Java 25** et Paper Minecraft 1.21.11 – 26.4. Les serveurs qui doivent rester sur Java 21 doivent utiliser Limits 1.33.0. Place le jar dans le dossier `addons` de BentoBox, pas dans `plugins/`.

1. Place le fichier jar de l'addon Limits dans le dossier des addons du plugin BentoBox
2. Redémarre le serveur
3. L'addon créera un dossier de données et un config.yml à l'intérieur
4. Modifie le config.yml comme tu le souhaites.
5. Redémarre le serveur si tu apportes une modification

## Commandes { #commands }
Il existe une commande joueur et une commande admin appelées « limits ». Les admins peuvent vérifier les limites d'un propriétaire d'île spécifique. Les deux affichent un panneau GUI avec les limites et le nombre actuel.

Les comptages peuvent être reconstruits à partir de ce qui se trouve réellement sur ton île :

| Commande | Description |
|---|---|
| `/[player_command] limits recount` | Recompte ton île. |
| `/[admin_command] limits calc <player>` | Recompte l'île d'un joueur (blocs et entités). |
| `/[admin_command] limits calc <player> entities` | Recompte seulement les entités d'une île ; les blocs ne changent pas. |
| `/[admin_command] limits calc all` | Met toutes les îles possédées en file d'attente pour un recomptage. |
| `/[admin_command] limits calc all entities` | Recompte seulement les entités sur toutes les îles possédées. Beaucoup moins coûteux et le moyen le plus rapide de corriger les comptages effacés. |

Les recomptages s'exécutent une île à la fois en arrière-plan, et les commandes `recount` et `calc` partagent la même file d'attente. Demander le recomptage d'une île déjà en file indique que c'est en cours. Avec `calc all`, tu es informé du nombre d'îles mises en file, puis du nombre terminé et du nombre expiré.

!!! tip "Corriger des comptages d'entités effacés"
    Exécute une fois `/[admin_command] limits calc all entities` (par ex. `/bsbadmin limits calc all entities`) pour reconstruire les comptages d'entités de toutes les îles. Pour qu'ils restent corrects ensuite, active les [recomptages automatiques](#automatic-entity-recounts).

## Setup - Config.yml

Le config.yml a ces sections :

* blocklimits
* blocklimits-nether
* blocklimits-end
* blockgrouplimits
* blockgrouplimits-nether / blockgrouplimits-end
* worlds
* entitylimits
* entitylimits-nether
* entitylimits-end
* entitygrouplimits

Il a aussi ces commutateurs de premier niveau : `shared-dimension-limits`, `apply-member-limit-perms`, `show-limit-messages`, `stacked-plants-count-as-one` et `log-limits-on-join`.

!!! info "Limites par dimension"
    Les comptages de blocs, d'entités, les limites et les offsets sont suivis **indépendamment pour l'Overworld, le Nether et l'End**. Sauf si [`shared-dimension-limits`](#shared-dimension-limits) est activé, une limite unique dans `blocklimits` ou `entitylimits` s'applique à chaque dimension — par exemple `HOPPER: 10` permet 10 entonnoirs à l'Overworld, 10 au Nether et 10 à l'End (30 au total sur l'île). Utilise les sections optionnelles `-nether` / `-end` pour remplacer une seule dimension.

    À la mise à jour avant 1.28.2, les données existantes sont automatiquement migrées vers **Overworld** au premier chargement. Le format sur disque change, donc fais une sauvegarde avant ; note que le retour à une version antérieure n'est pas supporté.

### shared-dimension-limits

!!! info "Limites partagées"
    Lorsque `true`, chaque limite de bloc, d'entité et de groupe couvre **l'île entière** — Overworld, Nether et End ensemble — au lieu de s'appliquer séparément dans chaque dimension. `HOPPER: 10` signifie alors 10 entonnoirs au total, où qu'ils se trouvent. Le panneau des limites affiche un seul onglet « Toutes les dimensions » avec les totaux de toute l'île.

Les comptages sont conservés par dimension en coulisses, de sorte que le paramètre peut être activé ou désactivé à tout moment, sans recomptage ni modification des données.

Lorsque les limites sont partagées, les limites de l'Overworld de l'île s'appliquent à l'île entière :

- **S'appliquent :** `blocklimits`, `entitylimits`, les limites de groupes d'entités et de blocs, l'entrée de l'Overworld sous `worlds:`, les permissions pour toutes les dimensions et pour l'Overworld (`<gamemode>.island.limit.<KEY>.<NUMBER>` et `<gamemode>.island.limit.overworld.<KEY>.<NUMBER>`), ainsi que les offsets.
- **Sont ignorés :** les sections de configuration `-nether` et `-end`, les entrées du Nether et de l'End sous `worlds:`, et les permissions propres au Nether ou à l'End. Un avertissement est consigné au démarrage pour chaque section de configuration ignorée.
- **Placeholders :** les placeholders `_limit`, `_base_limit` et `reached_limits` indiquent la limite partagée et le total de toute l'île. Les placeholders `_count` suffixés par dimension affichent toujours le comptage propre à chaque dimension.

Défaut : `true` pour les nouvelles installations. Un `config.yml` antérieur à la 1.33.0 ne contient pas cette ligne, il conserve donc des limites séparées par dimension jusqu'à ce que tu ajoutes `shared-dimension-limits: true`.

!!! warning "Vérifie tes limites avant l'activation"
    Une limite partagée vaut pratiquement un tiers de ce qu'elle permettait avant, si les joueurs utilisaient les trois dimensions. Une île qui dépasse déjà une limite partagée garde tout, mais ne peut plus rien placer ni faire apparaître tant qu'elle n'est pas sous la limite. Tu voudras peut-être augmenter certaines limites à l'activation. Note aussi que supprimer `config.yml` pour le régénérer **active** les limites partagées ; règle-le sur `false` pour garder des limites séparées.

### blocklimits

Cette section répertorie le nombre maximal de blocs autorisés pour chaque matériau. N'utilise pas de matériaux non-blocs car ça ne marchera pas. Sauf si [`shared-dimension-limits`](#shared-dimension-limits) est activé, les limites s'appliquent à chaque dimension (Overworld, Nether, End).

Les variantes de croissance et d'endommagement sont normalisées vers leur bloc canonique — `BAMBOO_SAPLING` compte comme `BAMBOO`, et `KELP_PLANT` compte comme `KELP` — donc un nom de variante utilisé comme clé de limite (par ex. `KELP_PLANT` ou `CHIPPED_ANVIL`) configure la limite du bloc canonique.

### blocklimits-nether / blocklimits-end

Sections optionnelles qui remplacent `blocklimits` pour le Nether ou l'End. Elles sont commentées par défaut ; décommente-les et ajoute des entrées pour définir des limites spécifiques à une dimension.

### worlds

Cette section répertorie les limites de blocs pour des mondes spécifiques. Nomme le monde spécifiquement (par ex. AcidIsland_world), puis répertorie les matériaux et la limite. Les limites par monde remplacent la limite de la dimension ci-dessus pour ce monde spécifique.

### entitylimits

Cette section répertorie les limites d'entité par défaut sur ton île (zone protégée et limite). Une limite de 5 permet jusqu'à 5 entités. Affecte tous les types de génération. Inclut aussi les MINECARTS. Sauf si [`shared-dimension-limits`](#shared-dimension-limits) est activé, les limites s'appliquent à chaque dimension.

!!! tip "Coussins (Minecraft 26.3+)"
    Les coussins peuvent être limités comme n'importe quelle autre entité, par ex. `CUSHION: 10`. Ils peuvent aussi être limités par permissions (`<gamemode>.island.limit.CUSHION.<number>`) et utilisés dans des groupes d'entités. Les coussins placés avant Limits 1.31.0 n'ont jamais été comptés : exécute donc `/[admin_command] limits calc <player>` sur les îles qui en ont.

!!! tip "Avec un plugin d'empilement, une pile compte pour une entité"
    Limits compte les créatures qui existent réellement dans le monde : une pile créée par un plugin d'empilement de créatures (par exemple UpgradeableSpawners) compte donc pour une seule entité, quelle que soit sa taille. Pour limiter la taille des fermes à créatures, utilise la taille de pile maximale du plugin d'empilement, ou limite `SPAWNER` dans `blocklimits`.

### entitylimits-nether / entitylimits-end

Sections optionnelles qui remplacent `entitylimits` pour le Nether ou l'End. Elles sont commentées par défaut ; décommente-les et ajoute des entrées pour des limites spécifiques à une dimension.

Remarque : Seuls les 49 premiers blocs et entités limités s'affichent dans la GUI de limites.

### entitygrouplimits

```yaml
entitygrouplimits:
  friendly:
    limit: 2
    entities:
      - COW
      - SHEEP
  monsters:
    limit: 4
    entities:
      - ZOMBIE
      - CREEPER
```

### blockgrouplimits

L'équivalent blocs de `entitygrouplimits` : une limite partagée sur un ensemble de matériaux. Les comptages sont additionnés et vérifiés contre la limite du groupe, donc les joueurs ne peuvent pas contourner une limite en convertissant des blocs apparentés (par ex. herbe → terre) ou en les répartissant entre variantes (piston / piston collant). Les `blocklimits` individuelles s'appliquent toujours si les deux sont définies.

Définis un groupe nommé avec une `icon`, une `limit` partagée et une liste de `materials` :

```yaml
blockgrouplimits:
  Pistons:
    icon: PISTON
    limit: 10
    materials:
    - PISTON
    - STICKY_PISTON
  Soil:
    icon: GRASS_BLOCK
    limit: 200
    materials:
    - GRASS_BLOCK
    - DIRT
    - DIRT_PATH
    - FARMLAND
```

Les remplacements par environnement sont supportés via `blockgrouplimits-nether` / `blockgrouplimits-end`, qui remplacent seulement la limite numérique d'un groupe défini dans `blockgrouplimits` :

```yaml
blockgrouplimits-nether:
  Pistons: 5
```

!!! warning "Recompte après modification des groupes"
    Après avoir ajouté un groupe de blocs (ou modifié `stacked-plants-count-as-one`), lance `/[player_command] limits recount` pour que les comptages correspondent aux nouvelles règles.

### Blocs personnalisés ItemsAdder & Oraxen

!!! info "Depuis 1.29.0"
    Les blocs personnalisés d'**ItemsAdder** et d'**Oraxen** peuvent être limités en utilisant leurs identifiants directement dans `blocklimits` (et ses remplacements `-nether`/`-end` et `worlds:`). Le plugin utilise les propres événements de pose/casse via les hooks BentoBox, enregistrés seulement quand le plugin est installé. Mets entre guillemets les clés contenant deux-points.

```yaml
blocklimits:
  "iafestivities:christmas/christmas_tree/green_orb": 5
  "oraxen:caveblock": 10
```

### Autres commutateurs

=== "apply-member-limit-perms"
    !!! summary "Description"
        (**1.29.0+**) Lorsque `true`, les permissions `<gamemode>.island.limit.*` d'un membre de l'équipe sont fusionnées dans les limites de l'île lors de sa connexion — la valeur la plus élevée l'emporte. Les joueurs coopérants et de confiance ne sont pas membres de l'équipe et leurs permissions ne s'appliquent jamais.

        Par défaut : `false`

=== "show-limit-messages"
    !!! summary "Description"
        (**1.29.0+**) Lorsque `false`, les limites sont appliquées silencieusement — les poses et apparitions sont toujours bloquées, mais les joueurs ne reçoivent aucun message de limite atteinte.

        Par défaut : `true`

===  "stacked-plants-count-as-one"
    !!! summary "Description"
        (**1.29.0+**) Quand `true`, une tige de `SUGAR_CANE`, `BAMBOO` ou `KELP` (kelp depuis **1.30.0**) compte comme une seule plante peu importe son hauteur — seul le segment de base est compté. Lance un recomptage après avoir modifié cette option.

        Par défaut : `false`

=== "log-limits-on-join"
    !!! summary "Description"
        Journalise les limites d'une île dans la console lorsque son propriétaire se connecte. Depuis la **1.29.0**, cette option est **par défaut à `false`** (elle était auparavant à `true`) car elle inondait la console sur les serveurs comportant de nombreuses limites basées sur les permissions. Remets-la à `true` si tu t'appuyais sur cette sortie pour le débogage.

        Par défaut : `false`

### Recomptages automatiques des entités { #automatic-entity-recounts }

Les comptages d'entités sont maintenus de façon incrémentale, donc tout événement manqué (œuf de renifleur qui éclos, mobs traversant des portails, incréments perdus dans un crash avant la sauvegarde par lot) peut les laisser éloignés de la réalité sans aucun moyen de récupération sauf un recomptage manuel. Ces options réconcilient les comptages automatiquement en arrière-plan. Elles sont **désactivées par défaut** car un recomptage charge tous les chunks de la zone de protection de l'île : le coût varie avec le carré de la plage de protection (64 chunks par monde à une plage de 50, 2 601 à une plage de 400). Les recomptages sont asynchrones, limités en débit à une île à la fois, dédupliqués et limités par île, et réécrivent uniquement les comptages **d'entités** — les comptages de blocs sont laissés seuls. Un recomptage *remplace* les comptages plutôt que de les fusionner, il est donc uniquement précis quand les chunks de l'île sont chargés.

=== "recount-on-join"
    !!! summary "Description"
        Lance un recomptage en arrière-plan des entités uniquement pour une île quand son propriétaire se connecte.

        Par défaut : `false`

=== "recount-on-join-cooldown"
    !!! summary "Description"
        Secondes minimales entre les recomptages automatiques de la même île (partagée avec le balayage périodique).

        Par défaut : `300`

=== "recount-periodic"
    !!! summary "Description"
        Balaie périodiquement les îles en ligne pour réconcilier leurs comptages d'entités, même pendant que les propriétaires restent connectés. Même coût et mises en garde que `recount-on-join`.

        Par défaut : `false`

=== "recount-periodic-interval"
    !!! summary "Description"
        Secondes entre les cycles de balayage périodique.

        Par défaut : `300`

=== "recount-periodic-batch"
    !!! summary "Description"
        Îles à réconcilier par cycle de balayage. Garde petit sur les serveurs à forte population.

        Par défaut : `2`

=== "recount-max-chunks"
    !!! summary "Description"
        Les îles dont la zone de protection couvre plus de ce nombre de chunks par monde ne sont jamais recomptées automatiquement ; un avertissement est enregistré une fois par île. 1000 chunks correspond à une plage de protection d'environ 240. Les recomptages manuels via les commandes `recount` et `calc` ne sont pas affectés.

        Par défaut : `1000`

## Permissions

Les propriétaires d'îles peuvent avoir des permissions exclusives qui remplacent les paramètres par défaut ou spécifiques au monde. Deux formats sont pris en charge :

1. `GAME-MODE-NAME.island.limit.MATERIAL.LIMIT` — appliqué à toutes les dimensions.

    exemple : `bskyblock.island.limit.hopper.10`

2. `GAME-MODE-NAME.island.limit.ENV.MATERIAL.LIMIT` — appliqué à une seule dimension, où `ENV` est l'un de `overworld`, `nether` ou `end` (1.28.2+).

    exemple : `bskyblock.island.limit.nether.hopper.5`

Les permissions s'activent quand le joueur se connecte.

Les permissions d'utilisation sont (mets le nom du mode de jeu, par exemple acidisland à l'avant) :

```
  GAMEMODE_NAME.limits.player.limits:
    description: Le joueur peut utiliser la commande des limites
    default: true
  GAMEMODE_NAME.mod.bypass:
    description: Le joueur peut contourner les limites
    default: op
  GAMEMODE_NAME.limits.admin.limits:
    description: Le joueur peut utiliser la commande des limites admin
    default: op
```

Les permissions complètes sont listées [ici](Permissions).

## Placeholders

{{ placeholders_source(source="Limits") }}

!!! note "Noms des placeholders de blocs"
    `[material]` est la clé Minecraft en minuscules sans l'espace de noms `minecraft:`, par ex. `%Limits_bskyblock_island_spawner_limit%`. Les blocs personnalisés d'ItemsAdder ou Oraxen utilisent `namespace_key` (par exemple `itemsadder_ruby_block`), car les deux-points ne sont pas valides dans un nom de placeholder. Entre les versions 1.28.0 et 1.30.0, les placeholders `_count`, `_limit` et `_base_limit` des blocs ont été enregistrés par erreur avec l'espace de noms intégré et ne se résolvaient pas ; corrigé dans la **1.30.1**.


## Traductions

{{ translations("Limits") }}

## Objets qui ne peuvent pas être limités
Certains objets ne peuvent pas être limités (pour l'instant). Les raisons sont généralement parce qu'il y a trop de façons de supprimer l'objet sans qu'il soit suivi. Si tu es un programmeur et peux trouver comment corriger ceux-ci, soumets une PR !

* Primed TNT
* Evoker Fangs
* Llama Spit
* Dragon Fireball
* Area Effect Cloud
* Ender signal
* Small fireball
* Fireball
* Thrown Exp Bottle
* Shulker Bullet
* Wither Skull
* Tridents
* Arrows
* Spectral Arrows
* Snowballs
* Eggs
* Leashes
* Ender crystals
* Ender pearls
* Ender dragon

!!! tip "Les cadres et peintures peuvent désormais être limités (1.29.0)"
    Les cadres, cadres lumineux et peintures figuraient auparavant sur cette liste. Depuis la **1.29.0**, le comptage des entités est persistant et piloté par événements, donc les trois peuvent maintenant être configurés sous `entitylimits` comme n'importe quelle autre entité.


## Pour les développeurs : exemption d'entités { #for-developers-exempting-entities }

!!! info "Depuis la 1.31.0"

Un autre plugin ou addon peut générer des entités que Limits ignore complètement. Ceci est utile pour les mobs temporaires comme les vagues d'événements ou les PNJ de minijeu qui ne doivent pas utiliser les limites d'entités de l'île. Marque l'entité avec la clé de données persistantes `limits:exempt` (n'importe quelle valeur) **dans le consumer passé à `spawn`**, afin que le tag soit déjà présent quand `CreatureSpawnEvent` se déclenche :

```java
NamespacedKey limitsExempt = NamespacedKey.fromString("limits:exempt");
world.spawn(location, Zombie.class, zombie ->
        zombie.getPersistentDataContainer().set(limitsExempt, PersistentDataType.BYTE, (byte) 1));
```

Une entité marquée :

- n'est jamais bloquée par une limite d'entité ou de groupe
- n'est jamais comptée, donc elle n'utilise pas la limite de l'île
- ne change aucun comptage quand elle meurt, est supprimée ou traverse un portail
- est ignorée par les recomptages, à la fois la commande `calc` et [les recomptages automatiques](#automatic-entity-recounts)

Les entités non marquées sur la même île sont limitées comme d'habitude. Le tag est sauvegardé avec l'entité, donc l'exemption persiste après les déchargements de chunks et les redémarrages du serveur. Tu n'as pas besoin de Limits comme dépendance ; si tu compiles avec, `Limits.EXEMPT_KEY` est la même clé.

!!! warning "Ajoute le tag uniquement au moment du spawn"
    Ajoute le tag quand l'entité se génère et ne l'ajoute ni ne l'enlève jamais ensuite. Une entité marquée plus tard a déjà été comptée et ne sera pas décrémentée quand elle est supprimée, et retirer le tag plus tard cause le problème inverse. Dans les deux cas, le comptage de l'île est faux jusqu'au prochain recomptage.


## Journal des modifications

??? note "Nouveautés dans v1.33.2 — les comptages d'entités ne grimpent plus"
    **Publié :** 17 décembre 2026

    Compatibilité : BentoBox API 2.7.1 · Paper Minecraft 1.21.11 – 26.4 · Java 25. Aucun changement de configuration ni de locale.

    - 🐛 **Tuer des créatures empilées n'augmente plus le comptage.** UpgradeableSpawners annonce deux fois la créature qui remplace le reste de la pile, et Limits comptait les deux : chaque créature tuée dans une pile ajoutait donc un au comptage de l'île, jusqu'à bloquer le spawner. Chaque créature est désormais comptée une seule fois, quel que soit le nombre d'événements d'apparition. [PR #325](https://github.com/BentoBoxWorld/Limits/pull/325)
    - 🐛 **Le comptage baisse dès qu'une créature meurt**, et non quand son corps disparaît. Les plugins qui retirent eux-mêmes les créatures mortes ne les laissent plus comptées, et les supports d'armure cassés par un joueur sont maintenant décomptés. [PR #324](https://github.com/BentoBoxWorld/Limits/pull/324)

    Ces corrections ne rectifient pas les comptages déjà faussés. Après la mise à jour, exécute une fois `/[admin_command] limits calc all entities` (par ex. `/bsbadmin limits calc all entities`).

    [Release v1.33.2](https://github.com/BentoBoxWorld/Limits/releases/tag/1.33.2)

??? warning "Nouveautés dans v1.33.1 — Java 25 requis, duplication de golems corrigée"
    **Publié :** 12 décembre 2026

    Compatibilité : BentoBox API 2.7.1 · Paper Minecraft 1.21.11 – 26.4 · Java 25.

    - 🔺 **Compilé pour Java 25.** Le serveur doit tourner sous Java 25 ou plus récent, sur toutes les versions de Minecraft prises en charge (Paper 1.21.11 fonctionne aussi sous Java 25). Les serveurs qui doivent rester sur Java 21 doivent garder Limits 1.33.0. Minecraft 26.3 et 26.4 sont désormais pris en charge.
    - 🐛 **Duplication de golems corrigée.** Avec `async-golums` activé (par défaut), un golem de fer ou de neige construit à l'envers ou couché apparaissait sans que ses blocs soient retirés. Les blocs sont maintenant trouvés et retirés dans toutes les orientations ; s'ils sont introuvables, le golem n'apparaît pas. Merci à @daniel-skopek. [PR #321](https://github.com/BentoBoxWorld/Limits/pull/321)
    - 🔡 **Traduction française entièrement revue.** Si tu as modifié ou régénéré `fr.yml`, supprime-le pour que la nouvelle traduction soit copiée.
    - **Erreur plus claire quand BentoBox manque :** un jar Limits placé dans `plugins/` sans BentoBox signale maintenant la dépendance manquante au lieu d'une `NoClassDefFoundError`.
    - Les versions sont désormais aussi publiées sur CurseForge et Hangar.

    [Release v1.33.1](https://github.com/BentoBoxWorld/Limits/releases/tag/1.33.1)

??? note "Nouveautés dans v1.33.0 — limites partagées entre dimensions"
    **Publié :** 7 novembre 2026

    Compatibilité : BentoBox API 2.7.1 · Paper Minecraft 1.21.11 – 26.3 · Java 21.

    - ⚙️🔡 **Partager les limites entre les dimensions de l'île.** Le nouveau paramètre [`shared-dimension-limits`](#shared-dimension-limits) fait couvrir à chaque limite de bloc, d'entité et de groupe l'Overworld, le Nether et l'End ensemble. Il est activé sur les nouvelles installations ; les serveurs existants conservent des limites séparées jusqu'à ce que l'administrateur ajoute `shared-dimension-limits: true` à `config.yml`. Corrige [#310](https://github.com/BentoBoxWorld/Limits/issues/310).
    - 🔡 **Titre du panneau corrigé dans les autres langues.** Toutes les langues sauf l'anglais affichaient un `[sort]` littéral dans le titre du panneau des limites. Il affiche maintenant le nom de la dimension. Aucune régénération des locales n'est nécessaire.
    - 🔡 **Messages de `calc all` traduits** dans toutes les langues ; pris en compte automatiquement au redémarrage.

    🔺 Une limite partagée vaut en pratique un tiers de ce que le même nombre permettait auparavant si les joueurs utilisent les trois dimensions — vérifie tes limites avant de l'activer. Régénérer `config.yml` l'active.

    [Release v1.33.0](https://github.com/BentoBoxWorld/Limits/releases/tag/1.33.0)

??? note "Nouveautés dans v1.32.0 — recomptages précis & calc all"
    **Publié :** 2 novembre 2026

    Compatibilité : BentoBox API 2.7.1 · Paper Minecraft 1.21.11 – 26.3 · Java 21. Aucun changement de configuration.

    - 🐛 **Les recomptages ne manquent plus les mobs des chunks déchargés.** Les chunks chargés pour un recomptage pouvaient se décharger avant la fin du comptage : leurs mobs étaient alors comptés comme zéro et les comptages de l'île baissaient. Cela touchait surtout `calc` sur les îles de joueurs hors ligne et `recount-on-join` lorsque le propriétaire se connectait loin de son île. Les recomptages gardent désormais chaque chunk chargé (sans tick) jusqu'à ce que ses entités soient comptées, 100 chunks à la fois par monde.
    - 🔡 **`calc all` et `entities`.** `/[admin_command] limits calc all` met toutes les îles possédées en file d'attente pour un recomptage ; ajoute `entities` pour ne reconstruire que les comptages d'entités. `entities` fonctionne aussi pour un seul joueur : `calc <player> entities`. Voir [Commandes](#commands).
    - **Corrections des commandes de recomptage :** `recount` et `calc` ne laissent plus de tâche d'arrière-plan tourner indéfiniment et partagent désormais une même file d'attente ; demander le recomptage d'une île déjà en file indique qu'il est en cours ; un recomptage partiel interrompu par un arrêt du serveur est abandonné au lieu d'être enregistré ; le message d'expiration s'affiche désormais ; le message de joueur inconnu affiche le nom saisi.

    🔡 Le texte d'aide de `calc` et deux nouveaux messages (`admin.limits.calc.all-queued`, `admin.limits.calc.all-finished`) ont été ajoutés aux fichiers de locale. Les messages manquants se replient sur l'anglais.

    [Release v1.32.0](https://github.com/BentoBoxWorld/Limits/releases/tag/1.32.0)

??? note "Nouveautés dans v1.31.0 — limites des coussins & entités exemptées"
    **Publié :** 31 octobre 2026

    Compatibilité : BentoBox API 2.7.1 · Paper Minecraft 1.21.11 – 26.3 · Java 21. Aucun changement de configuration ni de locale.

    - 🐛 **Les limites des coussins sont appliquées.** Une entrée `CUSHION` dans `entitylimits` était chargée mais jamais appliquée. La pose d'un coussin est désormais vérifiée par rapport à la limite (avec le message habituel et la gestion de `mod.bypass`) et comptée, et le comptage reste correct lors des chargements de chunks et des recomptages `calc`. Le panneau des limites affiche une icône de coussin. Corrige [#307](https://github.com/BentoBoxWorld/Limits/issues/307).
    - ✨ **Les plugins peuvent exempter leurs propres entités.** Une entité marquée avec la clé de données persistantes `limits:exempt` n'est jamais bloquée ni comptée. Voir [Pour les développeurs : exemption d'entités](#for-developers-exempting-entities). Corrige [#304](https://github.com/BentoBoxWorld/Limits/issues/304).
    - Compilé avec Paper 26.3 et BentoBox 3.23.1. Le jar cible toujours Java 21 et se charge sur les serveurs antérieurs à 26.3.

    **Coussins existants :** les coussins posés avant cette mise à jour n'ont jamais été comptés. Exécute `/[admin_command] limits calc <player>` sur les îles qui en ont déjà, sinon elles peuvent dépasser la limite d'autant.

    [Release v1.31.0](https://github.com/BentoBoxWorld/Limits/releases/tag/1.31.0)

??? note "Nouveautés dans v1.30.2 — recomptages automatiques d'entités"
    **Publié :** 6 septembre 2026

    Un correctif de comptage de piston plus une nouvelle fonctionnalité opt-in. Compatibilité : API BentoBox 2.7.1 · Paper Minecraft 1.21.11 – 26.2 · Java 21.

    - ⚙️ **Recomptages automatiques d'entités (opt-in).** Les nouvelles options `recount-on-join` et `recount-periodic` réconcilient les comptages d'entités qui dérivent en arrière-plan — voir [Recomptages automatiques des entités](#automatic-entity-recounts) ci-dessus. Six nouvelles clés (`recount-on-join`, `recount-on-join-cooldown`, `recount-periodic`, `recount-periodic-interval`, `recount-periodic-batch`, `recount-max-chunks`) sont ajoutées automatiquement à `config.yml` avec des valeurs par défaut sûres, donc rien ne change sauf si tu les actives. Lis les commentaires de configuration avant de les activer. Merci @daniel-skopek.
    - 🐛 **Les pistons étendus ne sont plus comptés deux fois.** Le recomptage admin (`calc`) comptait à la fois la base et la tête de chaque piston étendu, donc une construction redstone avec tous ses pistons étendus doublait le comptage (16 pistons collants affichant 32/30) et chaque recalc remettait le mauvais chiffre. Le recomptage ne compte maintenant que la base, et les explosions qui détruisent les deux parties décrémentent une fois.
    - 🐛 **Les entités franchissant les portails hors-île décrémentent correctement.** Une entité franchissant un portail alors qu'elle était hors de la plage de protection de son île n'avait jamais eu son comptage de dimension source décrémenté.

    **Note sur les pistons :** les îles dont le comptage de piston est gonflé affichent le bon chiffre après un recomptage de plus (`/[admin_command] limits calc <joueur>`) dans cette version.

    [Release v1.30.2](https://github.com/BentoBoxWorld/Limits/releases/tag/1.30.2)

??? warning "Nouveautés dans v1.30.1 — recomptage si tu utilises Greenhouses"
    **Publié :** 4 septembre 2026

    Deux corrections de précision. Compatibilité : API BentoBox 2.7.1 · Paper Minecraft 1.21.11 – 26.2 · Java 21. Aucune modification de configuration ou locale.

    - 🐛 **Les placeholders de comptage et limite de blocs fonctionnent à nouveau.** Depuis 1.28.0, chaque placeholder de bloc était enregistré avec l'espace de noms `minecraft:` intégré dans son nom, donc `%Limits_bskyblock_island_spawner_limit%` était vraiment `%Limits_bskyblock_island_minecraft:spawner_limit%` et PlaceholderAPI le renvoyait non analysé. Tous les placeholders `_count`, `_limit` et `_base_limit` des blocs, y compris les variantes `_overworld`, `_nether` et `_end`, sont maintenant enregistrés sous les noms documentés. Les placeholders d'entités n'ont jamais été affectés.
    - 🔺 🐛 **Les comptages d'entités ne dérivent plus quand un spawn annulé est supprimé.** Quand Limits annulait un spawn à la limite et que le plugin de génération appelait ensuite `remove()` sur cette entité jamais ajoutée (Greenhouses faisait ceci), Paper déclenchait toujours `EntityRemoveEvent` et Limits décrémentait le comptage d'un mob qui n'a jamais été compté, donc le prochain spawn glissait (par ex. 4/3 ghasts). Les suppressions d'entités qui n'ont jamais entré le monde sont maintenant ignorées.

    🔺 **Note sur le recomptage :** si tu utilises Greenhouses (ou tout plugin qui supprime les entités dont il n'a pas pu générer), les comptages d'entités sur les îles affectées peuvent avoir dérivé bas sous les versions précédentes. Lance `/[admin_command] limits calc <joueur>` sur les îles affectées, ou laisse les joueurs exécuter `/[player_command] limits recount`, pour que les comptages correspondent à la réalité.

    [Release v1.30.1](https://github.com/BentoBoxWorld/Limits/releases/tag/1.30.1)

??? warning "Nouveautés dans v1.30.0 — recomptage de varech recommandé"
    **Publié :** 15 août 2026

    Deux corrections de précision de comptage. Compatibilité : API BentoBox 2.7.1 · Paper Minecraft 1.21.11 – 26.2 · Java 21. Aucune modification de configuration ou locale.

    - 🐛 **Les abeilles peuvent toujours quitter leurs ruches.** Une abeille quittant une ruche n'est pas une nouvelle abeille — son décompte a déjà été soustrait quand elle est entrée — mais la sortie était toujours vérifiée par limite. Sur une île à sa limite d'abeilles, la libération était annulée, le serveur réessayait chaque quelques ticks, les joueurs à proximité étaient spammés avec « La reproduction des abeilles est limitée à … » et les abeilles stockées restaient piégées pour toujours. Les sorties de ruche sont maintenant exemptes de la vérification tout en restant comptées, de sorte que le cycle d'entrée/sortie reste net-zéro. Un élément de ruche placé transportant des abeilles jamais comptées peut laisser l'île légèrement au-dessus de sa limite ; cela bloque simplement les apparitions supplémentaires et l'élevage jusqu'à ce que la population chute.
    - 🔺 🐛 **Les colonnes de varech comptent correctement.** La croissance du varech convertit le `KELP` tip en segment de tige `KELP_PLANT` sans événement Bukkit, de sorte que l'ancien bloc n'a jamais été décrémenté et les comptages de varech ne faisaient que croître, bloquant finalement la pose à totaux fantômes. `KELP_PLANT` est maintenant normalisé à `KELP` (comme `BAMBOO_SAPLING`/`BAMBOO`) : la croissance est neutre pour le comptage, casser la base d'une colonne décrémente chaque segment, `KELP` participe à `stacked-plants-count-as-one`, et les noms de variantes tels que `KELP_PLANT` ou `CHIPPED_ANVIL` utilisés comme clés de limite configurent la limite canonique.

    🔺 **Si tu limites le varech, lance un recomptage.** Les comptages de varech stockés peuvent avoir dérivé vers le haut sous les versions précédentes. Lance `/[admin_command] limits calc <joueur>` sur les îles affectées — ou laisse les joueurs exécuter `/[player_command] limits recount` — pour que les décomptes correspondent à la réalité.

    [Release v1.30.0](https://github.com/BentoBoxWorld/Limits/releases/tag/1.30.0)

??? note "Nouveautés dans v1.29.1"
    **Publié :** 23 juillet 2026

    Compatibilité : API BentoBox 2.7.1 · Paper Minecraft 1.21.11 – 26.2 · Java 21. Aucun changement de configuration ni de locale — c'est un remplacement direct.

    - 🐛 **La reproduction naturelle respecte désormais les limites d'entités.** La reproduction qui se produit sans intervention d'un joueur (abeilles, renards, reproducteurs gérés par des villageois, et similaires) contournait entièrement la vérification des limites, donc les décomptes pouvaient dépasser la limite configurée. Toute reproduction est désormais vérifiée. Les joueurs op ou disposant de la permission de contournement restent exemptés.
    - 🐛 **Les reproducteurs automatiques ne réessaient plus à chaque tick.** Quand une tentative de reproduction est refusée à la limite, les deux parents sont mis en temps de recharge de reproduction, et aucun message de limite atteinte n'est envoyé aux joueurs proches sauf si un joueur a réellement nourri les animaux.
    - 🐛 **Les entrées de joueurs ne fuient plus dans la carte de suivi des entités.** Les joueurs étaient ajoutés à la carte de suivi entité-île sans jamais en être retirés.
    - 🐛 **Les bateaux sont désormais inclus dans `recount`.** Le recomptage admin comptait les wagonnets mais ignorait les bateaux, ce qui mettait à zéro des décomptes de bateaux que le suivi en direct ne pouvait ensuite pas récupérer.

    Merci à [@daniel-skopek](https://github.com/daniel-skopek) pour les correctifs.

    [Release v1.29.1](https://github.com/BentoBoxWorld/Limits/releases/tag/1.29.1)

??? note "Nouveautés dans v1.29.0"
    **Publié :** 10 juillet 2026

    Compatibilité : API BentoBox 2.7.1 · Paper Minecraft 1.21.11 – 26.2 · Java 21.

    - ⚙️ **Limites de groupes de blocs.** Une limite partagée sur un ensemble de matériaux de blocs (par exemple pistons + pistons collants, ou herbe/terre/terre labourée), afin que les joueurs ne puissent pas contourner une limite en convertissant des blocs apparentés. Configuré sous `blockgrouplimits`, avec des remplacements `-nether`/`-end`. Voir la section Configuration ci-dessus.
    - ⚙️ **Limites de blocs personnalisés ItemsAdder & Oraxen.** Limite les blocs personnalisés directement depuis `blocklimits` en utilisant leurs identifiants avec espace de noms.
    - ⚙️ **Permissions de limite des membres de l'équipe (optionnel).** Avec `apply-member-limit-perms: true`, les permissions `island.limit.*` des membres de l'équipe peuvent contribuer aux limites de l'île, et pas seulement celles du propriétaire.
    - 🔡 **Placeholders et API des limites atteintes.** De nouveaux placeholders `%Limits_<gamemode>_island_reached_limits%` (plus `_overworld`/`_nether`/`_end`) listent quelles limites sont au maximum, soutenus par une nouvelle API `Limits#getReachedLimits(...)`. Clôt le plus ancien ticket ouvert du suivi (déposé en 2018).
    - ⚙️ **Les plantes empilables peuvent compter comme une seule.** Compte optionnellement toute une tige de canne à sucre ou de bambou comme une seule plante (`stacked-plants-count-as-one`).
    - ⚙️ **Option d'application silencieuse.** `show-limit-messages: false` désactive les messages de chat de limite atteinte tout en maintenant les limites appliquées.
    - 🔡 **Traductions manuelles des noms de matériaux/entités.** Les fichiers de locale peuvent désormais traduire les noms de blocs/entités affichés dans l'interface graphique et les messages de limite atteinte.
    - **Les cadres, cadres lumineux et peintures peuvent désormais être limités** sous `entitylimits`.
    - 🐛 **Correction : comptages d'entités fantômes provenant de mobs passés par un portail** (par exemple `Chicken 10/10` sans aucune poule sur l'île) et un golem de cuivre contournant la limite `COPPER_CHEST` en construisant.
    - ⚙️ **`log-limits-on-join` est désormais par défaut à `false`** — remets-le à `true` si tu t'appuyais sur cette sortie console.

    !!! warning "Les nouvelles options de configuration ne sont pas ajoutées automatiquement"
        Les nouvelles clés n'apparaissent **pas** dans un `config.yml` existant — ajoute celles que tu veux depuis la liste ci-dessus, ou supprime la config pour la régénérer. Après avoir ajouté un groupe de blocs ou modifié `stacked-plants-count-as-one`, lance un recomptage pour que les comptages stockés correspondent aux nouvelles règles de comptage.

    [Release v1.29.0](https://github.com/BentoBoxWorld/Limits/releases/tag/1.29.0)

??? note "Nouveautés dans v1.28.4"
    **Publié :** 6 juillet 2026

    Version de maintenance axée sur la précision et la persistance fiable des comptages d'entités. Aucune modification de configuration ou locale n'est requise.

    - 🐛 **Les comptages d'entités ne dérivent plus au-dessus de la réalité.** Dans certaines séquences d'apparition/suppression, le comptage d'entités suivi pouvait dépasser le nombre d'entités réellement présentes sur l'île, bloquant finalement les apparitions qui auraient dû être autorisées. Les comptages restent maintenant synchronisés avec la population réelle de l'île. [[#273](https://github.com/BentoBoxWorld/Limits/pull/273)]
    - 🐛 **Persistance du comptage d'entités centralisée.** Toutes les mutations de comptage d'entités passent maintenant par `BlockLimitsListener`, afin que les modifications soient intégrées dans le cycle de sauvegarde par lot normal au lieu d'être écrites uniquement à la désactivation de l'addon. Cela prévient la perte de comptages lors d'un arrêt anormal ou d'un crash. [[#274](https://github.com/BentoBoxWorld/Limits/pull/274)]

    [Release v1.28.4](https://github.com/BentoBoxWorld/Limits/releases/tag/1.28.4)

??? note "Nouveautés dans v1.28.3"
    **Publié :** 29 juin 2026

    Version de correction de bugs — pas de changement de données, de configuration ou de locale ; un remplaçable direct qui rend les comptages d'entités par île fiables après les redémarrages du serveur.

    - 🐛 **Les comptages d'entités ne dérivent plus après un redémarrage.** La carte reliant chaque entité à son île était conservée uniquement en mémoire et perdue à chaque redémarrage. Les entités rechargeées depuis les chunks ne réentraient jamais dedans, donc quand elles mouraient ou disparaissaient plus tard **hors de l'île**, leur comptage n'était jamais décrémenté et augmentait lentement. Les entités sont maintenant réenregistrées au chargement de leurs chunks, donc les suppressions hors île décrémentent correctement à nouveau.
    - 🩹 **Pas plus de croissance de map au déchargement des chunks.** La correspondance en mémoire est maintenant libérée quand un chunk se décharge (et reconstruite au rechargement), empêchant la croissance illimitée sur les serveurs de longue durée.

    [Release v1.28.3](https://github.com/BentoBoxWorld/Limits/releases/tag/1.28.3)

??? warning "Nouveautés dans v1.28.0 — Java 21 requis"
    **Publié :** 1er avril 2026

    - **Les fermes de duplication de Shulker sont maintenant correctement limitées sur Paper.** Utilise le `ShulkerDuplicateEvent` de Paper pour appliquer les limites avant la duplication, corrigeant un contournement où les Shulkers se téléportaient hors de l'île avant la vérification.
    - **Les limites de coffres en cuivre ne peuvent plus être contournées.** Toutes les variantes de coffres en cuivre (oxydés, cirés, grattés, créés par golem) sont maintenant normalisées vers un seul matériau suivi. Les transitions d'état de bloc sont correctement comptées.
    - **Les entrées de configuration invalides sont gérées proprement.** Les clés d'espace de noms malformées, les matériaux non-blocs et les matériaux incomptables (lave, eau, air) dans `blocklimits` produisent maintenant des messages d'avertissement clairs au lieu d'erreurs NPE.
    - 🔺 **Java 21 est maintenant requis** (précédemment Java 17). Assure-toi que ton serveur utilise Java 21 avant de mettre à jour.
    - Cible Spigot mise à jour vers 1.21.11.

    [Release v1.28.0](https://github.com/BentoBoxWorld/Limits/releases/tag/1.28.0)

??? note "Nouveautés dans v1.28.1"
    **Publié :** 7 avril 2026

    Correctif pour deux régressions dans 1.28.0 :

    - **Les bases de données existantes se chargent à nouveau.** Dans 1.28.0, les champs de map `IslandBlockCount` ont changé de `Map<Material, Integer>` vers `Map<NamespacedKey, Integer>`, cassant la lecture des fichiers JSON pré-1.28.0. Un `TypeAdapter` Gson rétrocompatible lit maintenant les noms d'enum legacy, les chaînes avec espace de noms et la forme tableau complexe. **Aucune migration manuelle requise** — les anciens fichiers se chargent tels quels.
    - **Les noms de blocs dans l'interface des limites sont à nouveau lisibles.** Les items s'affichaient comme `Minecraft:hopper` à cause d'un formatage de clé incorrect.

    [Release v1.28.1](https://github.com/BentoBoxWorld/Limits/releases/tag/1.28.1)

??? warning "Nouveautés dans v1.28.2 — Limites par dimension (migration de données)"
    **Publié :** 13 juin 2026

    - 🔺⚙️ **Limites par dimension.** Les comptages de blocs et d'entités, les limites et les offsets sont désormais suivis indépendamment pour l'Overworld, le Nether et l'End, corrigeant le bug de longue date où les comptages du Nether/End étaient remis à zéro au déchargement des chunks ([#43](https://github.com/BentoBoxWorld/Limits/issues/43)). Une valeur unique de `blocklimits`/`entitylimits` s'applique désormais séparément à chaque dimension, avec les nouvelles sections optionnelles de remplacement `blocklimits-nether`, `blocklimits-end`, `entitylimits-nether` et `entitylimits-end`.
    - 🔺 **Migration de données.** Les données existantes à dimension unique sont migrées vers l'emplacement **Overworld** au premier chargement. Le format sur disque change, alors faites une sauvegarde avant la mise à jour ; le retour à une version antérieure n'est pas pris en charge.
    - 🔺 **Permissions par dimension.** Un nouveau format à 6 segments, `<gamemode>.island.limit.<overworld|nether|end>.<KEY>.<NUMBER>`, limite une limite à une seule dimension. Le format à 5 segments existant s'applique toujours à toutes les dimensions.
    - 🐛 Corrections de précision du comptage : lits/portes comptés en double ([#86](https://github.com/BentoBoxWorld/Limits/issues/86)), retrait de blocs des golems/bonshommes de neige ancré sur la citrouille plutôt que sur le bloc de génération ([#127](https://github.com/BentoBoxWorld/Limits/issues/127)), trois bugs de comptage d'entités, œufs d'apparition qui ne sont plus consommés à la limite ([#134](https://github.com/BentoBoxWorld/Limits/issues/134)), et fuites de comptage lors du recomptage.
    - 🩹 Résout un crash `NoSuchFieldError` sur Minecraft 1.21.8 et antérieur causé par la référence à des blocs de cuivre de 1.21.9 ; ceux-ci sont maintenant résolus par nom.
    - 🔡 Tous les fichiers de localisation fournis ont été convertis des anciens codes couleur `&` vers MiniMessage, et les clés manquantes ont été synchronisées dans les 21 langues. Vérifie tes chaînes de localisation personnalisées par rapport aux nouveaux fichiers.

    Compatibilité : BentoBox API 2.7.1 · Minecraft 1.21.5 – 26.1.2 · Java 21.

    [Release v1.28.2](https://github.com/BentoBoxWorld/Limits/releases/tag/1.28.2)
