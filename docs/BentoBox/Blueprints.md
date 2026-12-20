# Îles de Démarrage (Blueprints) { #starter-islands-blueprints }

Quand un joueur crée une île, BentoBox colle une île de démarrage pour lui. Ces îles de démarrage sont des **blueprints**, que tu construis et sauvegardes en jeu. Un **bundle** groupe un blueprint Overworld, Nether et End en un seul choix dans le menu Créer une Île, avec sa propre icône, nom et description.

Chaque mode de jeu est livré avec quelques bundles. Tu peux les modifier, ajouter les tiens, offrir des îles VIP uniquement, les facturer, et exécuter des commandes quand l'une est choisie.

!!! info "Commandes sur cette page"
    Les commandes sont affichées pour BSkyBlock (`/bsbadmin`). Utilise la commande d'administration de ton mode de jeu à la place, par exemple `/oba` pour AOneBlock ou `/acid` pour AcidIsland. `blueprint` peut être raccourci à `bp`.

## Créer une île de démarrage { #make-a-starter-island }

1. **Construis-la.** Construis l'île quelque part dans le monde du mode de jeu, loin des autres îles. Mets au moins un bloc de **bedrock** dedans : le bloc de bedrock le plus élevé devient le centre de l'île, et BentoBox n'enregistrera pas un blueprint sans un.
2. **Ajouter les panneaux (optionnel).** Place une pancarte avec `[spawn_here]` sur la première ligne où les joueurs doivent apparaître, face à la direction qu'ils doivent regarder. Ajoute une pancarte avec `[start]` sur la première ligne pour un message de bienvenue. Voir [Panneaux](#signs).
3. **Sélectionne-la.** Tiens-toi à un coin et exécute `/bsbadmin bp pos1`, puis au coin opposé `/bsbadmin bp pos2`. Utilise ceux-ci, pas la sélection de WorldEdit.
4. **Copie-la.** `/bsbadmin bp copy`. Ajoute `air` si l'île sera collée dans l'eau ou la pierre (AcidIsland, CaveBlock, Poseidon), ainsi l'air autour est aussi collé. Ajoute `biome` pour garder les biomes, ou `nowater` pour laisser de côté les blocs d'eau. Voir [Ce que font `air` et `nowater`](#what-air-and-nowater-do).
5. **Vérifie-la.** Va quelque part vide et exécute `/bsbadmin bp paste` pour voir ce que tu as copié.
6. **Enregistre-la.** `/bsbadmin bp save <name>`, par exemple `/bsbadmin bp save vip_island`.
7. **Offre-la aux joueurs.** Ouvre `/bsbadmin bp` et mets le blueprint dans un bundle (section suivante).

Pour remplacer l'île par défaut du mode de jeu au lieu d'en ajouter une nouvelle, enregistre-la sur son blueprint (généralement `island`, `nether-island` et `end-island`). On te demandera de confirmer.

!!! tip "Garde-la petite"
    Le plaisir des modes de jeu d'îles est de grandir à partir de très peu. Commence les joueurs avec juste assez de blocs et d'objets pour commencer.

**Conversion de schematics WorldEdit :** les blueprints ne sont pas des schematics, mais tu peux coller un schematic avec WorldEdit, ajouter le bedrock et les panneaux, puis sélectionner, copier et enregistrer avec les commandes blueprint comme ci-dessus. Fais ceci pour chaque île Nether et End aussi.

### Ce que font `air` et `nowater` { #what-air-and-nowater-do }

Sans `air`, seuls les blocs que tu as construits sont copiés. Quand l'île est collée, tous les autres emplacements de la zone restent tels qu'ils sont dans le monde : l'eau ou la pierre qui s'y trouve reste.

Avec `air`, chaque emplacement de la zone est copié, donc toute la zone remplace ce qui se trouve dans le monde, air compris. Le bloc simple le plus courant de la zone (généralement l'air, ou l'eau pour une île en mer) est enregistré une seule fois plutôt qu'une fois par emplacement : une grande copie avec `air` ne produit donc pas un gros fichier.

`nowater` laisse l'eau de côté : partout où il y avait de l'eau, le monde reste tel quel au collage. Combiné avec `air`, la zone n'est plus copiée en entier, donc chaque bloc d'air est enregistré un par un et le fichier est plus gros. N'utilise `air nowater` que si l'eau du monde doit rester, par exemple dans un océan.

## Bundles : les choix du menu Créer une Île { #bundles-the-choices-in-the-create-island-menu }

Ouvre le Gestionnaire de Blueprint avec **`/bsbadmin bp`**. Il liste les bundles ; clique sur un pour le modifier.

| Pour… | Fais ceci |
|---|---|
| Créer un bundle | Clique sur la bannière verte, puis tape un nom |
| Mets un blueprint dans un bundle | Clique sur un blueprint en bas pour qu'il brille, puis clique sur l'emplacement vert (Overworld), rouge (Nether) ou jaune (End) |
| Vide un emplacement | Clic droit dessus |
| Change l'icône du bundle | Clique sur un objet de ton inventaire |
| Renomme-le | Clic droit sur le bundle dans la liste principale, puis tape le nom |
| Change la description | À l'intérieur du bundle, clique sur son icône (en haut à gauche), puis tape-la. Les codes de couleur comme `&c` fonctionnent |
| Choisis où il apparaît dans le menu | Clic gauche sur l'icône d'emplacement pour le déplacer plus tard, clic droit pour le déplacer plus tôt |
| Rends-le VIP uniquement | Clique sur la peinture pour exiger une permission. La permission est affichée sur l'icône, par exemple `bskyblock.island.create.vip_island` |
| Facture-le | Clique sur l'lingot d'or : clic gauche/droit ajoute/supprime 1, clic maj 100. Nécessite Vault et un plugin économique |
| Exécute des commandes quand c'est choisi | Clique sur le bloc de commande et tape les commandes |
| Laisse les joueurs le prévisualiser | Clique sur la longue-vue. Voir [Laisser les joueurs prévisualiser un bundle](#letting-players-preview-a-bundle) |
| Limite le nombre de fois qu'un joueur peut le choisir | Clique sur l'horloge. Uniquement affiché quand les joueurs peuvent posséder plus d'une île |
| Supprime-le | Clic droit sur le TNT |

Chaque mode de jeu a un bundle appelé `default`, qui ne peut pas être supprimé. Il est utilisé quand un joueur ne choisit pas (par exemple quand les îles sont créées automatiquement à la première connexion).

Un bundle **doit** avoir un blueprint Overworld ; s'il n'en a pas, l'île par défaut est utilisée et une erreur est enregistrée. Les blueprints Nether et End sont optionnels ; sans eux, rien n'est collé dans ces mondes.

**Renomme les bundles et blueprints dans le gestionnaire ou avec `/bsbadmin bp rename`**, pas en renommant des fichiers.

Quand tu dois taper quelque chose, BentoBox ouvre une boîte de dialogue avec un champ de texte sur Minecraft 26 et plus, et pose la question dans le chat sur les serveurs plus anciens. Mets `island.dialogs.prompts: false` dans le `config.yml` de BentoBox pour toujours passer par le chat.

### Commandes quand un bundle est choisi { #commands-when-a-bundle-is-chosen }

Les commandes s'exécutent chaque fois qu'une île est créée avec le bundle, par exemple pour donner un kit de démarrage ou définir un rang. `[player]` et `[owner]` sont remplacés par le nom du joueur. Les commandes s'exécutent depuis la console sauf si elles commencent par `[SUDO]`, qui les exécute en tant que joueur :

```
lp user [player] parent add skyblock-starter
[SUDO] kit starter
```

### Facturer un bundle { #charging-for-a-bundle }

Définis un coût sur le bundle avec l'lingot d'or. Le joueur paie quand il crée ou réinitialise une île avec, et ne peut pas le choisir s'il n'a pas les moyens. Cela nécessite `use-economy: true` dans le `config.yml` de BentoBox et Vault avec un plugin économique ; sans eux l'lingot d'or n'est pas affiché.

### Laisser les joueurs prévisualiser un bundle { #letting-players-preview-a-bundle }

Dans le menu Créer une Île, un clic droit sur un bundle permet au joueur d'y jeter un œil avant de le choisir. Il est envoyé dans un monde vide, `bentobox_preview`, où il vole en mode aventure autour du blueprint Overworld du bundle, en taille réelle. Lui seul voit les blocs : rien n'est construit, et plusieurs joueurs peuvent faire un aperçu en même temps sans se voir. Le chat propose **[Choisir celle-ci]** et **[Retour à la liste]**. N'importe quelle commande, la fin du temps imparti ou une déconnexion termine l'aperçu et ramène le joueur là où il était. Si le serveur s'arrête pendant un aperçu, le joueur est ramené à sa prochaine connexion.

Chaque bundle a son propre réglage d'aperçu : la longue-vue dans le Gestionnaire de Blueprint. Tant que tu n'as rien choisi, seul le bundle `default` peut être prévisualisé, car tes propres bundles peuvent cacher des choses que les joueurs sont censés découvrir eux-mêmes.

L'aperçu se règle dans le `config.yml` de BentoBox :

```yaml
island:
  blueprint-preview:
    enabled: true   # false désactive les aperçus pour tous les modes de jeu
    duration: 60    # secondes avant que le joueur soit ramené
```

Limites : seul le blueprint Overworld est affiché, sans les mobs ni le contenu des coffres ; on ne peut pas ouvrir un aperçu en touchant l'écran, donc les joueurs Bedrock sur écran tactile ne peuvent pas encore s'en servir ; et un blueprint plus large que la distance de vue du joueur est coupé sur les bords.

## Panneaux { #signs }

| Première ligne de la pancarte | Ce qui se passe |
|---|---|
| `[spawn_here]` | Les joueurs apparaissent à cet endroit, face à la direction que la pancarte regarde. La pancarte est supprimée. Fonctionne dans les blueprints Nether et End aussi |
| `[start]` | Remplacé par le texte de bienvenue du fichier de locale du mode de jeu (`bskyblock.sign.line0` à `line3`), dans la langue du propriétaire. `[name]` dans ce texte devient le nom du propriétaire |
| N'importe quoi d'autre | Collé tel que écrit |

**Mobs nommés :** renomme une balise de nom pour inclure `[name]` dans une enclume et mets-la sur un mob dans ton île avant de copier. Le mob est nommé d'après le propriétaire de l'île quand l'île est collée.

## Livres { #books }

Un livre, ou un livre et une plume, placé dans un blueprint peut être rempli au moment où l'île est collée. Écris seulement une balise, comme `[welcome]`, sur sa première page, puis mets-le dans un coffre, un autre conteneur ou un pupitre avant de copier l'île. Le texte vient de `<gamemode>.books.<tag>` dans les fichiers de locale du mode de jeu, dans la langue du propriétaire de l'île :

```yaml
bskyblock:
  books:
    welcome:
      title: "Bienvenue"
      author: "Le serveur"
      signed: true
      text: |
        Salut [name] !
        [page]
        Ici commence une nouvelle page.
```

Le texte s'étale sur autant de pages qu'il faut, avec des coupures entre les mots. Une ligne qui ne contient que `[page]` commence une nouvelle page, et `[name]` devient le nom du propriétaire. La mise en forme marche comme dans les autres messages. Le livre est signé par défaut ; `signed: false` laisse un livre et une plume modifiables. Un livre sans texte correspondant est collé tel quel.

## Toutes les commandes blueprint { #all-blueprint-commands }

| Commande | Ce qu'elle fait |
|---|---|
| `/bsbadmin bp` | Ouvrir le Gestionnaire de Blueprint |
| `/bsbadmin bp pos1`, `pos2` | Définis les coins de la zone à copier |
| `/bsbadmin bp copy [air] [biome] [nowater]` | Copie la zone dans ton presse-papiers |
| `/bsbadmin bp origin` | Définis l'origine du collage sur le bloc auquel tu regardes |
| `/bsbadmin bp paste` | Colle ton presse-papiers où tu te tiens |
| `/bsbadmin bp save <name>` | Enregistre ton presse-papiers comme un blueprint |
| `/bsbadmin bp load <name>` | Charge un blueprint dans ton presse-papiers pour le modifier |
| `/bsbadmin bp list` | Liste les blueprints |
| `/bsbadmin bp rename <name> <new name>` | Renomme un blueprint |
| `/bsbadmin bp delete <name>` | Supprime un blueprint |
| `/bsbadmin bp sink` | Bascule si ce blueprint s'enfonce au fond de la mer quand collé |

## Les fichiers { #the-files }

Les blueprints et bundles sont stockés par mode de jeu dans `plugins/BentoBox/addons/<GameMode>/blueprints/` :

- `<name>.blueprint` : un blueprint, en JSON simple. Les anciens fichiers `.blu` (compressés) se chargent toujours.
- `<bundle>.json` : un bundle, en JSON simple.

Tu peux copier ces fichiers entre serveurs, les garder sous contrôle de version, ou les modifier. Pour chaque champ, voir [Format de Fichier Blueprint](Blueprint-Format.md).

## Vitesse de collage { #pasting-speed }

La copie et le collage se produisent un peu à la fois, donc les grandes îles ne gèlent pas le serveur ; une grande île peut prendre quelques secondes. Deux paramètres sous `island` dans le `config.yml` de BentoBox contrôlent cela :

| Paramètre | Par défaut | Ce qu'il fait |
|---|---|---|
| `paste-time-budget` | `10` | Millisecondes de chaque tick que le collage et la copie peuvent utiliser. Un tick dure 50 ms. BentoBox continue de placer des lots jusqu'à épuisement de ce temps, si bien que les grandes îles se collent beaucoup plus vite quand le serveur a du temps disponible. `0` place un lot par tick. |
| `paste-speed` | `64` | Nombre de blocs par lot. |

Si la création d'îles cause du lag, baisse d'abord `paste-time-budget`.

À partir de la 3.26.0, la progression s'affiche au-dessus de la barre d'accès rapide : `Construction : N %` pour le joueur dont l'île est en cours de création, et `Copie : N %` ou `Construction : N %` pour un admin qui copie ou colle un blueprint.

## Dépannage { #troubleshooting }

**« Au moins un bloc de bedrock doit être dans un blueprint ! »**
Ajoute un bloc de bedrock à l'île, copie à nouveau, puis enregistre.

**Les joueurs apparaissent au mauvais endroit, ou tombent.**
Ajoute une pancarte `[spawn_here]`, avec de l'air au-dessus pour le joueur.

**L'île est entourée de lacunes d'eau (ou de pierre) qui ne devraient pas être là**, ou l'eau du monde s'écoule dedans.
Copie avec `air` afin que l'espace autour de l'île fasse partie du blueprint. L'air est enregistré une seule fois pour toute la zone : une sélection plus grande coûte donc peu.

**Un bateau coule dans l'eau, ou un mob est coincé dans une dalle, après le collage.**
Le blueprint a été copié avant BentoBox 3.24.0, qui n'enregistrait pas la hauteur d'une entité dans son bloc. Colle-le, puis copie-le et enregistre-le de nouveau.

**Mon nouveau bundle ne s'affiche pas dans le menu Créer une Île.**
Vérifie qu'il a un blueprint Overworld, qu'il n'exige pas une permission que le joueur n'a pas, et, s'il a une limite d'utilisation, que le joueur ne l'a pas épuisée. Avec `hide-used-blueprints: true` dans le `config.yml` de BentoBox, les bundles utilisés sont masqués.

**La console signale un bundle `default` manquant ou cassé au démarrage.**
BentoBox vérifie le bundle `default` de chaque mode de jeu au chargement et indique le fichier à corriger, au lieu de laisser les joueurs avec une île vide. Restaure le fichier de bundle indiqué, ou corrige le blueprint vers lequel pointe le bundle. S'il n'y a pas de bundle `default` et qu'il existe exactement un autre bundle, c'est celui-ci qui est utilisé.

**La pancarte de bienvenue affiche `[start]`.**
Le texte `[start]` vient du fichier de locale du mode de jeu. Vérifie que `<gamemode>.sign.line0` à `line3` existent dedans.

## Voir aussi { #see-also }

- [Îles](About/IslandManagement.md) : création, réinitialisation et dimensionnement des îles
- [Agrandir le menu de création d'île](../Tutorials/generic/Bigger-Create-Island-Menu.md) et [Personnalisation des Menus](../Tutorials/generic/Customizable-GUI.md) : le menu que les joueurs choisissent
- [Format de Fichier Blueprint](Blueprint-Format.md) : pour éditer les fichiers
