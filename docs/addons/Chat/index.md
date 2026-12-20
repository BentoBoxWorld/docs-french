# Chat

**Chat** fournit un **Chat d'équipe** et un **Chat d'île** pour permettre à tes joueurs de parler en privé à leurs visiteurs ou aux autres membres de l'équipe de l'île.

Créé et maintenu par [tastybento](https://github.com/tastybento).

{{ addon_description("Chat") }}

## Chat de l'île

Lorsqu'il est activé, le chat est limité aux joueurs sur l'île uniquement, y compris les visiteurs. Les administrateurs ou les modérateurs peuvent écouter les chats d'île en utilisant une commande d'espionnage.

## Chat d'équipe

Lorsqu'il est activé, les chats n'iront qu'aux membres de l'équipe. Les joueurs en équipe peuvent basculer si leur chat ira sur le canal de chat d'équipe ou non. Les administrateurs peuvent écouter tous les chats d'équipe en utilisant une commande d'espionnage.

## Commandes
### Commandes du joueur

* `chat` - bascule le chat de l'île activé et désactivé
* `teamchat` - bascule si le chat du joueur va au canal d'équipe ou non
* `muteteamchat` (alias `mtc`) - silencieuse les messages de team chat entrants sans désactiver le team chat. Nécessite la permission `[gamemode].chat.team-chat.mute`. L'état de mute est automatiquement effacé quand le joueur quitte ou est expulsé de son équipe.

### Commandes Admin

* `chatspy` - bascule le chat de l'île activé et désactivé
* `teamchatspy` - bascule si le chat du joueur va au canal d'équipe ou non

La configuration a également des paramètres pour enregistrer tous les chats si nécessaire.

## Configuration

```
# Configuration file for Chat
team-chat:
  # Lists the gamemodes in which you want the Team Chat to be effective.
  gamemodes:
  - BSkyBlock
  - AcidIsland
  - CaveBlock
  - SkyGrid
  # If players are outside a game world, team chat can still exist for one game mode.
  default-teamchat-gamemode: ''
  # Additional worlds (per game mode) where team chat should be captured.
  # Useful for shared spawn/hub worlds where players still want team chat to work.
  # If more than one game mode covers a world, chat may go to multiple teams.
  # Example:
  #   extra-chat-worlds:
  #     BSkyBlock:
  #       - world
  #       - world_nether
  #       - spawn_world
  extra-chat-worlds: {}
  # Log team chats to console.
  log: false
island-chat:
  # Lists the gamemodes in which you want the Island Chat to be effective.
  gamemodes:
  - BSkyBlock
  - AcidIsland
  - CaveBlock
  - SkyGrid
  # Log island chats to console.
  log: false
chat-listener:
  # Sets priority of AsyncPlayerChatEvent. Change this if Chat addon
  # is conflicting with other plugins which listen to the same event.
  # Acceptable values: lowest, low, normal, high, highest, monitor
  priority: NORMAL
```

## Permissions

```
permissions:
  '[gamemode].chat.team-chat':
    description: Le joueur peut utiliser le chat d'équipe
    default: true
  '[gamemode].chat.island-chat':
    description: Le joueur peut utiliser le chat d'île
    default: true
  '[gamemode].chat.team-chat.mute':
    description: Le joueur peut silencieuser le team chat entrant avec /is muteteamchat
    default: true
  '[gamemode].chat.spy':
    description: Le joueur peut utiliser l'espionnage du chat d'équipe ou d'île
    default: op

```

## Tu aimes cet addon ? { #aimez-cet-addon }
Tu peux [sponsoriser](https://github.com/sponsors/tastybento) pour obtenir plus d'addons comme celui-ci et l'améliorer !

## Changelog

??? note "Nouveautés dans v1.4.0"
    **Publié le :** 13 avril 2026

    - **Team chat dans des mondes supplémentaires** — Le team chat fonctionne maintenant en dehors des mondes de mode de jeu. Utilise `team-chat.extra-chat-worlds` dans `config.yml` pour lister les mondes supplémentaires (spawn, hub, etc.) par mode de jeu où le team chat doit être capturé.
    - **Mute team chat** — Les joueurs peuvent silencier les messages de team chat entrants avec `/is muteteamchat` sans quitter leur équipe. Le mute est automatiquement effacé à la sortie/expulsion de l'équipe.
    - **Migration MiniMessage** — Tous les 23 fichiers de locale convertis des anciens codes couleur `&` vers MiniMessage. Si tu as des fichiers de locale personnalisés, mets à jour `&a` → `<green>` etc., ou supprime-les pour les régénérer.
    - Correction de bug : null pointer exception lorsqu'un joueur utilisait `/is teamchat` sans île.

    [Release v1.4.0](https://github.com/BentoBoxWorld/Chat/releases/tag/1.4.0)

??? note "Nouveautés dans v1.4.1"
    **Publié le :** 2026-04-26

    - 🔡 **Correction de la locale tchèque** — Le fichier `cs.yml` contenait une entrée YAML malformée pour `island-chat-spy` provoquant une `ScannerException` au démarrage du serveur. Supprime `plugins/BentoBox/addons/Chat/locales/cs.yml` avant de redémarrer pour qu'il soit régénéré depuis la version corrigée.

    [Release v1.4.1](https://github.com/BentoBoxWorld/Chat/releases/tag/1.4.1)

??? note "Nouveautés dans v1.4.2"
    **Publié :** 12 décembre 2026

    Compatibilité : BentoBox API 3.14+ · Minecraft 1.21.5 – 26.4 · Java 21 (Minecraft 26.x demande Java 25). Aucun changement de config ni de locale.

    - 🐛 **Le chat d'île arrive sur la bonne île.** Quand deux joueurs utilisaient `/[player_command] chat` avec un message en même temps, le message de l'un pouvait être envoyé à l'île de l'autre.
    - 🔺 **BentoBox 3.14 est maintenant le minimum.** L'add-on ne se charge pas sur des versions plus anciennes.
    - Maintenant publié sur CurseForge.
    - `plugin.yml` dépend maintenant de BentoBox : Paper affiche un message clair si BentoBox est absent, et BentoBox peut déplacer le jar dans le dossier des add-ons s'il a été mis dans `plugins/` par erreur.

    [Release v1.4.2](https://github.com/BentoBoxWorld/Chat/releases/tag/1.4.2)

## Traductions

{{ translations("Chat") }}
