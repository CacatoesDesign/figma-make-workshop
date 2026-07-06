# Killer APP — Guidelines

## Product context

Mobile app for a corporate team-building Killer game.
Employees play during a company event.
Mood: mysterious, playful, light tension. Never violent or scary.

## What already exists (out of scope)

- Solution sold to companies · the client's HR team manages the event and invitations
- Players pre-qualified via a mysterious challenge-invitation (accept or not)
- People who don't want to play are not registered · they may be offered a referee role
- Referee/player ratio computed automatically by the solution (tiered by player count), adjustable by HR
- Player restrictions handled upstream → no bad surprise during play

## Users & states

**Player** — receives missions, validates kills, tracks status
**Referee** — confirms contested kills, handles disputes
**Spectator** — follows the game without playing
**Eliminated player** — out of the game, may become a referee if they wish

## Scope — Player journey

```
Login → Role selection → Home → My Mission → Kill confirmed
```

## Screen specs

### 01 · Login
- Status bar top
- Title "Bienvenue 👋" (Display/MD — DM Sans Bold 32px)
- Subtitle "Entre ton code reçu par mail" (Body/MD — Inter Regular 16px)
- 4 separate single-digit input fields for the access code
- Primary button full-width "Se connecter"
- Text link centered "J'ai perdu mon code"
- No account creation — code received by email only

### 02 · Role selection
- Status bar top
- Title "Quel rôle veux-tu jouer ?" (Title/LG)
- 3 selectable cards stacked: Joueur / Arbitre / Spectateur
- Each card: icon + role name + short description
- Tap = selected state (Border/Brand highlight)
- Primary button bottom "Choisir un rôle" — disabled until selection
- No bottom nav

### 03 · Home (Player)
- Status bar + Header "Killer APP" centered
- Badge "En vie 🟢" top right
- Central Long Press zone — mission always hidden by default
  - Idle: blurred/overlaid card, label "Maintiens pour révéler ta mission"
  - Hold: mission text revealed
  - Release: hidden again
- Bottom nav: Missions (active) · Joueurs · Profil

### 04 · My Mission
- Status bar + Header "Ma Mission" + back arrow
- Mission title (Title/MD)
- Mission description (Body/MD)
- Restriction tags as chips (no_alcool, no_contact, durée_courte…)
- Primary button full-width "J'ai accompli ma mission"
- Secondary button "Appeler l'arbitre" — always visible
- Bottom nav: Missions (active) · Joueurs · Profil

### 05 · Kill confirmed
- Status bar + Header "Kill confirmé" + back arrow
- Success icon large centered
- Display text "Kill validé !" (Display/MD)
- Target name subtitle (Body/MD — Text/Secondary)
- Primary button "Voir ma nouvelle mission"
- Celebratory mood — good screen to apply shaders/effects
- Bottom nav: Missions (active) · Joueurs · Profil

## UX rules

- Mission is ALWAYS hidden by default — long press to reveal, release to hide
- Player restrictions are pre-filtered — no bad missions ever assigned
- If kill contested → "Appeler l'arbitre" button on My Mission screen
- Login = 4-digit code only, no password, no sign-up flow
- Bottom nav: only on screens 03, 04, 05
- An eliminated player may switch to a referee role

## Design system

**Primary color**: Purple #6B4FE6 → token Background/Brand/Default
**Fonts**: Inter (body, label, caption) · DM Sans (display, title)
**Radius**: Full=9999 (buttons) · md=12px (cards) · sm=8px (inputs)
**Spacing**: Space/4=8px · Space/5=12px · Space/6=16px · Space/8=24px · Space/9=32px

### Key semantic tokens
| Token | Usage |
|---|---|
| Background/Default | App background |
| Background/Surface | Cards, modals |
| Background/Brand/Default | Primary buttons, active states |
| Text/Primary | Main content |
| Text/Secondary | Subtitles, hints |
| Text/On-Brand | Text on purple |
| Border/Default | Input borders, separators |
| Border/Brand | Selected state borders |

### Text styles
| Style | Font | Size |
|---|---|---|
| Display/MD | DM Sans Bold | 32px |
| Title/LG | DM Sans Bold | 24px |
| Title/MD | DM Sans SemiBold | 22px |
| Subtitle/MD | Inter SemiBold | 16px |
| Body/MD | Inter Regular | 16px |
| Label/MD | Inter Medium | 14px |
| Caption/MD | Inter Regular | 12px |

## Component rules

- All frames use auto-layout — zero absolute positioning
- Always bind colors to semantic tokens, never hardcode hex values
- Button height: LG=52px · MD=48px · SM=40px · radius=9999
- Input height: 56px · radius=12px · padding=16px
- Cards: radius=12px · padding=16px · background=Background/Surface
- Safe area top: 44px · Safe area bottom: 34px
- Mobile frame: 390×844px

## Tone & copy

- French language throughout
- Friendly, slightly mysterious — like a spy game, not a thriller
- Short labels, clear CTAs
- Emoji used sparingly for personality (👋 🟢 ✅)
