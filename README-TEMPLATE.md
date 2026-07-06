# Template — Site vitrine coach sportif

Site one-page premium pour coach sportif (noir encre + accent bleu glacier), 100 % HTML/CSS/JS vanilla — **aucune dépendance, aucun build**. Comprend : hero avec intro vidéo, à-propos, 8 expertises, stats, avant/après avec slider, calculateur IMC, calculateur de calories (Mifflin-St Jeor), méthode en 5 étapes, avis clients, FAQ, page questionnaire de candidature avec calendrier de réservation de call (envoi e-mail via FormSubmit, gratuit).

## Personnalisation — checklist complète

Cherche-remplace dans `index.html`, `questionnaire.html` et `js/main.js` :

| Placeholder | Remplacer par |
|---|---|
| `[NOM DU COACHING]` | Nom de la marque (ex. « FitPro Coaching ») |
| `[MARQUE]` | Nom court de la marque (ex. « FITPRO ») |
| `[PRÉNOM]` | Prénom du coach |
| `[PRÉNOM CLIENT]` | Prénom de la personne sur les photos avant/après |
| `[FÉDÉRATION]` | Fédération / certification du coach (ou reformuler la phrase) |
| `TON_HANDLE` | Handle Instagram (liens + textes) |
| `TON-EMAIL@exemple.com` | E-mail réel (2 fichiers : contact + `CONFIG.email` du questionnaire) |
| `+33600000000` et `06 XX XX XX XX` | Téléphone réel |
| `https://TON-DOMAINE.fr/` | Domaine de production (balises SEO) |

## Fichiers à remplacer dans `assets/`

- `img/hero.jpg` — photo principale (portrait, ~1320×1973). Ajuste le cadrage via `object-position` dans `css/styles.css` (bloc HERO).
- `img/coach.jpg` — photo du coach (section à propos).
- `img/avant.jpg` / `img/apres.jpg` — photos avant/après (portrait 4:5).
- `img/logo.svg` — logo principal (utilisé dans nav, préloader, footer). `logo-mono.svg` : variante monochrome (badge). `favicon.svg` : icône d'onglet.
- `og.jpg` (à la racine) — image de partage réseaux sociaux, 1200×630.
- `intro.mp4` (dans `assets/`, optionnel) — vidéo d'intro plein écran jouée après le préloader. **Si le fichier n'existe pas, le site passe directement au contenu** (fallback automatique).

## Couleur d'accent

Toute la palette est centralisée en tête de `css/styles.css` (`--accent`, `--accent-deep`) et dans `questionnaire.html` (`--accent`). Change ces 3 valeurs pour re-brander entièrement le site. Le texte posé sur fond accent est en noir : garde une couleur d'accent claire, ou passe ce texte en blanc.

## Contenus à adapter

- `js/main.js` : tableaux `EXP` (8 expertises), `TST` (5 avis clients), `FAQ` (5 questions) — modifiables librement, le HTML est généré automatiquement.
- `index.html` : textes des sections, chiffres des stats (`#stats`), étapes de la méthode.
- `questionnaire.html` : questions du formulaire, créneaux (`CONFIG` : horaires, durée, jours fermés, horizon de réservation).

## Activation de l'e-mail (une seule fois)

Le questionnaire envoie via [FormSubmit](https://formsubmit.co) (gratuit, sans compte). **La toute première soumission** déclenche un e-mail « Activate » vers l'adresse configurée : cliquer le lien une fois, puis refaire un test. Le formulaire de contact de `index.html` est une simulation front : à brancher de la même façon si besoin.

## Lancer en local / déployer

```bash
python3 -m http.server 8000   # puis http://localhost:8000
```

Site 100 % statique : déployable tel quel sur Vercel (preset « Other », aucun build), Netlify ou GitHub Pages.
