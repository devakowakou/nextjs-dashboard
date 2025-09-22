# 📊 Next.js Dashboard Application

Une application de tableau de bord moderne construite avec **Next.js 14** et l'App Router. Ce projet fait partie du [cours Next.js officiel](https://nextjs.org/learn) et démontre les meilleures pratiques pour créer des applications web performantes.

## ✨ Fonctionnalités

- 🚀 **Next.js 14** avec App Router
- 💅 **Tailwind CSS** pour le styling
- 📱 **Design responsive** pour tous les appareils
- ⚡ **Optimisations de performance** automatiques
- 🔐 **Authentification** et gestion des utilisateurs
- 📊 **Visualisations de données** interactives
- 🌐 **SSR et SSG** pour des performances optimales

## 🛠️ Technologies utilisées

- **Framework:** Next.js 14
- **Langage:** TypeScript
- **Styling:** Tailwind CSS
- **Base de données:** PostgreSQL
- **ORM:** Prisma
- **Déploiement:** Vercel

## 🚀 Démarrage rapide

### Prérequis

- Node.js 18.17 ou plus récent
- npm ou yarn ou pnpm

### Installation

1. **Cloner le repository**
   ```bash
   git clone https://github.com/devakowakou/nextjs-dashboard.git
   cd nextjs-dashboard
   ```

2. **Installer les dépendances**
   ```bash
   npm install
   # ou
   yarn install
   # ou
   pnpm install
   ```

3. **Configurer les variables d'environnement**
   ```bash
   cp .env.example .env.local
   ```
   
   Puis éditer `.env.local` avec vos configurations :
   ```env
   DATABASE_URL="votre-url-database"
   NEXTAUTH_SECRET="votre-secret"
   NEXTAUTH_URL="http://localhost:3000"
   ```

4. **Initialiser la base de données**
   ```bash
   npm run db:migrate
   npm run db:seed
   ```

5. **Lancer le serveur de développement**
   ```bash
   npm run dev
   # ou
   yarn dev
   # ou
   pnpm dev
   ```

6. **Ouvrir l'application**
   
   Rendez-vous sur [http://localhost:3000](http://localhost:3000) dans votre navigateur.

## 📂 Structure du projet

```
nextjs-dashboard/
├── app/                    # App Router (Next.js 13+)
│   ├── (dashboard)/       # Route groupée
│   │   ├── customers/     # Page clients
│   │   ├── invoices/      # Page factures
│   │   └── layout.tsx     # Layout du dashboard
│   ├── globals.css        # Styles globaux
│   ├── layout.tsx         # Layout racine
│   └── page.tsx           # Page d'accueil
├── components/            # Composants réutilisables
│   ├── ui/               # Composants UI de base
│   └── dashboard/        # Composants du dashboard
├── lib/                  # Utilitaires et configurations
│   ├── data.ts          # Fonctions d'accès aux données
│   ├── utils.ts         # Fonctions utilitaires
│   └── definitions.ts   # Types TypeScript
├── public/              # Fichiers statiques
├── scripts/             # Scripts de base de données
└── styles/              # Fichiers de styles
```

## 🧩 Fonctionnalités principales

### 📊 Dashboard
- Vue d'ensemble avec métriques clés
- Graphiques et visualisations de données
- Cartes de résumé interactives

### 👥 Gestion des clients
- Liste des clients avec recherche
- Profils détaillés des clients
- Historique des transactions

### 🧾 Gestion des factures
- Création et édition de factures
- Statuts de paiement
- Filtrage et tri avancés

### 🔐 Authentification
- Connexion sécurisée
- Protection des routes
- Gestion des sessions

## 📱 Capture d'écran

![Dashboard Preview](./public/dashboard-preview.png)

## 🚀 Scripts disponibles

```bash
# Développement
npm run dev          # Démarrer le serveur de développement
npm run build        # Construire pour la production
npm run start        # Démarrer le serveur de production
npm run lint         # Lancer le linting

# Base de données
npm run db:migrate   # Exécuter les migrations
npm run db:seed      # Peupler la base de données
npm run db:studio    # Ouvrir Prisma Studio

# Tests
npm run test         # Lancer les tests
npm run test:watch   # Tests en mode watch
```

## 🌍 Déploiement

### Déploiement sur Vercel (Recommandé)

1. **Connecter votre repository à Vercel**
   - Aller sur [vercel.com](https://vercel.com)
   - Importer votre projet GitHub

2. **Configurer les variables d'environnement**
   - Ajouter vos variables dans les paramètres Vercel

3. **Déployer**
   - Le déploiement se fait automatiquement à chaque push

### Autres plateformes

- **Netlify:** Compatible avec les sites statiques
- **Railway:** Idéal pour les apps full-stack
- **AWS Amplify:** Pour les projets AWS

## 🤝 Contribution

Les contributions sont les bienvenues ! Voici comment contribuer :

1. **Fork** le projet
2. **Créer** une branche pour votre fonctionnalité (`git checkout -b feature/AmazingFeature`)
3. **Commit** vos changements (`git commit -m 'Add some AmazingFeature'`)
4. **Push** sur la branche (`git push origin feature/AmazingFeature`)
5. **Ouvrir** une Pull Request

## 📄 Standards de code

- Utiliser **TypeScript** pour le type safety
- Suivre les conventions **ESLint** et **Prettier**
- Écrire des tests pour les nouvelles fonctionnalités
- Documenter les fonctions complexes

## 🐛 Signaler des bugs

Utilisez les [Issues GitHub](https://github.com/votre-username/nextjs-dashboard/issues) pour signaler des bugs ou demander des fonctionnalités.

## 📚 Ressources utiles

- [Documentation Next.js](https://nextjs.org/docs)
- [Cours Next.js officiel](https://nextjs.org/learn)
- [Documentation Tailwind CSS](https://tailwindcss.com/docs)
- [Guide Prisma](https://www.prisma.io/docs)

## 📄 Licence

Ce projet est sous licence MIT. Voir le fichier [LICENSE](./LICENSE) pour plus de détails.

## 🙏 Remerciements

- L'équipe **Next.js** pour ce framework incroyable
- La communauté **Vercel** pour les ressources et les guides
- Tous les contributeurs qui ont participé à ce projet

---

## 🔗 Liens utiles

- **Demo live:** [https://votre-app.vercel.app](https://votre-app.vercel.app)
- **Documentation:** [https://nextjs.org/learn](https://nextjs.org/learn)
- **Support:** [Issues GitHub](https://github.com/votre-username/nextjs-dashboard/issues)

---

**⭐ N'oubliez pas de laisser une étoile si ce projet vous a été utile !**