---
name: killer-app-shaders
description: >
  Guide les participants pour appliquer des effets et shaders dans Figma Design
  sur les écrans de l'app Killer — en particulier l'écran de Kill. Déclenche ce
  skill quand l'utilisateur parle d'effets visuels, de shaders, de filtres, de
  post-production graphique, ou veut donner du style à un écran. Les shaders
  s'appliquent à la main dans Figma Design, pas via génération.
---

# ✨ Killer APP — Shaders & Effets

Une fois les écrans générés dans Make et importés dans Figma Design,
c'est le moment de travailler le visuel avec les effets et shaders de Figma.

**Documentation officielle des shaders Figma → https://shaders.figma.com/**

Ce skill donne des pistes génériques. Pour la liste complète des effets,
leurs paramètres et des exemples, se référer toujours à la doc ci-dessus.

---

## Principe

Les shaders et effets Figma fonctionnent comme des **filtres non-destructifs** :
on les applique sur une frame, une forme ou une image, et on règle leurs
paramètres en direct. Ils s'empilent dans le panneau Effects.

L'approche : d'abord poser un écran propre, **ensuite** ajouter les effets
comme couche de finition. On ne génère pas les shaders — on les travaille à la main.

---

## Où les appliquer dans l'app Killer

L'écran le plus intéressant à traiter est le **Kill confirmé** :
c'est le moment de célébration, celui qui gagne le plus à être spectaculaire.

Pistes d'usage (à explorer selon les effets disponibles dans Figma) :
- Un effet de distorsion ou de flou dynamique sur le fond au moment du kill
- Une aberration chromatique pour un côté glitch / intense
- Un effet de grain ou de dither pour une ambiance rétro / mystérieuse
- Un dégradé animé ou un effet de lumière pour la célébration

Autres écrans où un effet léger peut renforcer l'ambiance :
- **Home** — un flou ou une texture subtile derrière la zone de mission masquée
- **Login** — un fond travaillé pour poser le ton mystérieux dès l'entrée

---

## Bonnes pratiques

- **Lisibilité d'abord** : un effet ne doit jamais rendre le texte illisible.
  Garder les zones de contenu nettes, appliquer les effets sur les fonds.
- **Non-destructif** : garder une copie de l'écran sans effet, pour pouvoir revenir.
- **Sobriété** : un ou deux effets bien choisis valent mieux qu'une accumulation.
- **Cohérence** : le même parti pris d'effet sur tous les écrans donne une identité.

---

## Workflow recommandé

1. Générer les écrans dans Make
2. Importer / recréer dans Figma Design
3. Dupliquer l'écran de Kill (garder une version "propre")
4. Appliquer les shaders sur la version de travail
5. Régler les paramètres en direct
6. Comparer avec la version propre, ajuster

Pour découvrir tous les effets disponibles et leurs réglages :
**https://shaders.figma.com/**
