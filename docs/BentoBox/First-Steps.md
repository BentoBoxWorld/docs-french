# Tes 30 premières minutes avec BentoBox { #vos-premiers-30-minutes-avec-bentobox }

Tu as installé BentoBox et un complément de mode de jeu. Et maintenant ? Ce guide te guide à travers tout ce que tu dois vérifier et faire avant d'ouvrir ton serveur aux joueurs.

---

## Étape 1 — Vérifie que tout est chargé { #etape-1-confirmez-que-tout-a-charge }

Démarre ton serveur et cherche les messages d'erreur dans la console. Puis exécute :

```
/bentobox version
```

Tu devrais voir le numéro de version de BentoBox, suivi d'une liste de chaque complément chargé et de ses versions. Si ton complément de mode de jeu apparaît dans cette liste, BentoBox l'a trouvé et chargé correctement.

!!! warning "Si un complément manque de la liste"
    Vérifie que le fichier `.jar` est dans `plugins/BentoBox/addons/` et **pas** dans `plugins/`. Puis vérifie la console pour tous les messages d'erreur lors du démarrage. Les causes courantes sont les incompatibilités de versions ou une dépendance manquante.

---

## Étape 2 — Crée une île comme un joueur { #etape-2-testez-la-creation-dile-en-tant-que-joueur }

Rejoins ton serveur en tant que joueur régulier (utilise un compte alt ou demande à un ami) et exécute la commande de joueur principale du mode de jeu. Pour BSkyBlock :

```
/island
```

Une nouvelle île devrait être créée et tu devrais être téléporté. Si cela fonctionne, la configuration de base est correcte.

Essaie quelques choses à partir de l'île :

- Casse un bloc ✅ (devrait fonctionner — c'est ton île)
- Place un bloc ✅
- Vérifie les informations de ton île : `/island info`

---

## Étape 3 — Teste la protection { #etape-3-testez-la-protection }

Tiens-toi sur ton île et demande à un autre joueur (ou utilise un alt) de visiter. En tant que visiteur, il ne devrait **pas** être capable de :

- Casser des blocs
- Ouvrir des coffres
- Interagir avec la plupart des objets

Si les visiteurs peuvent casser des blocs, vérifiez les drapeaux de protection de l'île. Le propriétaire de l'île ouvre l'interface graphique des paramètres avec :
```
/island settings
```

Et en tant qu'administrateur, tu peux ouvrir les paramètres mondiaux avec :
```
/[admin_command] settings
```

---

## Étape 4 — Passe en revue les réglages clés { #etape-4-examinez-les-parametres-de-configuration-cle }

Avant l'arrivée des joueurs, ouvrez le `config.yml` du mode de jeu (trouvé dans `plugins/BentoBox/addons/[GameMode]/`) et examinez ces paramètres :

| Paramètre | Qu'est-ce qu'il contrôle | Recommandation |
|---|---|---|
| `distance-between-islands` | Espace entre les centres des îles | Définis ceci **avant** que toute île ne soit créée — cela ne peut pas être changé plus tard |
| `island-protection-range` | Rayon de protection par défaut | Devrait être inférieur à la moitié de la distance ci-dessus pour donner de l'espace à la croissance |
| `reset-limit` | Combien de fois les joueurs peuvent réinitialiser leur île | `-1` pour illimitée, ou un nombre comme `3` |
| `max-team-size` | Nombre maximum de joueurs par équipe d'île | `4` est le défaut ; augmente pour un jeu plus coopératif |

!!! warning "La distance d'île ne peut pas être changée plus tard"
    Une fois que toute île a été créée, changer `distance-between-islands` causera à BentoBox de refuser de démarrer. Choisis ta valeur et définis-la avant d'ouvrir aux joueurs. Le défaut (rayon 400 blocs = 800 blocs entre les centres) fonctionne bien pour la plupart des serveurs.

---

## Étape 5 — Configure les permissions { #etape-5-configurez-les-permissions }

BentoBox utilise le plugin de permissions de ton serveur (comme LuckPerms) pour contrôler ce que les joueurs peuvent faire. Les joueurs recevront généralement un ensemble de permissions par défaut, qui incluent :

```
[gamemode].island.create       # Créer une île
[gamemode].island.home         # Se téléporter à leur île
[gamemode].island.settings     # Ouvrir l'interface graphique des paramètres de l'île
[gamemode].island.team         # Utiliser les commandes d'équipe
```

Remplace `[gamemode]` par le préfixe du mode de jeu (par ex. `bskyblock`, `acidisland`, `oneblock`).

Pour voir la liste complète des permissions, exécutez :
```
/bentobox perms
```

---

## Étape 6 — Installe les add-ons recommandés { #etape-6-installez-les-complements-recommandes }

Un mode de jeu BentoBox nu fonctionne, mais les joueurs s'attendront à quelques extras. Envisage d'ajouter ceux-ci avant d'ouvrir :

- **Warps** — Les joueurs peuvent créer des panneaux warp sur leur île pour que d'autres puissent facilement les visiter
- **Level** — Calcule un score d'île et affiche un classement ; donne aux joueurs quelque chose vers lequel travailler
- **Challenges** — Donne aux joueurs des tâches et des récompenses ; améliore considérablement la rétention
- **InvSwitcher** — Essentiel si tu gères plus d'un mode de jeu ou as d'autres mondes ; garde les inventaires séparés

Télécharge les compléments à partir de [BentoBoxWorld](https://download.bentobox.world), mets le `.jar` dans `plugins/BentoBox/addons/`, et redémarre le serveur.

---

## Étape 7 — Personnalise ton île de départ (optionnel) { #etape-7-personnalisez-votre-ile-de-demarrage-optionnel }

L'île de démarrage par défaut est fonctionnelle mais générique. Pour donner à ton serveur une atmosphère unique, construis une île de démarrage personnalisée et enregistre-la en tant que Blueprint.

Résumé rapide :
1. Construis l'île que tu veux quelque part dans le monde
2. Utilise `/[admin_command] blueprint pos1` et `pos2` pour la sélectionner
3. Utilise `/[admin_command] blueprint copy` puis `save myisland`
4. Ouvre `/[admin_command] blueprint` pour gérer les bundles

Voir [Starter Islands (Blueprints)](Blueprints.md) pour la procédure complète.

---

## Étape 8 — Ouvre aux joueurs { #etape-8-ouvrez-aux-joueurs }

Tu es prêt. Quelques dernières choses à vérifier avant d'annoncer :

- [ ] Teste que les nouveaux joueurs peuvent créer une île sans erreurs - surtout si tu utilises d'autres plugins
- [ ] Confirme que la protection fonctionne (les visiteurs ne peuvent pas griffer)
- [ ] Confirme que le mode de jeu apparaît dans `/bentobox version`
- [ ] Lis la [FAQ](../FAQ.md) pour les pièges courants

---

## Obtenir de l'Aide

Si quelque chose ne fonctionne pas :

1. Exécute `/bentobox version` et copie la sortie
2. Vérifie la console pour les messages d'erreur
3. Cherche dans la [FAQ](../FAQ.md)
4. Demande sur le [Discord BentoBox](https://discord.bentobox.world) — inclus ta sortie `/bentobox version` et les erreurs de console
5. Signale les bogues à [github.com/BentoBoxWorld/BentoBox/issues](https://github.com/BentoBoxWorld/BentoBox/issues)
