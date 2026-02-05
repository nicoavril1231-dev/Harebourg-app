# 🕐 Calculateur Horloges de Harebourg

Calculateur interactif pour résoudre le puzzle des horloges du donjon Harebourg dans Dofus.

## 🚀 Déploiement sur Vercel

### Méthode 1 : Via GitHub (Recommandé)

1. **Créer un dépôt GitHub**
   - Allez sur https://github.com/new
   - Créez un nouveau repository (ex: `harebourg-calculator`)
   - Ne cochez aucune option (pas de README, pas de .gitignore)

2. **Pousser le code**
   ```bash
   cd harebourg-app
   git init
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/VOTRE-USERNAME/harebourg-calculator.git
   git push -u origin main
   ```

3. **Déployer sur Vercel**
   - Allez sur https://vercel.com
   - Cliquez sur "Add New" → "Project"
   - Importez votre dépôt GitHub
   - Vercel détectera automatiquement Vite
   - Cliquez sur "Deploy"
   - ✅ Votre site sera en ligne en ~2 minutes !

### Méthode 2 : Via Vercel CLI

```bash
# Installer Vercel CLI
npm i -g vercel

# Dans le dossier du projet
cd harebourg-app
vercel

# Suivre les instructions
# À la fin, vous aurez votre URL !
```

### Méthode 3 : Drag & Drop

1. Créez le build :
   ```bash
   cd harebourg-app
   npm install
   npm run build
   ```

2. Allez sur https://vercel.com
3. Glissez-déposez le dossier `dist` généré
4. ✅ Déployé !

## 📦 Développement local

```bash
npm install
npm run dev
```

Ouvrez http://localhost:5173

## 🎮 Utilisation

1. Sélectionnez l'heure affichée sur chaque horloge dans le jeu
2. Cliquez sur "Résoudre"
3. Suivez les instructions pour activer les leviers

## 🎨 Fonctionnalités

- ✅ Interface interactive avec horloges cliquables
- ✅ Algorithme de résolution automatique
- ✅ Design thématique Dofus
- ✅ Animations fluides
- ✅ Responsive (mobile & desktop)

## 🔧 Technologies

- React 18
- Vite
- CSS-in-JS

## 📝 License

Libre d'utilisation pour la communauté Dofus
