# DeathChest

**DeathChest** met tes objets dans un coffre quand tu meurs au lieu de les laisser tomber au sol — et, contrairement à un plugin de coffre de mort à usage général, il sait où se trouvent les îles.

Créé et maintenu par [tastybento](https://github.com/tastybento).

{{ addon_description("DeathChest") }}

## Pourquoi un addon de coffre de mort spécifique à l'île

Un plugin de coffre de mort conventionnel suppose deux choses : que le joueur est mort quelque part où un coffre peut être placé, et qu'il peut y retourner par la suite. Sur un serveur d'île, aucune hypothèse ne tient.

- **Le vide.** Un joueur qui tombe de son île meurt dans un espace vide, souvent sous le sol du monde. Il n'y a pas de bloc pour construire une tombe, donc un plugin conventionnel laisse le coffre tomber dans le vide, abandonne, ou le place au niveau de la roche mère où personne ne peut l'atteindre.
- **Océans.** Sur AcidIsland l'espace autour d'une île est la mer. Le sol existe, mais il est à cent blocs de profondeur et sous l'eau — techniquement un endroit valide, pratiquement un coffre perdu.
- **Les îles d'autres joueurs.** Un visiteur qui meurt ne peut généralement pas construire là, ne peut généralement pas casser le coffre, et ne peut souvent pas l'ouvrir non plus.
- **Le sauvage.** L'espace entre les îles n'est ni protégé ni accessible sans voler.

C'est pourquoi le conseil habituel finit par être « active juste `keepInventory` » — et avec cela, mourir n'a plus aucune importance.

DeathChest résout le problème du placement à la place, donc la mort peut toujours coûter quelque chose sans tout coûter.

## Comment l'emplacement du coffre est choisi

L'addon fonctionne en trois étapes et s'arrête à la première qui réussit.

1. **Où tu es mort** — mais uniquement s'il y a du sol accessible : un bloc libre avec quelque chose de solide dessous, dans `chest.search-depth` blocs sous toi, et non submergé. C'est le cas normal. Tu es mort sur ton île, tes affaires sont là où tu es mort.

2. **Sur ta propre île** — à côté du point d'accueil de ton île. Les morts au vide, les morts en mer, les morts dans la lave, les morts en visitant quelqu'un d'autre et les morts dans le sauvage atterrissent tous ici, c'est aussi où tu réapparais.

3. **Gardé de côté par l'addon** — si le joueur n'a pas d'île du tout, les objets vont dans la base de données de l'addon et sont récupérés avec `/[commande joueur] deathchest claim 1`.

!!! info "Pourquoi le « sol accessible » est la partie importante"
    Exiger du sol solide à portée, plutôt que n'importe quel sol solide, c'est ce qui empêche un coffre de se retrouver quelque part d'inutile. Un joueur qui tombe dans le vide se trouve toujours dans la colonne de son île, donc une recherche vers le bas illimitée serait heureux de trouver la roche mère et de laisser le coffre là. Sur un mode de jeu océanique, il trouverait le fond marin. L'échec de cette vérification n'est pas une erreur — c'est le signal qui envoie le coffre à l'étape 2, où le joueur peut réellement s'y rendre à pied.

## Installation

1. Mets le jar de l'addon dans le dossier `plugins/BentoBox/addons`
2. Redémarre le serveur (pour activer l'addon et avoir le fichier `config.yml` généré)
3. Personnalise les paramètres dans `config.yml` (optionnel)
4. Exécute `/bentobox reload` ou redémarre le serveur pour appliquer les nouveaux paramètres

!!! warning "DeathChest ne fait rien quand `keepInventory` est activé"
    Si la règle du jeu `keepInventory` conserve l'inventaire d'un joueur, il n'y a rien à stocker et l'addon s'écarte. Désactive `keepInventory` dans tes mondes de mode de jeu si tu veux que les coffres de mort sauvent les objets des joueurs.

## Commandes

!!! tip
    `[commande joueur]` et `[commande administrateur]` diffèrent en fonction du mode de jeu que tu exécutes.
    La configuration de `config.yml` du mode de jeu contient les paramètres qui te permettent de les modifier.
    Par exemple, sur BSkyBlock la `[commande joueur]` par défaut est `island` et la `[commande administrateur]` par défaut est `bsbadmin`.

### deathchest
**Commande** : `/[commande joueur] deathchest`
**Alias** : `deaths`, `grave`
**Description** : Ouvre un panneau avec une icône par coffre de mort, qui montre où il est, combien de temps il lui reste et combien de piles d'objets l'add-on garde de côté. Clic gauche pour récupérer les objets gardés ; clic droit pour te téléporter au coffre.
**Permission** : `[gamemode].deathchest`. Défaut : `true`.

Les coffres gardés de côté par l'addon plutôt que placés dans le monde s'affichent comme « gardé pour toi » au lieu de coordonnées.

### deathchest list
**Commande** : `/[commande joueur] deathchest list`
**Description** : Liste tes coffres de mort dans le chat au lieu du panneau. Les numéros sont ceux qu'utilisent `claim` et `tp`.
**Permission** : `[gamemode].deathchest`. Défaut : `true`.

### deathchest claim {number}
**Commande** : `/[commande joueur] deathchest claim {number}`
**Description** : Remet les objets que l'addon garde de côté pour ce coffre, plus toute expérience stockée. Les objets qui ne tiennent pas dans l'inventaire du joueur sont laissés tomber à ses pieds.
**Permission** : `[gamemode].deathchest`. Défaut : `true`.
**Exemple** : `/[commande joueur] deathchest claim 1`

C'est ainsi qu'un joueur récupère un coffre qui ne pouvait pas être placé dans le monde. Il récupère aussi tout débordement — voir [Comment les objets sont stockés](#how-items-are-stored).

### deathchest tp {number}
**Commande** : `/[commande joueur] deathchest tp {number}`
**Description** : Téléporte le joueur à ce coffre de mort.
**Permission** : `[gamemode].deathchest.teleport`. Défaut : `true`.
**Exemple** : `/[commande joueur] deathchest tp 1`

Requiert que `commands.allow-teleport` soit `true` dans `config.yml`. La commande ne mène qu'aux coffres situés sur tes propres îles. Un coffre sans bloc dans le monde ne peut pas être visité — récupère plutôt son contenu avec `claim`.

### admin deathchest
**Commande** : `/[commande administrateur] deathchest`
**Description** : Rapporte combien de coffres de mort sont stockés sur le serveur.
**Permission** : `[gamemode].admin.deathchest`. Défaut : `op`.

### admin deathchest {player}
**Commande** : `/[commande administrateur] deathchest {player}`
**Alias** : `deathchests`
**Description** : Répertorie les coffres de mort d'un joueur, montrant où le coffre est et où il est mort. Ces deux diffèrent quand le coffre a été relocalisé à l'île, ce qui rend facile de voir une mort au vide ou en mer en un coup d'œil.
**Permission** : `[gamemode].admin.deathchest`. Défaut : `op`.
**Exemple** : `/[commande administrateur] deathchest tastybento`

### admin deathchest purge
**Commande** : `/[commande administrateur] deathchest purge`
**Description** : Fait expirer tout de suite les coffres déjà arrivés à échéance, sans attendre la prochaine vérification.
**Permission** : `[gamemode].admin.deathchest`. Défaut : `op`.

### admin deathchest give {player} {number}
**Commande** : `/[commande administrateur] deathchest give {player} {number}`
**Description** : Rend à un joueur tout le contenu d'un de ses coffres de mort — les objets du bloc, ceux que l'addon garde de côté et l'expérience stockée — puis supprime le coffre. Les objets qui ne rentrent pas dans son inventaire tombent à ses pieds. Le joueur doit être en ligne ; il est prévenu qu'un admin a restauré son coffre.
**Permission** : `[gamemode].admin.deathchest`. Défaut : `op`.
**Exemple** : `/[commande administrateur] deathchest give tastybento 1`

Le numéro est celui qu'affiche `/[commande administrateur] deathchest {player}`. Chaque restitution est notée dans le journal du serveur.

### admin deathchest tp {player} {number}
**Commande** : `/[commande administrateur] deathchest tp {player} {number}`
**Description** : Te téléporte à l'un des coffres de mort d'un joueur. En jeu uniquement ; un coffre sans bloc dans le monde ne peut pas être visité.
**Permission** : `[gamemode].admin.deathchest`. Défaut : `op`.
**Exemple** : `/[commande administrateur] deathchest tp tastybento 1`

### admin deathchest debug
**Commande** : `/[commande administrateur] deathchest debug`
**Description** : Active ou désactive le mode débogage, sans redémarrage. Une fois activé, chaque mort est détaillée dans la console du serveur, et l'état actuel de l'addon y est affiché tout de suite.
**Permission** : `[gamemode].admin.deathchest`. Défaut : `op`.

Le réglage est enregistré dans l'option `debug` de `config.yml` — voir [Débogage](#debug).

!!! tip
    `[gamemode]` est un préfixe qui diffère selon le mode de jeu que tu exécutes.
    Le préfixe est le nom du mode de jeu en minuscules, c'est-à-dire que si tu utilises BSkyBlock, le préfixe est `bskyblock`.
    De la même manière, si tu utilises AcidIsland, le préfixe est `acidisland`.

## Permissions

| Permission | Défaut | Description |
|---|---|---|
| `[gamemode].deathchest` | `true` | Utilise `/[commande joueur] deathchest` pour voir tes coffres et récupérer les objets gardés de côté |
| `[gamemode].deathchest.teleport` | `true` | Utilise `/[commande joueur] deathchest tp {number}` |
| `[gamemode].deathchest.maxchests.<number>` | `false` | Nombre de coffres de mort que le joueur peut avoir à la fois, par ex. `bskyblock.deathchest.maxchests.5`. Remplace `chest.max-per-player`. `0` = illimité |
| `[gamemode].deathchest.expiry.<number>` | `false` | Durée de vie en minutes des coffres de mort du joueur, par ex. `bskyblock.deathchest.expiry.120`. Remplace `chest.expiry-minutes`. `0` = jamais |
| `[gamemode].admin.deathchest` | `op` | Utilise la commande d'administrateur |

## Comment les objets sont stockés { #how-items-are-stored }

Le bloc du coffre contient les objets. L'inventaire d'un joueur est 41 emplacements incluant l'armure et la main d'appel, et un coffre est 27, donc le **débordement est normal plutôt que rare**.

Tout ce qui ne tient pas est gardé de côté par l'addon et déplacé dans le coffre automatiquement chaque fois que le joueur le ferme. Donc un joueur vide le coffre, le ferme, et les objets suivants apparaissent — jusqu'à ce que rien ne reste. Une fois que le coffre et le magasin de l'addon sont tous deux vides, le bloc du coffre disparaît avec son record.

Si le bloc du coffre s'en va pour une raison que l'addon n'a pas causée — un world edit, un retour en arrière, un `/setblock` manuel — le record survit et se transforme en un coffre gardé de côté, dont le contenu se récupère avec `deathchest claim`.

## Hologrammes { #holograms }

Un texte flottant au-dessus de chaque coffre de mort permet de le repérer de loin. Il affiche **Coffre de mort**, le nom du joueur mort et un compte à rebours jusqu'à l'expiration du coffre.

Le texte vient de l'entrée `deathchest.hologram` des fichiers de langue de l'addon. Il accepte le formatage MiniMessage, peut tenir sur plusieurs lignes, et `[player]` est remplacé par le nom du joueur et `[time]` par le compte à rebours. Mets une chaîne vide pour désactiver les hologrammes.

Les hologrammes ne sont jamais enregistrés dans le monde : chacun est recréé au chargement de son chunk et supprimé avec son coffre, donc un crash ou un record supprimé ne peut pas en laisser traîner un.

## Protection

Le propriétaire peut toujours ouvrir ou casser son propre coffre de mort. Les autres se font refuser l'accès, avec le nom du propriétaire du coffre, sauf si l'île les laisse entrer.

- **Le flag d'île `DEATH_CHEST_ACCESS`** décide, par rang, qui d'autre peut ouvrir ou casser un coffre de mort sur cette île. Le propriétaire de l'île le règle dans les paramètres de son île, comme n'importe quel flag de protection. Sa valeur par défaut vient de `chest.team-access` : membres et au-dessus si `true`, propriétaire seulement si `false`.
- Un autre joueur n'y a accès que tant que le propriétaire du coffre **fait encore partie de l'équipe de l'île**. Un joueur exclu, ou parti, ne se fait pas piller son coffre par l'équipe qu'il a quittée.
- **Le pillage en PvP** est désactivé par défaut. Avec `pvp.killer-can-loot` activé, un joueur qui en tue un autre peut aussi ouvrir et casser le coffre de mort de sa victime. Voir [Pillage par le tueur](#killer-can-loot).
- `chest.protect-from-explosions` retire les coffres de mort des blocs détruits par les explosions de creeper, de TNT et de lit.
- `chest.protect-from-hoppers` empêche les entonnoirs et les wagonnets à entonnoir de vider les coffres de mort. Les entonnoirs peuvent toujours y déposer des objets.
- Un coffre posé à côté d'un coffre de mort ne fusionne pas avec lui en grand coffre, donc un entonnoir sous la moitié ordinaire ne peut pas le vider non plus.
- Les records sont supprimés quand une île est réinitialisée ou supprimée, puisque ses blocs vont être effacés avec elle.

## Configuration

Le fichier `config.yml` contient les paramètres ci-dessous. Les valeurs affichées sont les valeurs par défaut.

### Désactiver les modes de jeu
DeathChest opère dans tous les mondes de mode de jeu sur le serveur BentoBox par défaut.
Tu peux désactiver un mode de jeu en écrivant son nom sur une nouvelle ligne qui commence par `-`.

Exemple pour désactiver BSkyBlock :

```yml
disabled-gamemodes:
  - BSkyBlock
```

Valeur par défaut :

```yml
disabled-gamemodes: []
```

### Matériau du coffre
Le bloc utilisé pour le coffre de mort.

`CHEST` est l'apparence classique. `BARREL` est un bon choix pour les îles exiguës car il peut être ouvert même avec un bloc directement au-dessus.

Le matériau doit être un conteneur. S'il n'est pas — ou si le nom n'est pas un matériau réel — l'addon enregistre une erreur et revient à garder les objets de côté pour le joueur.

```yml
chest:
  material: CHEST
```

### Placer au lieu de mort
Place le coffre où le joueur est mort, si c'est un endroit qu'il peut atteindre et construire.

Définis à `false` pour toujours envoyer les coffres au point d'accueil de l'île à la place.

Les morts au vide, en dehors d'une zone d'autorisation de construction, ou dans un endroit inaccessible reviennent au point d'accueil de l'île indépendamment de ce paramètre.

```yml
chest:
  place-at-death-location: true
```

### Rayon de recherche
Jusqu'où regarder **latéralement**, en blocs, pour un endroit libre pour mettre le coffre. Plage 1 à 32.

```yml
chest:
  search-radius: 8
```

### Profondeur de recherche
Jusqu'où regarder **vers le bas**, en blocs, pour le sol pour que le coffre se tienne dessus. Plage 1 à 64.

C'est ce qui empêche un coffre de se retrouver loin en dessous du joueur — sur le fond marin d'un monde océanique, ou enterré dans le terrain. Si aucun sol n'est trouvé dans cette distance, le coffre va à l'île du joueur à la place, ce qui est généralement ce que tu veux.

L'augmenter permet aux coffres de suivre une longue chute jusqu'au sol ; l'abaisser envoie plus de morts à l'île.

```yml
chest:
  search-depth: 16
```

### Minutes d'expiration
Combien de minutes un coffre de mort dure avant d'expirer. `0` signifie jamais.

La permission `[gamemode].deathchest.expiry.<number>` remplace cette valeur joueur par joueur.

```yml
chest:
  expiry-minutes: 60
```

### Action d'expiration
Ce qui se passe quand un coffre de mort expire.

- `DROP` — casser le coffre et laisser les objets tomber au sol. Ils vont disparaître comme n'importe quel objet lâché au sol.
- `DELETE` — supprimer le coffre et son contenu.

```yml
chest:
  expiry-action: DROP
```

### Secondes de vérification d'expiration
À quelle fréquence, en secondes, vérifier les coffres expirés. Minimum 5.

```yml
chest:
  expiry-check-seconds: 60
```

### Max par joueur
Nombre maximum de coffres de mort qu'un joueur peut avoir à la fois. En cas de dépassement, le coffre le plus ancien du joueur expire tôt, suivant l'`expiry-action` ci-dessus. `0` signifie illimité.

Cela empêche un joueur qui continue de mourir de parsemer son île de coffres.

La permission `[gamemode].deathchest.maxchests.<number>` remplace cette valeur joueur par joueur.

```yml
chest:
  max-per-player: 3
```

### Accès à l'équipe
Valeur par défaut du flag d'île `DEATH_CHEST_ACCESS`, que les propriétaires d'île peuvent changer dans les paramètres de leur île.

`true` laisse les membres de l'île ouvrir les coffres de mort les uns des autres ; `false` réserve ça au propriétaire de l'île. Le propriétaire d'un coffre peut toujours l'ouvrir, et les autres joueurs seulement tant que ce propriétaire fait encore partie de l'équipe de l'île — voir [Protection](#protection).

Il faut redémarrer le serveur après l'avoir changé, car le flag est enregistré au démarrage.

```yml
chest:
  team-access: true
```

### Protéger des explosions
Empêche les coffres de mort d'être soufflés par des creepers, TNT et ainsi de suite.

```yml
chest:
  protect-from-explosions: true
```

### Protéger des entonnoirs
Empêche les entonnoirs et les wagonnets à entonnoir de vider les coffres de mort. Ils peuvent toujours y déposer des objets.

```yml
chest:
  protect-from-hoppers: true
```

### Pillage par le tueur { #killer-can-loot }
Laisse un joueur qui en tue un autre ouvrir et casser le coffre de mort de sa victime. La victime garde aussi son accès.

Quand c'est activé, un joueur tué sur une île où le PvP est activé a son coffre à l'endroit de sa mort, même si ce n'est pas son île, pour que le tueur puisse l'atteindre. Les morts au-dessus du vide envoient toujours le coffre sur l'île de la victime. La protection de l'île, comme qui peut ouvrir les conteneurs, s'applique toujours au tueur.

Le tueur est toujours enregistré : si tu actives l'option plus tard, elle vaut aussi pour les coffres déjà existants.

```yml
pvp:
  killer-can-loot: false
```

### Stocker l'expérience
Stocke l'expérience abandonnée du joueur avec le coffre et remets-la quand il est ouvert.

```yml
experience:
  store: true
```

### Pourcentage d'expérience
Pourcentage de l'expérience abandonnée du joueur à stocker, 0 à 100. Le reste est perdu, ce qui maintient un coût à la mort.

S'applique uniquement quand `experience.store` est `true`.

```yml
experience:
  percent: 100
```

### Notifier à la mort
Dis au joueur où son coffre de mort est quand il meurt, et combien de temps il durera.

Le message nomme le monde en utilisant le nom convivial du mode de jeu, ajoutant `Nether` ou `L'End` (`The End` en anglais) quand la mort n'était pas dans le monde d'en haut.

```yml
notify:
  on-death: true
```

### Permettre le téléportation
Permettre à `/[commande joueur] deathchest tp {number}` de téléporter le joueur à son coffre.

Les joueurs ont encore besoin de la permission `[gamemode].deathchest.teleport`.

```yml
commands:
  allow-teleport: true
```

### Débogage { #debug }
Écrit un rapport détaillé de chaque mort dans la console du serveur : dans quel monde elle a eu lieu, si un autre plugin a conservé l'inventaire ou pris les objets lâchés, et où le coffre a fini. Active-le si les coffres de mort n'apparaissent pas et que tu dois comprendre pourquoi.

Tu peux aussi l'activer ou le désactiver en jeu, sans redémarrage, avec `/[commande administrateur] deathchest debug`.

```yml
debug: false
```

## Journal des modifications

!!! warning "Nouveautés dans v1.1.0 — panneau, hologrammes, flag d'accès et pillage en PvP"
    **Publié :** 17 décembre 2026

    Compatibilité : BentoBox API 3.24.0+ · Minecraft 26.1.2 – 26.4 · Java 25.

    - 🔡 **Panneau des coffres de mort.** `/[commande joueur] deathchest` ouvre un panneau. La liste dans le chat est maintenant `/[commande joueur] deathchest list`.
    - 🔡 **Hologrammes** au-dessus des coffres de mort, avec un compte à rebours. Voir [Hologrammes](#holograms).
    - 🔺🔡 **Flag d'île `DEATH_CHEST_ACCESS`.** Les propriétaires d'île choisissent qui peut ouvrir les coffres de mort des autres joueurs. Voir [Protection](#protection).
    - ⚙️ **Limites par permission** pour le nombre de coffres et leur durée. Voir [Permissions](#permissions).
    - 🔡 **Commandes admin `give` et `tp`**, et une bascule `debug`.
    - ⚙️🔡 **Pillage en PvP**, désactivé par défaut. Voir [Pillage par le tueur](#killer-can-loot).
    - ⚙️ **Protection contre les entonnoirs**, activée par défaut. Si les joueurs vident leurs propres coffres de mort avec des entonnoirs, mets `chest.protect-from-hoppers: false`.
    - 🐛 Les coffres de mort ne fusionnent plus avec un coffre posé à côté.

    🔺 **`chest.team-access: false` laisse maintenant entrer le propriétaire de l'île.** Avant, seul le joueur mort pouvait ouvrir le coffre. Les opérateurs du serveur peuvent maintenant ouvrir n'importe quel coffre de mort sur une île.

    🔡 **Note sur les locales :** si tu as personnalisé `deathchest.hologram`, ajoute `[time]` pour afficher le compte à rebours.

    [Release v1.1.0](https://github.com/BentoBoxWorld/DeathChest/releases/tag/1.1.0)

## Traductions

{{ translations("DeathChest") }}

## Source
Tu veux contribuer ? Voir le code source de cette documentation à [GitHub](https://github.com/BentoBoxWorld/docs/blob/master/docs/addons/DeathChest/).
