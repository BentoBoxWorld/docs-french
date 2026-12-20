# InvSwitcher

**InvSwitcher** sépare les inventaires des joueurs et d'autres aspects entre les différents mondes.

Créé et maintenu par [tastybento](https://github.com/tastybento).

{{ addon_description("InvSwitcher") }}

Ce qui suit est commuté par monde :

* Inventaire et armure
* Avancées
* Niveau de nourriture
* Expérience
* Santé
* Mode de jeu (créatif, survie, etc.)
* Argent (économie par monde, **désactivé par défaut**, activer avec `options.money: true`)

## Comment l'utiliser

1. Place le fichier jar de l'addon dans le dossier des addons du plugin BentoBox
2. Redémarre le serveur
3. Fait !

## Compatibilité avec d'autres plugins d'inventaire

!!! warning "Ne pas exécuter deux gestionnaires d'inventaire"
    InvSwitcher doit être le seul plugin gérant les inventaires par monde. L'exécuter aux côtés de Multiverse-Inventories, PerWorldInventory, MultiInv ou similaire fait que les deux plugins enregistrent et restaurent ton inventaire à chaque changement de monde, et ils écrasent les données de l'autre.

Le symptôme habituel est la disparition d'objets : ramasse un objet sur ton île, va au hall d'entrée, reviens, et l'inventaire de l'île est vide. Rien n'apparaît dans la console, car aucun plugin n'échoue — chacun enregistre fidèlement un état de joueur que l'autre a déjà réécrit. En test, l'inventaire de l'île s'est avéré être archivé sous la clé de stockage du *hall d'entrée*, et un inventaire vide sous celui de l'île.

La version d'InvSwitcher ne fait aucune différence. Si tu vois cela, cherche un second plugin d'inventaire avant toute autre chose.

### Multiverse-Inventories

Deux choses trompent couramment les administrateurs ici :

- **Laisser les mondes BentoBox en dehors de tous les groupes d'inventaire n'aide pas.** Les groupes contrôlent les mondes *partagent* un inventaire, non les mondes que Multiverse-Inventories gère. Il écrit toujours un profil par monde pour un monde qui n'est dans aucun groupe.
- **`/mv remove <world>` n'aide pas non plus.** Multiverse-Core réenregistre les mondes BentoBox à mesure qu'ils sont créés, donc la suppression est silencieusement annulée au redémarrage suivant. La définition de `auto-import-3rd-party-worlds: false` ne l'aide pas — cela supprime uniquement le balayage d'importation qui s'exécute au démarrage de Multiverse-Core, qui se produit avant que BentoBox ait créé ses mondes.

Multiverse-Inventories n'a pas d'option de configuration pour ignorer un monde, mais il a une permission de contournement. Active-le d'abord dans le `config.yml` de Multiverse-Inventories (il est fourni avec `false`) :

```yml
share-handling:
  enable-bypass-permissions: true
```

Puis accorde `mvinv.bypass.world.<world>` pour chaque monde BentoBox — y compris son nether et son end — à chaque joueur. Avec [LuckPerms](https://luckperms.net/) :

```
lp group default permission set mvinv.bypass.world.bskyblock_world true
lp group default permission set mvinv.bypass.world.bskyblock_world_nether true
lp group default permission set mvinv.bypass.world.bskyblock_world_the_end true
```

Définis les nœuds sur un groupe que chaque joueur hérite (comme `default`) couvre automatiquement les nouveaux joueurs. Répète pour chaque monde de mode de jeu que tu exécutes.

!!! tip "Les opérateurs n'obtiennent pas cette permission automatiquement"
    Donner l'accès op n'est pas suffisant — le nœud doit être accordé explicitement. Te tester en tant qu'op sans l'accès semble exactement comme si le correctif ne fonctionnait pas.

Utilise un nœud par monde. Évite `mvinv.bypass.world.*`, qui désactive Multiverse-Inventories pour tous les mondes, y compris ceux pour lesquels tu veux toujours l'utiliser.

## Config.yml

Le `config.yml` d'InvSwitcher liste les mondes qu'il gère, ce qu'il commute, ses réglages d'économie et si les modes de jeu ont le droit de demander des options.

### Mondes

Liste les mondes dans lesquels InvSwitcher agit. Les mondes du Nether et de l'End sont inclus automatiquement. Tu peux lister n'importe quel monde chargé, pas seulement ceux des modes de jeu BentoBox : ajoute un monde de lobby ou de spawn pour que les joueurs y aient un inventaire séparé. Utilise le nom exact du dossier du monde (majuscules et minuscules comprises) ; le monde doit être chargé avant que BentoBox ait fini de démarrer.

```yml
worlds:
- acidisland_world
- oneblock_world
- boxed_world
- bskyblock_world
- skyblock-world
- caveblock-world
- poseidon_world
- stranger_world
- skygrid-world
- raft_world
- brix_world
- parkour_world
- tradewinds_world
```

!!! warning "Les configs existantes ne sont pas réécrites"
    Les nouveaux mondes par défaut n'apparaissent qu'à la première installation. Si ton `config.yml` précède 1.19.2 et que tu utilises SkyGrid, Raft, Brix, Parkour ou TradeWinds, ajoute ces entrées à la liste `worlds:` à la main et redémarre. Un monde qui n'est pas listé n'est pas géré en silence — InvSwitcher enregistre les mondes sur lesquels il se branche au démarrage, donc vérifie cette liste pour confirmer.

### Options

Contrôle quels aspects du joueur sont commutés par monde et, optionnellement, par île.

```yml
options:
  inventory: true
  health: true
  food: true
  advancements: true
  gamemode: true       # mode de jeu (Survie/Créatif/etc.)
  experience: true
  ender-chest: true
  statistics: true
  money: false         # Argent par monde. Nécessite Vault.
  # Commutation d'inventaire par île
  # L'option au niveau du monde doit aussi être true pour que l'option île prenne effet.
  islands:
    active: true       # Activer la commutation par île globalement
    inventory: true    # Donner aux joueurs un inventaire différent sur chaque île qu'ils possèdent
    health: false
    food: false
    advancements: false
    gamemode: false
    experience: false
    ender-chest: true
    statistics: false
    money: false       # Portefeuilles par île. False = argent par monde uniquement.
```

Mets `islands.active: true` pour donner aux joueurs qui font partie de plusieurs îles des inventaires séparés (et autres aspects) par île, pas seulement par monde de mode de jeu. À partir de la 1.20.0, ça s'applique aux membres d'équipe comme aux propriétaires.

### Économie

**Désactivé par défaut** — InvSwitcher s'enregistre uniquement en tant qu'économie Vault si tu optes pour `options.money: true`. Une fois activé, InvSwitcher s'enregistre comme fournisseur d'économie Vault et garde un **solde distinct pour chaque monde commuté**. Les transactions (ventes en boutique, `/pay`, jobs, etc.) sont dirigées vers le solde du monde auquel elles appartiennent — même quand le joueur ciblé est hors ligne ou dans un autre monde. Les mondes qu'InvSwitcher ne gère pas sont transmis à ton plugin d'économie existant (par ex. EssentialsX) ; si aucune autre économie n'est présente, InvSwitcher gère tous les mondes lui-même.

!!! warning "Nécessite Vault"
    L'argent par monde nécessite le plugin [Vault](https://www.spigotmc.org/resources/vault.34315/). Un plugin d'économie séparé est optionnel — InvSwitcher peut être la seule économie. Si tu utilises l'addon **Bank**, les portefeuilles d'île deviennent eux aussi par monde.

Le bloc `economy:` n'est utilisé que lorsque `options.money` vaut `true` :

```yml
economy:
  starting-balance: 0.0              # Solde donné à la première entrée dans un monde géré (sauf si importé)
  currency-name-singular: Dollar
  currency-name-plural: Dollars
  fractional-digits: 2               # Chiffres après la virgule
  import-existing-balances: true     # Importer une fois le solde existant de chaque joueur, à la première entrée
  delegate-unmanaged-worlds: true    # Transmettre les mondes non gérés au plugin d'économie précédent
  debug: false                       # Journaliser chaque transaction dans la console (verbeux)
```

### Demandes des modes de jeu { #game-mode-requests }

Un mode de jeu peut demander à InvSwitcher les options dont il a besoin dans ses propres mondes, par exemple Boxed qui demande des progrès par île, pour que tu n'aies pas à les régler à la main. Dans ce cas :

- InvSwitcher se branche sur les mondes de ce mode de jeu, même s'ils ne sont pas dans la liste `worlds`.
- Les options demandées ne s'appliquent que dans ses mondes. Ton `config.yml` n'est pas modifié, et les autres mondes gardent les options ci-dessus.
- Seules les `options.*` peuvent être demandées, pas l'argent, les réglages d'économie ni la liste des mondes.
- Les demandes de chaque mode de jeu sont listées dans la console au démarrage.

```yml
game-mode-requests:
  allow: true   # false ignore toutes les demandes
  ignore: []    # modes de jeu dont les demandes sont ignorées, par ex. Boxed
```

Un mode de jeu de la liste `ignore` utilise les options ci-dessus, et seulement dans les mondes de la liste `worlds`. Si la section est absente, les demandes sont autorisées. Ajouté en 1.20.0.

## Commandes

Lorsque l'économie par monde est activée, chaque mode de jeu géré obtient ses propres commandes d'économie, limitées au monde de ce mode de jeu, donc `/bsb balance` affiche ton solde BSkyBlock et `/ai balance` ton solde AcidIsland, où que tu te trouves.

!!! tip
    `[player_command]` et `[admin_command]` sont les commandes qui diffèrent selon le mode de jeu que tu utilises.

=== "Commandes joueur"

    | Commande | Description |
    |---|---|
    | `/[player_command] balance` | Affiche ton solde d'argent pour ce monde |
    | `/[player_command] pay <joueur> <montant>` | Payer un autre joueur |

=== "Commandes admin"

    | Commande | Description |
    |---|---|
    | `/[admin_command] eco give <joueur> <montant>` | Donner de l'argent à un joueur |
    | `/[admin_command] eco take <joueur> <montant>` | Retirer de l'argent à un joueur |
    | `/[admin_command] eco set <joueur> <montant>` | Définir le solde d'un joueur |
    | `/[admin_command] eco balance <joueur>` | Afficher le solde d'un joueur |

## Permissions

!!! tip
    `[gamemode]` est un préfixe qui diffère selon le mode de jeu que tu exécutes — par exemple `bskyblock.invswitcher.balance`.

Les commandes d'économie ne sont enregistrées que lorsque `options.money` est activé et que Vault est installé, donc ces permissions n'ont d'importance que sur les serveurs exécutant l'économie par monde.

=== "Permissions joueur"
    - `[gamemode].invswitcher.balance` - (par défaut : `true`) - Le joueur peut utiliser la commande `balance`.
    - `[gamemode].invswitcher.pay` - (par défaut : `true`) - Le joueur peut utiliser la commande `pay`.

=== "Permissions admin"
    - `[gamemode].invswitcher.admin.eco` - (par défaut : `op`) - Le joueur peut utiliser la commande admin `eco`.
    - `[gamemode].invswitcher.admin.eco.balance` - (par défaut : `op`) - Le joueur peut utiliser la commande admin `eco balance`.
    - `[gamemode].invswitcher.admin.eco.give` - (par défaut : `op`) - Le joueur peut utiliser la commande admin `eco give`.
    - `[gamemode].invswitcher.admin.eco.take` - (par défaut : `op`) - Le joueur peut utiliser la commande admin `eco take`.
    - `[gamemode].invswitcher.admin.eco.set` - (par défaut : `op`) - Le joueur peut utiliser la commande admin `eco set`.

!!! note
    Les nœuds joueur sont par défaut à `true`, donc la plupart des serveurs n'ont rien à faire. Si ton plugin de permissions refuse les nœuds non listés, accorde-les à ton groupe par défaut.

## Ce qu'il fait
Cet addon te donne un inventaire, une santé, un niveau de nourriture, des avancées et une expérience séparés pour chaque mode de jeu installé et leurs mondes correspondants. Il te permet de jouer à chaque mode de jeu indépendamment l'un de l'autre.

## Un exemple
L'inventaire, la santé, le niveau de nourriture, les avancées et l'expérience de **BSkyBlock** sont partagés uniquement entre ses mondes correspondants :
- BSkyBlock_world
- BSkyBlock_world_nether
- BSkyBlock_world_the_end

**À noter :**
- Ce n'est pas limité aux mondes BentoBox. Cela s'applique à tous les mondes du serveur (pour l'instant).

## Journal des modifications

!!! warning "Nouveautés dans v1.20.0 — nécessite Java 25 et BentoBox 3.23.7"
    **Publié :** 4 décembre 2026

    - 🔺 **Java 25, Paper 26.3 et BentoBox 3.23.7.** InvSwitcher ne se charge plus sous Java 21. Les serveurs encore sous Java 21 doivent rester sur la 1.19.3.
    - **Commutation par île pour les membres d'équipe.** Les joueurs membres d'équipe (pas seulement propriétaires) de plusieurs îles ont maintenant des inventaires, des progrès et d'autres données séparés pour chaque île.
    - ⚙️ **Demandes des modes de jeu.** Les modes de jeu peuvent demander les options dont ils ont besoin dans leurs propres mondes. Une nouvelle section `game-mode-requests` désactive ça pour tous les modes de jeu ou certains d'entre eux. Voir [Demandes des modes de jeu](#game-mode-requests).
    - 🐛 **Les conteneurs ouverts sont fermés avant la commutation** : les objets tenus par le curseur ne sont plus perdus ni dupliqués quand un joueur change de monde, change d'île ou se déconnecte avec un coffre ouvert.
    - 🐛 **Coffre de l'Ender enregistré à la fermeture** : un crash ou une déconnexion ne laisse plus une copie périmée.
    - 🐛 **Le format de l'argent** est toujours `1.00`, et plus `1,00`, sur les serveurs non américains.
    - `plugin.yml` indique BentoBox comme dépendance, donc Paper affiche un message clair si BentoBox est absent.

    ⚙️ **Nouvelle section de config.** Pour avoir `game-mode-requests`, ajoute-la à `config.yml` ou supprime le fichier pour le régénérer. Si elle est absente, les demandes sont autorisées.

    Compatibilité : BentoBox API 3.23.7+, Paper Minecraft 26.3, Java 25.

    [Release v1.20.0](https://github.com/BentoBoxWorld/InvSwitcher/releases/tag/1.20.0)

??? note "Nouveautés dans v1.19.3"
    **Publié :** 4 août 2026

    - ⚙️ **L'argent par monde est maintenant désactivé par défaut.** InvSwitcher ne s'enregistre plus en tant qu'économie Vault sauf si tu optes pour `options.money: true` dans `config.yml`. Rien d'autre à propos de la fonctionnalité n'a changé.

    ⚙️ **Les configs existantes ne sont pas réécrites** — le nouveau défaut s'applique uniquement aux nouvelles installations. Si ton `config.yml` contient déjà `options.money: true` et que tu ne veux pas qu'InvSwitcher gère l'argent, règle-le à `false` et redémarrage.

    [Release v1.19.3](https://github.com/BentoBoxWorld/InvSwitcher/releases/tag/1.19.3)

??? warning "Nouveautés dans v1.19.2 — correction de retour en arrière, nouvelles permissions et mondes par défaut"
    **Publié :** 4 août 2026

    Compatibilité : BentoBox 3.17.0 · Paper Minecraft 1.21.5 – 26.1.2 · Java 21.

    - 🐛 **Les inventaires ne font plus un retour en arrière pour les joueurs en ligne à l'arrêt.** BentoBox ferme sa base de données immédiatement après la désactivation des addons, donc la sauvegarde d'arrêt asynchrone a perdu la course et a été silencieusement abandonnée — tout ce qu'un joueur a fait depuis son dernier changement de monde a été perdu, et l'instantané périmé a ensuite été réécrit sur son inventaire réel à la connexion. Les sauvegardes d'arrêt sont maintenant synchrones ; les sauvegardes en jeu normales restent asynchrones. Les joueurs qui se sont déconnectés avant l'arrêt n'étaient jamais affectés, et les données déjà perdues ne peuvent pas être récupérées.
    - 🔺 **Les commandes d'économie fonctionnent pour les joueurs normaux.** `/[player_command] balance` et `pay` ont échoué avec une erreur de permission pour tous les non-op car `addon.yml` n'a déclaré aucune permission. Les nœuds sont maintenant enregistrés — `[gamemode].invswitcher.balance` et `.pay` sont par défaut à `true`, les nœuds admin `eco` à `op`. Voir la section Permissions ci-dessus. Si ton plugin de permissions refuse les nœuds non listés, accorde les nœuds joueur à ton groupe par défaut.
    - ⚙️ **Les mondes de mode de jeu manquants ajoutés à la config par défaut.** `skygrid-world`, `raft_world`, `brix_world` et `parkour_world` étaient absents de la liste `worlds:` expédiée, donc une installation fraîche ne les gérait pas en silence. **Les configs existantes ne sont pas réécrites** — ajoute les entrées à la main si tu utilises ces modes de jeu.
    - 📄 Nouvelle section sur la non-exécution d'un deuxième gestionnaire d'inventaire (Multiverse-Inventories, PerWorldInventory, MultiInv) — voir [Compatibilité avec d'autres plugins d'inventaire](#compatibilite-avec-dautres-plugins-dinventaire).

    [Release v1.19.2](https://github.com/BentoBoxWorld/InvSwitcher/releases/tag/1.19.2)

??? note "Nouveautés dans v1.19.1"
    **Publié :** 2 juillet 2026

    Version de correction de bugs — remplaçable sans modification de configuration ou de locale.

    - 🐛 **Boucle infinie de mort/résurrection avec santé par île corrigée.** Avec la santé par île activée, un joueur propriétaire de plus d'une île pouvait rester bloqué dans une boucle de respawn/écran de mort sans fin après la mort. Quand son état était capturé en pleine mort, il enregistrait une santé de `0` ; recharger cette valeur sur l'île de mort appliquait `setHealth(0)`, le tuant à nouveau dès le chargement du monde. InvSwitcher n'applique maintenant jamais une santé stockée fatale à un joueur vivant — une valeur stockée de `0` (seulement jamais produite en pleine mort) restaure la santé complète à la place, correspondant au comportement de respawn vanilla.

    [Release v1.19.1](https://github.com/BentoBoxWorld/InvSwitcher/releases/tag/1.19.1)

??? note "Nouveautés dans v1.19.0"
    **Publié :** 21 juin 2026

    Suite à la version 1.18.0 d'économie par monde. Remplaçable sans modification de configuration ou de locale.

    - 🐛 **L'économie autonome fonctionne maintenant toute seule.** InvSwitcher enregistre sa propre économie Vault par monde, mais BentoBox accroche Vault avant l'activation des addons, donc quand InvSwitcher était la seule économie du serveur, cet accrochage précoce ne trouvait rien et était abandonné — et les addons dépendant de l'économie comme **Bank** se désactivaient avec *"Vault est nécessaire"*. InvSwitcher enregistre maintenant un accrochage Vault frais avec BentoBox une fois que son fournisseur est en direct, donc il fonctionne comme l'économie unique du serveur (aucun plugin d'économie séparé comme EssentialsX n'est nécessaire).
    - 🐛 **Solde correct rapporté pour les transactions d'économie hors ligne.** L'admin `eco give/set/take` sur un joueur hors ligne rapportait un solde obsolète (par ex. « Nouveau solde : 0.00 » juste après avoir donné 2 000). L'argent était toujours stocké correctement ; le message de confirmation relisait le solde avant que la sauvegarde asynchrone n'ait vidé. Les commandes rapportent désormais le solde autoritaire retourné par la transaction elle-même, et le chemin de lecture après écriture hors ligne a été renforcé pour que deux transactions séquentielles rapides ne puissent plus perdre une mise à jour.

    [Release v1.19.0](https://github.com/BentoBoxWorld/InvSwitcher/releases/tag/1.19.0)

??? note "Nouveautés dans v1.17.0"
    **Publié :** 31 mars 2026

    - **Commutation d'inventaire par île.** Les joueurs qui possèdent plus d'une île peuvent maintenant avoir des inventaires séparés (et optionnellement santé, nourriture, expérience, coffre de l'end, statistiques) par île dans le même mode de jeu. Active `options.islands.active: true` et configure chaque sous-option. L'option au niveau du monde doit aussi être `true` pour que son équivalent île prenne effet.
    - ⚙️ Nouvelle section `options.islands` dans `config.yml`.
    - Correction : l'inventaire était perdu lors du retour à l'île d'origine.

    [Release v1.17.0](https://github.com/BentoBoxWorld/InvSwitcher/releases/tag/1.17.0)

??? note "Nouveautés dans v1.17.1"
    **Publié le :** 2026-05-09

    - 🐛 **Correction de l'inventaire vidé lors d'un téléport d'un monde BentoBox vers un monde non-BentoBox.** Auparavant, quand un joueur quittait un monde de jeu BentoBox (par ex. BSkyBlock) pour un monde non-BentoBox (par ex. l'overworld par défaut ou un monde d'un plugin tiers), son inventaire « extérieur » pouvait être perdu parce que chaque monde non-BentoBox stockait ses données sous sa propre clé. Tous les mondes non-BentoBox partagent désormais une seule clé de stockage, donc l'inventaire du joueur est toujours restauré correctement. Inclut une migration automatique des données enregistrées sous les anciennes clés par monde.

    [Release v1.17.1](https://github.com/BentoBoxWorld/InvSwitcher/releases/tag/1.17.1)

??? warning "Nouveautés dans v1.18.0 — nécessite BentoBox 3.17.0"
    **Publié le :** 2026-05-31

    - 🔺⚙️🔡 **Argent par monde.** InvSwitcher peut désormais donner à chaque monde de jeu sa propre économie séparée, en plus des inventaires, de la santé, de l'XP et des statistiques qu'il commute déjà. Avec `options.money` activé, il s'enregistre comme fournisseur d'économie Vault et dirige chaque transaction vers le solde du bon monde — même quand le joueur est hors ligne ou dans un autre monde.
    - ⚙️ **Nouvelle config :** `options.money`, `options.islands.money`, et un bloc `economy:` (solde de départ, noms de devise, chiffres décimaux, bascule d'import, bascule de délégation, débogage). Les configs existantes continuent de fonctionner ; les nouvelles clés sont ajoutées avec des valeurs par défaut sûres.
    - 🔡 **Nouvelles commandes et placeholders :** `balance` et `pay` par mode de jeu pour les joueurs, `eco give/take/set/balance` pour les admins, ainsi que les placeholders `<gamemode>_invswitcher_balance` et `<gamemode>_invswitcher_balance_formatted`, traduits dans toutes les langues fournies par BentoBox.
    - 🐛 Les avancées ne gonflent plus l'expérience lors d'un changement de monde.
    - 🐛 Les réinitialisations d'île de BentoBox ne vident plus l'inventaire du mauvais monde — InvSwitcher efface désormais les données *stockées* du bon monde à la place.

    🔺 **Nécessite BentoBox 3.17.0 :** InvSwitcher écoute désormais les événements de réinitialisation de joueur de BentoBox (dont le nouvel événement de réinitialisation d'argent), introduits dans la 3.17.0. Il ne se chargera pas sur les versions antérieures de BentoBox.

    🔺 **Changement de comportement de l'économie :** quand `options.money` est activé, InvSwitcher devient le fournisseur d'économie Vault du serveur. Les mondes qu'il ne gère pas sont transmis à ton économie existante (par ex. EssentialsX) ; les mondes gérés obtiennent leur propre solde par monde. Nécessite le plugin Vault.

    [Release v1.18.0](https://github.com/BentoBoxWorld/InvSwitcher/releases/tag/1.18.0)

## Placeholders

{{ placeholders_source("InvSwitcher") }}

## Traductions

{{ translations("InvSwitcher") }}
