# Déploiement gratuit sur GitHub Pages (Boutique vêtements)

## 1) Créer un compte GitHub
- Crée un compte sur https://github.com

## 2) Mettre le site dans un repo
1. Sur GitHub : **New repository**
2. Nom du repo (exemple) : `boutique-vetements`
3. Cocher **Public**
4. Créer le repo

## 3) Envoyer les fichiers
Dans VSCode, ouvrez un terminal dans `C:/Users/LENOVO/Desktop/boutique-vetements/`
Puis exécutez :

> Remplacez `YOUR_GITHUB_USERNAME` par votre nom d’utilisateur GitHub.

### Option A (simple si vous avez déjà Git installé)
```bash
# Dans le dossier boutique-vetements
git init
git add .
git commit -m "Initial commit - Boutique vêtements"

git branch -M main

git remote add origin https://github.com/YOUR_GITHUB_USERNAME/boutique-vetements.git

git push -u origin main
```

## 4) Activer GitHub Pages
1. Sur GitHub, allez dans le repo
2. **Settings**
3. **Pages**
4. Source : **Deploy from a branch**
5. Branch : `main`
6. Folder : **/(root)**
7. Save

## 5) Lien du site
Après quelques minutes, GitHub affiche l’URL :
- `https://YOUR_GITHUB_USERNAME.github.io/boutique-vetements/`

## Note importante (Images/prix)
- Les images + produits sont stockés dans le navigateur (IndexedDB).
- Après déploiement, le catalogue apparaîtra sur **chaque navigateur seulement après ajout via admin.html**.

