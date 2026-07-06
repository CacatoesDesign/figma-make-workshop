---
name: killer-app-vibes
description: >
  Skill de direction artistique pour le projet Killer APP (atelier Figma Make ×
  Le Laptop). Déclenche ce skill pour TOUTE tâche liée à : générer une image
  d'ambiance, créer une direction artistique, extraire une palette depuis une
  image, personnaliser les tokens de couleur, définir un style visuel, prompter
  une illustration ou un visuel de fond. Utilise ce skill dès que l'utilisateur
  parle d'ambiance, de style, de DA, de couleurs, d'image, de visuel, de fond,
  de thème, ou veut donner sa propre patte au design.
---

# 🎨 Killer APP — Direction Artistique & Vibes

Skill pour générer des images d'ambiance, extraire une palette personnelle
et l'injecter dans le design system du projet Killer APP.

**Contexte** : app mobile de jeu Killer · séminaire d'entreprise
**Mood de base** : mystérieux · nocturne · tension ludique · pas gore

---

## Étape 1 — Générer l'image d'ambiance

Prompt de base à personnaliser (Figma AI) :

```
Dark, moody atmosphere for a corporate party game app.
Mysterious and playful, not scary. Abstract geometric shapes,
deep purples and midnight blues, subtle neon accents.
Mobile app hero image, portrait format 9:16.
Style: [choisir ci-dessous]
```

### Styles disponibles — chacun choisit le sien

| Style | Ajout au prompt |
|---|---|
| Illustration flat | `flat vector illustration, bold shapes, limited palette` |
| Photo-réaliste | `cinematic photography, dramatic lighting, shallow depth of field` |
| Brutaliste | `brutalist design, raw typography, high contrast, one accent color` |
| Aquarelle | `watercolor texture, soft edges, ink outlines, artistic` |
| 3D abstrait | `3D render, abstract shapes, glass morphism, iridescent surfaces` |
| Rétro 80s | `retro 80s neon, synthwave, grid perspective, vaporwave` |

---

## Étape 2 — Extraire la palette

Identifier 4 couleurs maximum depuis l'image générée :

```
1. Couleur dominante   → remplacera Purple/500 (Primary)
2. Couleur d'accent    → remplacera Purple/300 (Primary Light)
3. Fond sombre         → remplacera Neutral/900
4. Fond clair          → garder Neutral/50 ou adapter
```

Demander à Make :
```
Analyse cette image et extrait les 4 couleurs principales en HEX :
couleur dominante (CTAs), couleur d'accent (highlights),
fond sombre, suggestion de couleur de texte sur fond sombre.
```

---

## Étape 3 — Injecter dans les tokens

Dans Figma → Variables > Color Primitives, remplacer :

| Token | Valeur défaut | → Ta valeur |
|---|---|---|
| Purple/500 | #6B4FE6 | ta couleur dominante |
| Purple/400 | #9B82FA | ta couleur d'accent |
| Purple/600 | #5A3DD1 | version plus sombre |
| Purple/50 | #F3F0FF | version très claire |

Tous les composants liés à `Background/Brand/Default` (alias de Purple/500)
se mettent à jour automatiquement.

---

## Étape 4 — Intégrer dans le Home screen

```
Intègre cette image comme fond du Home screen.
Zone supérieure (40% de l'écran), gradient vers Background/Default en bas.
La zone Long Press reste sur fond Surface, flottante sur l'image.
```

### Règles d'intégration
- Image toujours en haut, jamais en fond plein écran (lisibilité)
- Gradient de sortie : image → Background/Default sur 80px minimum
- Texte sur image : Text/On-Brand avec overlay sombre si besoin
- Pas d'image derrière la Bottom Nav

---

## Prompts bonus — assets

### Carte de rôle (révélée au long press)
```
Minimalist playing card showing the "Killer" role.
Dark background, single iconic symbol, no text. Elegant. Square format.
Style cohérent avec : [style choisi étape 1]
```

### Background Kill confirmé
```
Celebration visual for a successful game kill.
Confetti, dramatic lighting, victory mood. Not violent — playful. 9:16.
Style cohérent avec : [style choisi étape 1]
```
→ Écran idéal pour ensuite appliquer des shaders (voir killer-app-shaders).

---

## Checklist

- [ ] Image d'ambiance générée et placée dans Figma
- [ ] 4 couleurs extraites et notées
- [ ] Tokens Purple/500 et Purple/400 mis à jour
- [ ] Bouton Primary a bien changé de couleur
- [ ] Frame Home nommée correctement pour Make
