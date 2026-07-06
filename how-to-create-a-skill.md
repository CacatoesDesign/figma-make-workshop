---
name: how-to-create-a-skill
description: >
  Apprend à créer une skill Make personnalisée. Déclenche ce skill quand
  l'utilisateur veut créer sa propre skill, comprendre comment les skills
  fonctionnent, ou packager un workflow répétable en commande slash.
---

# 🛠️ Comment créer une skill Make

Une skill, c'est un simple fichier Markdown qui enseigne à Make
comment effectuer une tâche répétable. Une fois créée, tu l'appelles
avec `/nom-de-ta-skill` dans le chat.

---

## Structure minimale

```markdown
---
name: nom-de-ta-skill
description: >
  Décris ICI quand Make doit utiliser cette skill — sois précis.
  Make lit cette description pour décider si la skill est pertinente.
---

# Titre de ta skill

Contexte : ce que fait cette skill et dans quel projet.

## Quand l'utiliser
- Cas 1 où déclencher la skill
- Cas 2 où déclencher la skill

## Étapes
1. Première chose à faire
2. Deuxième chose

## Règles importantes
- Règle 1 que Make doit toujours respecter
```

---

## Les 3 parties essentielles

**1. Le frontmatter YAML (entre les ---)**
Carte d'identité de la skill.
- `name` → nom de la commande slash (sans espaces, avec tirets)
- `description` → **la partie la plus importante** : Make la lit pour décider
  si la skill s'applique. Sois précis sur les déclencheurs.

**2. Le titre et le contexte**
Un `#` suivi d'une phrase qui cadre le projet et l'objectif.

**3. Les instructions**
Markdown classique : listes, tableaux, blocs de code. Make suit les étapes
dans l'ordre — sois séquentiel et concret.

---

## Bonnes pratiques

**Description** — écris-la comme si tu expliquais QUAND utiliser la skill,
pas CE QU'ELLE FAIT.

```
✅ "Utilise ce skill quand l'utilisateur veut créer un composant
   avec des variantes ou modifier les tokens de couleur du projet."

❌ "Ce skill gère les composants et les tokens."
```

**Instructions** — préfère listes et tableaux aux paragraphes.
**Longueur** — 1 à 2 pages. Si c'est plus long, découpe en plusieurs skills.
**Tester** — après import, tape `/nom-de-ta-skill` et une demande simple.
Si Make hésite, c'est souvent la `description` qui manque de précision.

---

## Importer dans Make

1. Sauvegarder le fichier en `.md`
2. Make → boîte de prompt → Skills → Create skill
3. Import from computer → sélectionner le fichier
4. Vérifier nom et description → Create
5. Appeler avec `/nom-de-ta-skill`

---

## Limite Make à connaître

Make accepte uniquement un **fichier `.md` unique**.
Pas de dossiers, pas de `references/`, pas de scripts.
Tout doit tenir dans un seul fichier Markdown.
