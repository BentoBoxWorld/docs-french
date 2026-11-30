# Îles Concurrentes

BentoBox permet aux administrateurs d'autoriser les joueurs à avoir plus d'une île par monde. Cette page explique comment cela fonctionne et certaines des implications.

## Comment Activer

Par défaut, les joueurs ont une île. Augmentez le nombre pour tous les modes de jeu avec `island.concurrent-islands` dans le `config.yml` de BentoBox, ou pour un mode de jeu avec `world.concurrent-islands` dans son propre `config.yml` (`0` utilise la valeur de BentoBox). Donnez aux joueurs individuels une limite différente avec la permission `[gamemode].island.number.<n>`.

## Comment Utiliser

### Création

Si les joueurs sont autorisés à créer plus d'une île, ils peuvent le faire en utilisant la commande `create`, par exemple :

`/island create`

Cela fonctionne de la même manière que toute autre création d'île et le joueur sera généralement téléporté à l'île après sa création.

### Aller aux Îles

Une fois que les joueurs ont plus d'une île, ils peuvent se téléporter entre elles en utilisant la commande `go`, par exemple :

`/island go`

Cette commande affichera tous les foyers nommés que le joueur a définis ainsi que les noms de toutes les îles qu'il possède. Si le joueur a nommé son île en utilisant la commande `setname`, elle sera dans la liste, mais s'il ne l'a pas fait, l'île sera listée par le nom d'île par défaut suivi d'un nombre, par exemple « l'île de tastybento 2 ». Le nombre de l'île peut changer quand le serveur est redémarré, donc les joueurs devraient être encouragés à nommer leurs îles.

### Définition des Foyers

Les joueurs peuvent définir l'emplacement par défaut de leur île en exécutant la commande `sethome`. Si les joueurs ont la possibilité de définir plusieurs foyers, ils peuvent les définir en utilisant la commande `sethome [home name]`. Le nombre maximum de foyers autorisés dans la configuration pour le monde du jeu est partagé entre toutes les îles que le joueur possède.

### Transfert d'Île

La propriété de l'île peut être transférée à d'autres joueurs dans l'équipe en utilisant la commande `setowner`. La propriété ne peut pas être transférée si le destinataire a déjà atteint son nombre maximum d'îles concurrentes.

Le plafond s'applique à la fois à `/island team setowner` et `/[admin] team setowner`. Pour autoriser davantage d'îles au destinataire, augmentez d'abord sa permission `[gamemode].island.number.<n>`.

Après `/island team setowner`, le propriétaire précédent reste sur l'île en tant que Sous-Propriétaire. Après la commande d'admin, il reste en tant que Membre.

#### Transfert depuis la console (admin)

Exécutée en jeu, `/[gamemode] admin team setowner <player>` transfère l'île sur laquelle l'admin se **tient** et demande une confirmation.

Vous pouvez aussi nommer le propriétaire actuel de l'île :

`/[gamemode] admin team setowner <newOwner> <islandOwner>`

Nommer l'île de cette manière signifie que l'admin n'a plus besoin de se tenir dessus, de sorte que la commande fonctionne depuis la **console du serveur** — et donc depuis une automatisation telle que Skript. Lorsqu'elle est exécutée depuis la console, l'invite de confirmation est ignorée, car la console ne peut pas y répondre.

- `<newOwner>` — le joueur qui devient le propriétaire. Il n'a **pas** besoin d'être en ligne ni de se tenir où que ce soit ; n'importe quel joueur que BentoBox connaît déjà (ou un UUID brut) fonctionne.
- `<islandOwner>` — le propriétaire actuel, utilisé uniquement pour identifier **quelle** île transférer. La commande transfère l'île que ce joueur possède réellement ; si son île active est une île d'équipe appartenant à quelqu'un d'autre, le transfert est refusé. S'il possède plus d'une île, son île **principale/active** est utilisée.

Le plafond d'îles concurrentes s'applique toujours : si `<newOwner>` a déjà atteint son nombre maximum d'îles, le transfert est refusé, et vous devez d'abord augmenter sa permission `[gamemode].island.number.<n>` (ou le paramètre `concurrent-islands` du monde). Comme pour la forme en jeu, le propriétaire précédent est rétrogradé au rang de Membre de l'île plutôt que retiré.

### Équipes

- Les équipes appartiennent à une île et ne s'étendent pas entre les îles.
- Par défaut, un joueur dans une équipe ne peut pas posséder une autre île. Définez `world.disallow-team-member-islands: false` dans le `config.yml` du mode de jeu pour permettre aux membres de l'équipe d'avoir leurs propres îles, auquel cas les joueurs peuvent être membres de plusieurs équipes sur différentes îles.

## Support du Mode de Jeu

Tous les modes de jeu supportent les îles concurrentes.

## Support des Compléments

Quand un complément a besoin de « l'île du joueur » (pour une commande, un placeholder ou un panneau), BentoBox lui donne l'île sur laquelle le joueur se tient s'il y appartient, sinon l'île sur laquelle il s'était trouvé la dernière fois. Ainsi, les joueurs avec plusieurs îles devraient exécuter les commandes d'île en se tenant sur l'île qu'ils visent.

| Complément | Avec îles concurrentes |
|-------|-------------------------|
| Bank | Chaque île a son propre compte bancaire. L'argent n'est pas partagé entre les îles d'un joueur. |
| Biomes | Les achats et changements de biomes s'appliquent à une île. |
| Border | Chaque île a sa propre bordure. Le type et la couleur de bordure qu'un joueur choisit sont personnels, donc ils s'appliquent sur toutes ses îles. |
| Challenges | Avec `store-island-data: true` (par défaut), la progression est conservée par île, donc chaque île commence ses défis à zéro. Avec `false`, la progression appartient au joueur et est partagée par toutes ses îles. Les défis d'équipe sont toujours par île. |
| Chat | Le chat de l'île va à l'équipe de l'île sur laquelle le joueur se trouve. |
| CheckMeOut | Un joueur a une soumission par monde, pas une par île. |
| DeathChest | Les coffres sont liés à l'île sur laquelle ils ont été placés et sont supprimés quand cette île est supprimée. |
| Greenhouses | Les serres appartiennent à l'île sur laquelle elles sont construites. |
| InvSwitcher | Les inventaires passent par monde. Avec `options.islands.active: true` (par défaut), un joueur qui possède plusieurs îles obtient également des objets séparés sur chaque île. Choisissez ce qui est conservé séparé sous `options.islands`. |
| IslandFly | Le vol fonctionne sur n'importe quelle île sur laquelle le joueur se trouve, si son rang là-bas le permet. |
| IslandStats | Les statistiques sont conservées par île. |
| Level | Chaque île a son propre niveau. Le Top Ten liste les îles, donc un joueur avec plusieurs îles peut apparaître plusieurs fois. |
| Likes | Les likes, dislikes et étoiles sont conservés par île. |
| Limits | Les comptages et limites de blocs et d'entités sont par île. |
| MagicCobblestoneGenerator | Les générateurs déverrouillés et actifs sont conservés par île. |
| Upgrades | Les niveaux d'amélioration sont achetés et conservés par île. |
| Visit | Les paramètres de visite sont par île. `/visit <player>` va à l'île que BentoBox choisit pour ce joueur, comme décrit ci-dessus. |
| Warps | Un joueur a un seul panneau warp par monde, entre toutes ses îles. |

CauldronWitchery, DimensionalTrees, ExtraMobs, FarmersDance et TwerkingForTrees ne conservent aucune donnée d'île, donc ils fonctionnent de la même manière quel que soit le nombre d'îles qu'un joueur possède.
