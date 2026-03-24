# Content Engine — Réseaux Sociaux

Assistant IA autonome pour créer, planifier et publier du contenu sur Instagram, TikTok, LinkedIn et X.

## Structure du projet

```
Contenu-RS/
├── .env                  # Clés API (privé, jamais sur GitHub)
├── .env.example          # Modèle de configuration
├── CLAUDE.md             # Mémoire permanente de l'assistant
├── config/
│   ├── platforms.json    # Paramètres des réseaux (limites, formats)
│   └── watched_accounts.json  # Comptes surveillés via Xpoz
├── brand/
│   └── voice.md          # Voix de marque, ton, règles éditoriales
├── skills/
│   ├── post.md           # Skill /post — générer un post
│   └── plan-week.md      # Skill /plan-week — planifier la semaine
├── templates/
│   ├── instagram/        # Modèles de posts Instagram
│   ├── tiktok/           # Modèles TikTok
│   ├── linkedin/         # Modèles LinkedIn
│   └── x/                # Modèles X/Twitter
└── logs/                 # Historique des publications

## Commandes disponibles

| Commande | Description |
|----------|-------------|
| `/post`  | Générer un post à partir d'un sujet ou d'une URL |
| `/plan-week` | Planifier 7 jours de contenu |

## Setup

1. Copier `.env.example` → `.env` et remplir les clés API
2. Configurer `config/watched_accounts.json` avec les comptes à surveiller
3. Remplir `brand/voice.md` avec ta voix de marque
4. Voir `CLAUDE.md` pour les instructions complètes de l'assistant
```
