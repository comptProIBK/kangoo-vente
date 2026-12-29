# Site POC - Vente Renault Kangoo Express

Site statique simple pour annoncer la vente d'un Renault Kangoo Express 1.5 dCi 75.

## Structure
- `index.html` — page unique (accueil, galerie, détails, contact)
- `style.css` — styles
- `assets/` — placez ici les 3 collages (`collage_1.jpg`, `collage_2.jpg`, `collage_3.jpg`)

## Publier sur GitHub Pages

1. Créez un dépôt GitHub (ex: `kangoo-vente`)
2. Poussez les fichiers :
   ```bash
   git init
   git add .
   git commit -m "POC site vente Kangoo"
   git remote add origin https://github.com/VOTRE_USER/kangoo-vente.git
   git branch -M main
   git push -u origin main
   ```
3. Dans le dépôt GitHub : **Settings → Pages** → Build and deployment → Source = **Deploy from a branch** → branche `main`, dossier `/ (root)` → **Save**
4. Votre site est en ligne à l'adresse indiquée (ex: `https://VOTRE_USER.github.io/kangoo-vente/`)

## Avant mise en ligne
- Copiez les 3 collages depuis `C:\Users\BEN KOUAS\Downloads\photokangoo\collages\` vers `kangoo-site/assets/`
- Renseignez votre email et téléphone dans `index.html` (liens `mailto:` et `tel:`)
- Définissez un prix

## Hébergement
Gratuit via GitHub Pages. Pas de paiement en ligne (paiement sur place, directement avec l'acheteur).
