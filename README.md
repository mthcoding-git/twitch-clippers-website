# TwitchClipper — Site vitrine

Site statique de présentation de TwitchClipper, utilisé pour la demande d'accès à l'API TikTok (Content Posting API).

## Pages

| Fichier | URL finale | Usage |
|---|---|---|
| `index.html` | `https://mthcoding-git.github.io/twitch-clippers-website/` | Page principale (App URL) |
| `privacy.html` | `https://mthcoding-git.github.io/twitch-clippers-website/privacy.html` | Politique de confidentialité |
| `terms.html` | `https://mthcoding-git.github.io/twitch-clippers-website/terms.html` | Conditions d'utilisation |

## Déploiement sur GitHub Pages

### 1. Créer le dépôt GitHub

```bash
git init
git add .
git commit -m "Initial commit"
git remote add origin https://github.com/mthcoding-git/twitch-clippers-website.git
git push -u origin main
```

### 2. Activer GitHub Pages

1. Aller sur le dépôt GitHub : `https://github.com/mthcoding-git/twitch-clippers-website`
2. Cliquer sur **Settings** → **Pages** (menu de gauche)
3. Sous **Source**, sélectionner **Deploy from a branch**
4. Choisir la branche `main` et le dossier `/ (root)`
5. Cliquer sur **Save**

Le site sera disponible en quelques minutes à l'adresse :
`https://mthcoding-git.github.io/twitch-clippers-website/`

### 3. Vérifier le déploiement

GitHub Pages affiche un bandeau vert avec l'URL une fois le déploiement terminé (généralement 1 à 3 minutes).

## URLs à renseigner dans le formulaire TikTok Developer

| Champ TikTok | Valeur |
|---|---|
| **App URL / Website** | `https://mthcoding-git.github.io/twitch-clippers-website/` |
| **Privacy Policy URL** | `https://mthcoding-git.github.io/twitch-clippers-website/privacy.html` |
| **Terms of Service URL** | `https://mthcoding-git.github.io/twitch-clippers-website/terms.html` |

## Structure des fichiers

```
twitch-clippers-website/
├── index.html
├── privacy.html
├── terms.html
├── css/
│   └── style.css
└── README.md
```
