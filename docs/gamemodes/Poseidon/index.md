# Poseidon

Créé et maintenu par [tastybento](https://github.com/tastybento).

**Poseidon** est une expérience de survie immersive sous-marine pour Minecraft. Échoué après un naufrage mystérieux, tu te réveilles avec l'étrange capacité de respirer sous l'eau — mais il y a une prise. Comme un requin, tu dois continuer à te déplacer pour survivre.

Bienvenue dans un monde où l'océan est à la fois ton sanctuaire et ta plus grande menace. Des ruines des profondeurs aux villes de corail fluorescent, Poseidon te met au défi de survivre, construire et explorer dans un royaume où la mer est ta seule constante — jusqu'à ce que tu oses mettre un pied sur la terre redoutée et brûlante au-dessus.

## 🐚 Fonctionnalités

- 🧭 **Survie réimaginée** : Continue à te déplacer pour rester en vie. L'immobilité invite le danger.
- 🏰 **Construction du royaume sous-marin** : Construis des châteaux couverts de corail et des villes aquatiques dans les profondeurs.
- ⚔️ **Rencontres défiant** : Affronte les noyés impitoyables, les monstres marins et les secrets enfouis.
- 🌋 **Le Nether rempli d'eau** : Découvre une version immergée de l'enfer.
- 📖 **Défis inspirés par une histoire** : Complète des quêtes multi-niveaux et débloque des livres mystérieux qui élargissent l'univers de Poseidon.
- 🏝️ **Royaumes de démarrage personnalisés** : Choisis ton début — épave simple, petit monument, ou un grand domaine couvert de corail.

## 🔧 Instructions de configuration

> Recommandé : Installer aux côtés de l'[addon BentoBox Challenges](https://github.com/BentoBoxWorld/Challenges) pour la pleine fonctionnalité de Poseidon.

1. **Télécharge et installe l'addon Poseidon.**
2. **Place-le dans ton dossier `/plugins/BentoBox/addons/`.**
3. **Démarre ton serveur** – les nouveaux mondes pour Poseidon seront générés automatiquement.
4. **Laisse la pré-génération s'exécuter.** Elle ne fonctionne que lorsqu'aucun joueur n'est en ligne. Plus de chunks sont pré-générés, meilleure est la performance.
5. **Connecte-toi et configure les défis** :
    - Utilise `/padmin challenges`
    - Clique sur l'icône 🕸️ web pour télécharger les **Défis Poseidon**
6. **Choisis un royaume de démarrage** :
    - Épave avec corail
    - Épave avec un petit monument
    - Épave avec les petits et grands monuments
    - Personnalise les royaumes en utilisant `/padmin bp`
7. **(Optionnel)** Modifie `config.yml` ou utilise l'interface graphique des paramètres admin.
    - Les modifications majeures peuvent nécessiter la suppression de la base de données et la réinitialisation des mondes.

## ⚠️ Notes

- Le monde du End est actuellement **sous-développé**.
- Des ralentissements peuvent survenir si les royaumes ne sont pas pré-générés. Attends la fin de la pré-génération avant d'inviter des joueurs.

## ✅ Compatibilité

| Fonctionnalité          | Prise en charge                    |
|---------------------|------------------------------------|
| Version Minecraft   | ✅ 1.21.5 – 26.4 (incompatible avec les versions antérieures) |
| Version BentoBox    | ✅ 3.2.3 ou ultérieure              |
| Version Java        | ✅ Java 21 (Minecraft 26.x demande Java 25) |

## Commande joueur

La commande joueur par défaut est `/poseidon` ou `/po` pour faire court.

## Config.yml

Le fichier config.yml est similaire à d'autres modes de jeu en ce sens qu'il y a une section spécialement pour les paramètres de Poseidon, et d'autres paramètres génériques du monde et de l'île. Dans Poseidon, les îles sont appelées royaumes. Les paramètres Poseidon uniques sont :

```
poseidon:
  air-effect:
    # Le temps qu'un joueur peut passer hors de l'eau sans souffrir en secondes.
    grace-period: 3
    # Dégâts par seconde d'être dans l'air.
    damage: 2
    # Le temps que boire de l'eau préviendra les dégâts de l'air en secondes. Boire de l'eau est le même que boire une potion de respiration aquatique.
    water-effect-time: 30
  # Probabilité que les mobs d'eau ignoreront les enfants de Poseidon. En pourcentage.
  # Facilite le jeu.
  water-mob-ignore: 50
```

## Permissions

Les permissions peuvent être trouvées [ici](Permissions).

## Commandes

Les commandes peuvent être trouvées [ici](Commands).

## Placeholders

Les placeholders peuvent être trouvés [ici](Placeholders).

## Journal des modifications

??? note "Nouveautés dans v1.1.2"
    **Publié :** 12 décembre 2026

    Compatibilité : BentoBox API 3.2.3+ · Minecraft 1.21.5 – 26.4 · Java 21 (Minecraft 26.x demande Java 25). Sur Paper 26.4, lis d'abord l'[avertissement sur la génération des mondes](../../BentoBox/Release-Notes.md).

    - 🏠 **Les joueurs peuvent gérer leurs maisons.** `/po homes`, `/po renamehome` et `/po deletehome` ne marchaient que pour les opérateurs. Leurs permissions (`poseidon.island.homes`, `.renamehome` et `.deletehome`) sont maintenant accordées à tout le monde par défaut. Pour les réserver aux opérateurs, refuse-les dans ton plugin de permissions.
    - Les commentaires de `config.yml` précisent maintenant quels réglages `deaths` influent sur le niveau des royaumes avec Level 2.29.0 et plus. Aucun réglage n'a changé.
    - Maintenant publié sur CurseForge et Hangar en plus de Modrinth.
    - `plugin.yml` dépend maintenant de BentoBox : Paper affiche un message clair si BentoBox est absent, et BentoBox peut déplacer le jar dans le dossier des add-ons s'il a été mis dans `plugins/` par erreur.

    [Release v1.1.2](https://github.com/BentoBoxWorld/poseidon/releases/tag/1.1.2)

??? note "Nouveautés dans v1.1.1"
    **Publié :** 28 juin 2026

    Version de correction de bugs — remplaçable direct, pas de modification de configuration ou de locale.

    - 🔺 🐛 **Plantage du serveur corrigé pendant la création du monde sur difficulté Paisible (Paper 26.2).** Le générateur Nether essayait de faire apparaître des monstres (Noyé / Gardien / Gardien Aîné), ce qui n'est pas autorisé sur Paisible et causait un plantage du système de chunk. Les apparitions de monstres sont maintenant ignorées sur Paisible et gardées de façon défensive pour que la génération du monde ne puisse jamais planter.

    [Release v1.1.1](https://github.com/BentoBoxWorld/poseidon/releases/tag/1.1.1)

## Traductions

{{ translations("Poseidon") }}
