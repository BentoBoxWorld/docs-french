# Guide du Joueur { #player-guide }

Nouveau sur un serveur BentoBox ? Ici, tu trouves l'essentiel : récupérer ton île, inviter tes potes, la protéger et te déplacer.

!!! info "Chaque serveur a sa commande"
    Cette page utilise `/island`, la commande de SkyBlock (BSkyBlock). Les autres modes de jeu ont la leur : `/ob` pour OneBlock, `/ai` pour AcidIsland, `/cave` pour CaveBlock, par exemple. Remplace simplement `/island` par celle de ton mode. Ton serveur a peut-être aussi désactivé certaines fonctionnalités ou changé les réglages par défaut.

## Commencer { #get-started }

Tape **`/island`**, c'est tout.

- Pas encore d'île ? Choisis-en une (s'il y a le choix) et tu y es téléporté direct.
- Tu as déjà une île ? `/island` te ramène à la maison.

Et voilà. Le reste, c'est comme tu veux.

## Se déplacer { #getting-around }

| Commande | Ce qu'elle fait |
|---|---|
| `/island` ou `/island go` | Te téléporte sur ton île |
| `/island sethome` | Place ta maison là où tu te trouves |
| `/island sethome <name>` | Ajoute une maison nommée, si ton serveur en autorise plusieurs |
| `/island go <name>` | Te téléporte à une maison nommée |
| `/island homes` | Liste tes maisons |
| `/island spawn` | Te téléporte au spawn du mode de jeu |
| `/island info` | Affiche les infos de l'île où tu te trouves |
| `/island near` | Affiche le nom des îles autour |

## Jouer avec des amis { #playing-with-friends }

Tes amis peuvent t'aider de deux façons.

**Rejoindre ton équipe.** Les membres de l'équipe partagent l'île pour de bon.

1. Invite-les : `/island team invite <name>`. Ils doivent être en ligne.
2. Ils acceptent avec `/island team accept` (ou en cliquant sur **Accepter** si une fenêtre s'ouvre).

Tu as changé d'avis ? `/island team uninvite <name>` annule l'invitation. Une invitation sans réponse expire toute seule, au bout d'un jour sur la plupart des serveurs.

!!! warning "Rejoindre l'île de quelqu'un d'autre"
    Si tu acceptes une invitation d'équipe, tu **perds généralement ta propre île**. Le jeu te demande de confirmer avant. Selon le serveur, ton inventaire peut aussi être vidé.

**Te filer un coup de main sans rejoindre.** Ils gardent leur propre île.

- `/island team trust <name>` : ils peuvent t'aider jusqu'à ce que tu les retires avec `/island team untrust <name>`.
- `/island team coop <name>` : ils peuvent t'aider jusqu'à ce que tout le monde dans ton équipe se déconnecte.

Ouvre **`/island team`** pour voir ton équipe, inviter des joueurs et gérer les rangs depuis un menu.

| Commande | Ce qu'elle fait |
|---|---|
| `/island team leave` | Quitter l'équipe. Le propriétaire doit d'abord donner l'île à quelqu'un |
| `/island team kick <name>` | Virer un membre |
| `/island team promote <name>` | Donner plus de droits à un membre |
| `/island team demote <name>` | Retirer des droits à un membre |
| `/island team setowner <name>` | Donner ton île à un autre membre |

## Sécuriser ton île { #keeping-your-island-safe }

Ton île est protégée d'office. Les visiteurs peuvent se balader, mais pas casser de blocs, ouvrir tes coffres ni toucher à tes animaux, sauf si tu les y autorises.

Ouvre **`/island settings`** pour choisir ce que les visiteurs, les joueurs en coop, les joueurs de confiance et les membres de l'équipe ont le droit de faire. Clique sur un réglage pour faire défiler les rangs autorisés.

| Commande | Ce qu'elle fait |
|---|---|
| `/island settings` | Choisir ce que chaque rang peut faire |
| `/island lock` | Verrouiller ton île pour bloquer les visiteurs (relance la commande pour déverrouiller) |
| `/island expel <name>` | Expulser un visiteur de ton île |
| `/island ban <name>` | Bannir un joueur de ton île |
| `/island unban <name>` | Lever un bannissement |
| `/island banlist` | Voir qui est banni |

Un truc est bloqué et tu ne sais pas pourquoi ? Le message te le dit en général. Demande au propriétaire de l'île, ou jette un œil à `/island settings`.

## Ton île { #your-island }

| Commande | Ce qu'elle fait |
|---|---|
| `/island setname <name>` | Donner un nom à ton île |
| `/island resetname` | Supprimer le nom |
| `/island language` | Changer la langue des messages BentoBox |
| `/island reset` | Repartir de zéro avec une nouvelle île. **Ton ancienne île est supprimée !** Ton serveur peut limiter le nombre de resets |

## Les extras de ton serveur { #extras-your-server-may-have }

Les serveurs ajoutent des fonctionnalités avec des add-ons. Voici les plus courants :

| Commande | Add-on | Ce qu'elle fait |
|---|---|---|
| `/island level` | [Level](../addons/Level/index.md) | Calcule le niveau de ton île |
| `/island top` | [Level](../addons/Level/index.md) | Affiche le classement des îles |
| `/island challenges` | [Challenges](../addons/Challenges/index.md) | Ouvre le menu des défis |
| `/island warps` | [Warps](../addons/Warps/index.md) | Liste les warps des joueurs ; écris `[Welcome]` sur la première ligne d'une pancarte pour ajouter le tien |
| `/island bank` | [Bank](../addons/Bank/index.md) | La banque partagée de ton île |
| `/island fly` | [IslandFly](../addons/IslandFly/index.md) | Voler sur ton île |

Tape `/island help` pour voir toutes les commandes dispo.

## Streams et vidéos { #streaming }

!!! tip "Streamers, bienvenue !"
    Tu streames ou tu fais des vidéos sur un mode de jeu BentoBox ? Fonce ! Partage le lien de ton live ou de ta vidéo sur le [Discord BentoBox](https://discord.bentobox.world) et l'équipe BentoBox le mettra en avant.

**Règles pour les streams et vidéos**

- Streamers perso ou chaînes pro, avec ou sans structure : c'est OK
- Monétisation, rediffusions et clips : OK aussi
- Un lien vers [docs.bentobox.world](https://docs.bentobox.world) dans la description, ça nous fait toujours plaisir

Pour Minecraft lui-même, respecte les [règles d'utilisation de Mojang](https://www.minecraft.net/usage-guidelines). Et quand tu joues sur un serveur, pense à vérifier ses règles à lui aussi.
