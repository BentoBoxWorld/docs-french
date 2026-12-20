## Introduction

**Définir un monde BentoBox comme le monde par défaut du serveur** permet d'éviter la génération des **mondes vanille par défaut**.

!!! warning
    Dans cet exemple pas à pas/tutoriel, nous considérons que tu fais cela pour `BSkyBlock`.
    Le processus est le même pour les autres modes de jeu, mais **fais attention aux noms des mondes** !

## Préparations

1. La procédure entière doit être exécutée pendant que le serveur est **éteint**.
2. Supprime les mondes vanille (`world`, `world_nether`, `world_the_end`) en supprimant leurs dossiers.

![mondes à supprimer](https://user-images.githubusercontent.com/20014332/62977233-bebf1180-be1e-11e9-9ec8-ddcfd3352b13.png)

*Les dossiers en surbrillance sont ceux du monde par défaut. Ils doivent être supprimés.*

## server.properties

Ouvre le fichier `server.properties`.

Trouve la ligne suivante :
```properties
level-name=world
```

Remplace `world` par le nom du monde BentoBox. C'est généralement `[gamemode]_world`, où `[gamemode]` est le nom du mode de jeu en minuscules (par ex. `bskyblock` ou `caveblock`). Cependant, cela peut être modifié dans le fichier `config.yml` du mode de jeu, donc assure-toi que c'est le bon.

Par souci de simplicité, nous supposerons que le nom du monde reste inchangé et reste donc génériquement `bskyblock_world`.

La ligne devrait maintenant ressembler à ceci :
```properties
level-name=bskyblock_world
```

## bukkit.yml

Ouvre le fichier `bukkit.yml` : nous devons dire à Bukkit que le monde par défaut utilise un générateur personnalisé, **sinon il gâtera la génération du monde**. Remarque que si tu veux utiliser le nether ou la fin vanille, ne les liste pas dans ce fichier.

La section de configuration que nous ajoutons n'existe probablement pas déjà dans ton fichier `bukkit.yml`, tu dois donc la créer. Voir le [Wiki Bukkit](https://bukkit.fandom.com/wiki/Bukkit.yml) officiel pour plus de détails sur la section.

Ajoute la section suivante à ton fichier. Les noms listés **doivent** être les noms des mondes :
```yaml
worlds:
  bskyblock_world:
    generator: BentoBox
  bskyblock_world_nether:
    generator: BentoBox
  bskyblock_world_the_end:
    generator: BentoBox
```

Si tu vas utiliser le nether ou la fin vanille, ne les liste pas. Liste juste le surmondes. Par exemple :
```yaml
worlds:
  bskyblock_world:
    generator: BentoBox
```

### Paper 26.4 et plus { #paper-264-and-later }

Paper 26.4 ne lit plus les générateurs de monde dans `bukkit.yml`. Mets-les plutôt dans `config/paper-global.yml`, sous `world-generators` :

```yaml
world-generators:
  bskyblock_world:
    generator: BentoBox
  bskyblock_world_nether:
    generator: BentoBox
  bskyblock_world_the_end:
    generator: BentoBox
```

Comme plus haut, ne liste pas le nether ou l'end si tu veux la version vanilla.

!!! warning "Utilise Paper 26.4.1 build 79 ou plus récent"
    Les builds 26.4 antérieurs ignorent les générateurs de monde des plugins et créent du terrain vanilla, même avec les bons réglages. Voir les [notes de version de la 3.26.0](Release-Notes.md).
