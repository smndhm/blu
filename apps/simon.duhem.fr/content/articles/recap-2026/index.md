---
tags:
  - posts
  - side-project
title: Récap 2026
description: "Des cadrans pour ma Pebble, Music Bridge, un design system, Daron Crew dans tous les styles... Ce que j'ai fait cette année."
date: 2026-12-31
layout: 'layouts/post.njk'
ogImage: og.png
ogImageAlt: "Récap 2026. Une mosaïque en biais des projets de l'année, sur fond jaune."
---

En 2026, j'ai fait des cadrans de montre, des extensions, un design system, Daron Crew dans tous les styles, et même une maison qui m'envoie des notifications.

Certains de ces projets traînaient depuis des années. Voici le récap.

## La Coupe du monde au poignet

J'aime beaucoup le logo de la Coupe du monde, et particulièrement son 26. Je me suis dit qu'on pourrait faire une police avec ces chiffres, et la mettre sur une montre. Comme j'avais déjà fait [LSLT](/articles/lslt-pebble-watchface/), je savais par où commencer.

![Trois montres Pebble affichent 20:26 en gros chiffres arrondis qui se chevauchent : en noir et blanc, aux couleurs du Mexique et aux couleurs de la France.](./1.png)

Les chiffres se chevauchent, et la partie commune change de couleur. Il y a un thème pour chacune des 48 équipes, et le cadran propose la vôtre à la première installation.

Il est disponible [sur le store Pebble](https://apps.repebble.com/world-cup-2026_6a27b31deb57ea0009836d8c).

### Claude Fails

Pour faire la montre Coupe du monde, il y a eu quelques ratés, et celui-ci en fait partie. Les chiffres n'étaient pas tout à fait les bons, et la technique utilisée pour les dessiner a vite montré ses limites.

![Trois montres Pebble affichent 18:36, 23:59 et 05:47 en gros chiffres, blancs sur la première, de quatre couleurs sur les autres.](./2.png)

Mais je trouvais le résultat intéressant. Alors je l'ai gardé, et il a son propre cadran : [Claude Fails](https://apps.repebble.com/claude-fails_6a2a58c32a809d000935dd97).

## Quand ouvrir les fenêtres

Pendant la canicule, je voulais savoir quand ouvrir les fenêtres pour rafraîchir la maison, et quand les fermer pour éviter qu'elle chauffe. J'ai donc fait un blueprint Home Assistant qui compare les températures dedans et dehors, et m'envoie une notification dans les deux cas.

Je lui ai ensuite ajouté son équivalent pour l'hiver, qui me dit quand allumer la cheminée avant que la maison ne refroidisse.

Les deux sont [sur GitHub](https://github.com/smndhm/ha-blueprint).

## Les playlists qui se rangent seules

J'ai depuis longtemps des scripts qui s'occupent de mes playlists Deezer : garder mes derniers coups de cœur pour la voiture, récupérer les nouveautés de mes artistes, retirer les doublons.

Je les ai entièrement revus. Ils tournent maintenant [avec GitHub Actions](https://github.com/smndhm/dzr-cron) plutôt qu'avec un cron sur un serveur, et ça ne me coûte plus rien.

## Music Bridge

C'est le projet de l'année. Commencée fin 2022, Music Bridge ouvre n'importe quel lien de musique sur votre plateforme : un lien Spotify, par exemple, s'ouvre sur Deezer.

J'en ai fait [un article](/articles/music-bridge/), et [Korben en a parlé](https://korben.info/music-bridge-extension-liens-musique.html). Yay !

## Un site refait, et un design system

J'ai aussi refait ce site. Et je voulais de la cohérence entre mes différents projets : le site, les extensions, les réglages de mes cadrans. J'ai donc monté mon propre design system, [@dume/ds](https://github.com/smndhm/blu/tree/main/packages/ds). Ça rejoint ce que je fais au quotidien dans mon travail.

![Des captures en biais : l'accueil et les articles de ce site, les options de Music Bridge et la palette de couleurs de LSLT.](./3.png)

Il n'est pas complet, et c'est normal : j'ajoute ce qu'il faut quand le besoin apparaît, pas avant. Et avant d'ajouter quoi que ce soit, je regarde si un élément HTML natif ne fait pas déjà le travail.

Quant aux titres, ils sont en [Bricolage Grotesque](https://fonts.google.com/specimen/Bricolage+Grotesque). J'adore cette fonte.

## Daron Crew dans tous ses états

Rien d'utile ici, juste pour le plaisir. J'ai décliné Daron Crew dans plein de styles : cristal, néon, Posca, vitrail, miroir, jeu vidéo des années 90, ballons...

![Dix versions de « Daron Crew » : cristal, trait, Miami, Posca, néon, chocolat, ballons, vitrail, miroir et jeu vidéo des années 90.](./4.png)

Tout part du même fichier SVG. Un script Python le donne à Blender, qui met les lettres en volume. La forme de départ est toujours la même : ce qui change, c'est la matière, la lumière et le décor.

Ensuite, chaque style a sa technique. Pour le néon, chaque arête des lettres devient un tube lumineux. Pour les ballons, les lettres gonflent à partir de leur contour, jusqu'à se presser les unes contre les autres. Et pour le miroir, il faut surtout choisir ce qu'on met derrière la caméra, puisque c'est ce qu'il reflète.

La suite est sur [le compte Instagram du Daron Crew](https://www.instagram.com/daroncrew/).

## Un article dans 24 jours de web

C'est la deuxième année que j'y participe. Cette fois, je réponds à une question que personne ne se pose : [quand faut-il utiliser `aria-hidden="false"` ?](/articles/aria-hidden-false/)

Spoiler : jamais.

## LSLT, bientôt sur Wear OS

LSLT, le cadran dont je parlais ici il y a un an, tourne désormais sur la Pebble Round 2. La version Wear OS arrive.

![Trois montres rondes affichent 00:00, 12:34 et 23:59, avec des chiffres de plus en plus épais.](./5.png)

Voilà pour 2026. Maintenant, je vais pouvoir passer un peu de temps sur GTA 6.
