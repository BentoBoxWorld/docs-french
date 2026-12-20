# Tutoriel Vidéo

[![Vignette vidéo](https://i.ytimg.com/vi/01MagYDuOCk/hqdefault.jpg?sqp=-oaymwEjCPYBEIoBSFryq4qpAxUIARUAAAAAGAElAADIQj0AgKJDeAE=&rs=AOn4CLCzVNO0ObSEMOOpYtUEtv4LjsMhBA)](https://www.youtube.com/watch?v=01MagYDuOCk)

# Introduction

BentoBox est un plugin puissant mais spécifique à installer et exécuter sur ton serveur. Nous chez BentoBoxWorld avons discuté longuement de la méthode d'installation la plus conviviale qui correspondrait le mieux aux fonctionnalités déterminantes de BentoBox.

Comparé à la plupart des plugins Paper, l'installation de BentoBox prendra un peu plus de temps qu'une simple glisser-déposer dans le dossier plugins de ton serveur ; mais les innombrables possibilités qu'elle t'apportera en valent la peine.

Commençons !

***

# Télécharge BentoBox { #telechargez-bentobox }

Tu peux télécharger BentoBox **gratuitement** sur différents sites Web. Les versions officielles peuvent être trouvées sur [download.bentobox.world](https://download.bentobox.world), sur [Hangar](https://hangar.papermc.io/BentoboxWorld/) ou dans l'[onglet GitHub `Releases`](https://github.com/BentoBoxWorld/bentobox/releases). Les builds de développement **non testés** peuvent être téléchargés depuis [Jenkins](https://ci.codemc.io/job/BentoBoxWorld/job/BentoBox/).

# Configure BentoBox { #configurez-bentobox }

Une fois que tu as téléchargé BentoBox, tu dois le mettre dans le dossier `plugins` de ton serveur. Contrairement à ASkyBlock, il n'y a pas de dépendances requises : BentoBox se connectera automatiquement aux plugins qu'il trouve (comme Vault, PlaceholderAPI, Multiverse-Core, ...) pour étendre sa capacité.

Démarre ton serveur et attends que tous les plugins soient complètement activés. Si tu te connectes à ton serveur, tu remarqueras que BentoBox ne fait rien de spécial. En fait, **BentoBox ne fait rien par lui-même** : il a besoin que tu ajoutes des [Compléments](Addons.md) pour qu'il puisse « apprendre » à gérer par ex. le mode de jeu Skyblock.

Maintenant, éteins ton serveur. Tu peux jeter un coup d'œil au fichier `config.yml` BentoBox.

# Installer les Compléments

Les [Compléments](Addons.md) sont ce qui rend BentoBox spécial. Cependant, remarque bien que ceux-ci ne sont **pas des plugins** : ils **ne lanceront pas** si tu les mets juste dans le dossier `plugins`.

Premièrement, tu dois télécharger les Compléments que tu veux ajouter à ton serveur. Les officiels peuvent être trouvés dans la [liste des dépôts BentoBoxWorld](https://github.com/BentoBoxWorld) et peuvent être téléchargés à partir de leur onglet `Releases` (ou depuis [Jenkins](https://ci.codemc.io/job/BentoBoxWorld/) pour les **non testés** builds de développement). Nous allons configurer un site web à un certain point pour te rendre plus facile de les télécharger plus tard.

Une fois que tu as téléchargé tout ce dont tu as besoin, il te suffit de les mettre tous dans le dossier `plugins\BentoBox\addons`, de démarrer ton serveur pour que les fichiers de configuration et les dossiers se créent, et enfin de l'éteindre à nouveau pour pouvoir éditer tout ce dont tu as besoin sans causer de dégâts à ton serveur.

Note bien que les Compléments peuvent parfois être incompatibles avec la version de BentoBox que tu utilises. Les Compléments Officiels seront **toujours** fournis avec une déclaration claire des versions qu'ils supportent. Cependant, remarque bien qu'ils supportent souvent les versions plus récentes sans avoir besoin d'être mis à jour.

# Conclusion

Tu devrais être bon d'aller !
Nous sommes heureux que tu utilises notre plugin, et nous espérons que tu l'appréciera autant que nous apprécions l'améliorer.
