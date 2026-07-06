# 🎮 Killer APP — Atelier Figma Make × Le Laptop

Kit complet pour l'atelier **Figma Make** présenté au Laptop.
Construire une app de jeu Killer pour séminaire d'entreprise, en partant d'une base structurée et de bonnes pratiques.

---

## 📎 Fichiers Figma

| Fichier | Lien |
|---|---|
| 🗺️ FigJam (brief · flows · specs) | À compléter par le formateur |
| 🎨 Figma Design (création) | À compléter par le formateur |

---

## ⚡ Démarrage dans Make

Charger dans cet ordre avant de prompter :

**① Charger `Guidelines.md`**
Dans Make → icône fichier → importer `Guidelines.md`

**② Importer les skills**
Make → boîte de prompt → Skills → Import from computer

| Skill | Fichier | Commande |
|---|---|---|
| Design system | `killer-app-figma.md` | `/killer-app-figma` |
| Direction artistique | `killer-app-vibes.md` | `/killer-app-vibes` |
| Effets & shaders | `killer-app-shaders.md` | `/killer-app-shaders` |
| Bonus : créer ses skills | `how-to-create-a-skill.md` | `/how-to-create-a-skill` |

**③ Premier prompt**

```
Using the Guidelines.md loaded in this project, generate
all 5 screens of the Killer APP player journey.

Mobile frames 390×844px each. French copy throughout.
Dark, mysterious and playful mood — not corporate, not scary.
No hardcoded hex values.

Generate all screens in one pass. I will iterate after.
```

---

## 🗺️ Déroulé de l'atelier

**Amont — comprendre & cadrer**
- Histoire & brief du projet
- How Might We + tri des problématiques avec l'agent FigJam
- User flows générés à partir du How Might We

**Création — générer & travailler le visuel**
- Génération des écrans (Guidelines + skills + Make)
- Première base sur Figma Board → import dans Figma Design
- Travail des shaders & effets visuels → voir https://shaders.figma.com/
- Allers-retours Board ↔ Design
- Restitution & bonnes pratiques

---

## 📋 Contexte — Brief

> Vous êtes mandatés pour créer l'app d'un séminaire d'entreprise.
> Les collaborateurs jouent à un Killer pendant l'événement.

**Déjà en place (hors scope) :**
- Solution vendue aux entreprises · le pôle RH du client gère l'événement et les invitations
- Joueurs pré-qualifiés via une invitation-défi (mystérieuse, on accepte ou non)
- Ceux qui ne veulent pas jouer ne sont pas inscrits · on peut leur proposer un rôle d'arbitre
- Ratio arbitres/joueurs calculé automatiquement par la solution (par paliers), ajustable par le RH
- Restrictions personnelles prises en compte en amont → pas de mauvaise surprise en jeu

**Votre mission : l'app joueur**
`Login → Choix de rôle → Home → Ma Mission → Kill confirmé`

**Rôles & états :**
- **Joueur** — reçoit ses missions, valide ses kills, suit son statut
- **Arbitre** — confirme les kills contestés, gère les litiges
- **Joueur éliminé** — sorti du jeu, peut devenir arbitre s'il le souhaite

---

## 💡 Ce que vous apprendrez

- Préparer le terrain avant de vibe-coder
- Structurer le contexte pour l'IA (Guidelines + skills)
- Itérer intelligemment — re-prompter plutôt que retoucher
- Utiliser Make comme outil d'exploration, Figma pour finir et travailler le visuel

---

*Atelier par Romain DAO — Cacatoès Design Studio × Le Laptop*
