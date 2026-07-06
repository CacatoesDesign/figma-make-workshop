---
name: killer-app-figma
description: >
  Skill spécialisé pour créer des composants Figma et des tokens pour le projet
  Killer APP (atelier Figma Make × Le Laptop). Déclenche ce skill pour TOUTES les
  tâches liées à : créer un composant, ajouter des variables/tokens, créer des
  variants, modifier un composant existant, créer un écran mobile, appliquer le
  design system. Utilise ce skill dès que l'utilisateur mentionne un composant,
  un token, une couleur, un espacement, un écran, ou demande de "créer" quelque
  chose dans Figma pour ce projet.
---

# 🎮 Killer APP — Design System

Skill pour le projet Killer APP × Le Laptop.
App mobile de jeu Killer pour séminaire d'entreprise.
Scope : parcours joueur — Login → Rôle → Home → Mission → Kill.

---

## Tokens essentiels

### Couleurs sémantiques
| Token | Usage |
|---|---|
| Background/Default | Fond app — #F8F8FC |
| Background/Surface | Cards, modals — #F0EFF8 |
| Background/Brand/Default | Boutons Primary, états actifs — #6B4FE6 |
| Background/Subtle | Fond désactivé — #F0EFF8 |
| Text/Primary | Texte principal — #141228 |
| Text/Secondary | Sous-titres, hints — #6E6B8A |
| Text/On-Brand | Texte sur fond violet — #FFFFFF |
| Text/Disabled | Texte désactivé — #C8C5DE |
| Border/Default | Bordures, séparateurs — #E2E0F0 |
| Border/Brand | État sélectionné — #6B4FE6 |

### Espacements
| Token | px |
|---|---|
| Space/4 | 8 |
| Space/5 | 12 |
| Space/6 | 16 |
| Space/7 | 20 |
| Space/8 | 24 |
| Space/9 | 32 |

### Radius
| Token | px |
|---|---|
| Radius/sm | 8 — inputs |
| Radius/md | 12 — cards |
| Radius/Full | 9999 — buttons |

---

## Text styles

| Style | Font | Size | LH |
|---|---|---|---|
| Display/MD | DM Sans Bold | 32 | 125% |
| Title/LG | DM Sans Bold | 24 | 130% |
| Title/MD | DM Sans SemiBold | 22 | 135% |
| Subtitle/MD | Inter SemiBold | 16 | 140% |
| Body/MD | Inter Regular | 16 | 160% |
| Label/MD | Inter Medium | 14 | 120% |
| Caption/MD | Inter Regular | 12 | 140% |

---

## ⚠️ Règle critique — ComponentSet

**TOUJOURS positionner les variants avant `combineAsVariants()`.**

```js
// ✅ CORRECT
const variants = [];
let x = 0, y = 0;
for (const variant of ['Primary', 'Secondary']) {
  for (const state of ['Default', 'Disabled']) {
    const comp = createVariant(variant, state);
    comp.x = x; comp.y = y;  // ← positionner AVANT
    x += 220;
    variants.push(comp);
  }
  y += 80; x = 0;
}
const set = figma.combineAsVariants(variants, figma.currentPage);

// ❌ INTERDIT — tous les variants à (0,0)
const set = figma.combineAsVariants(variants, figma.currentPage);
```

---

## Règles composants

- Auto-layout obligatoire · zéro position absolue
- Toujours binder les fills via `setBoundVariableForPaint()`
- Binder spacing : `setBoundVariable('paddingLeft', V('Space/6'))`
- Nommage variants : `"Variant=Primary, Size=LG, State=Default"`

### Helper à toujours inclure
```js
const varByName = {};
figma.variables.getLocalVariableCollections().forEach(c => {
  c.variableIds.forEach(id => {
    const v = figma.variables.getVariableById(id);
    varByName[v.name] = v;
  });
});
function V(name) { return varByName[name] || null; }
```

---

## Specs Button

| Size | paddingH | paddingV | Token H | Token V |
|---|---|---|---|---|
| LG | 32 | 16 | Space/9 | Space/6 |
| MD | 24 | 12 | Space/8 | Space/5 |
| SM | 16 | 8 | Space/6 | Space/4 |

| Variant + State | Background | Text | Border |
|---|---|---|---|
| Primary Default | Background/Brand/Default | Text/On-Brand | — |
| Primary Disabled | Background/Subtle | Text/Disabled | — |
| Secondary Default | — | Text/Brand | Border/Brand |
| Ghost Default | — | Text/Brand | — |

---

## Règles mobile

- Frame : 390×844px
- Padding écran : Space/6 = 16px
- Safe area top iOS : 44px
- Safe area bottom iOS : 34px
- Bottom Nav height : 60px
- Header height : 60px

---

## Écrans à générer (dans l'ordre)

1. **Login** — Code 4 chiffres · Bouton Primary · Lien récupération
2. **Choix de rôle** — 3 cards · Joueur / Arbitre / Spectateur · CTA bottom
3. **Home Joueur** — Zone Long Press masquée · Badge En vie · Bottom Nav
4. **Ma Mission** — Détail · Tags restrictions · 2 boutons
5. **Kill confirmé** — Célébration · Display text · CTA nouvelle mission

---

## Checklist avant génération

- [ ] Variables bindées — pas de hex hardcodés
- [ ] Auto-layout activé sur tous les frames
- [ ] Variants positionnés avant combineAsVariants
- [ ] Text styles assignés (Label/, Body/, Title/…)
- [ ] Safe areas respectées (44px top · 34px bottom)
