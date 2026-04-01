# 🚀 Onboarding développeur — Joynit

Bienvenue sur le projet Joynit ! Ce guide te permet d'être opérationnel en moins d'une heure.

## Étape 1 — Installer les outils

```bash
# Node.js 20 LTS — https://nodejs.org
node --version  # doit afficher v20.x.x

# pnpm
npm install -g pnpm
pnpm --version  # doit afficher 9.x.x

# NestJS CLI
npm install -g @nestjs/cli

# Expo CLI
npm install -g expo-cli

# PostgreSQL 16 — https://www.postgresql.org/download/
psql --version  # doit afficher 16.x
```

## Étape 2 — Cloner les repos

```bash
git clone https://github.com/ton-compte/joynit
git clone https://github.com/ton-compte/joynit-backend
git clone https://github.com/ton-compte/joynit-mobile
```

## Étape 3 — Configurer le backend

```bash
cd joynit-backend
pnpm install

# Configurer les variables d'environnement
cp .env.example .env
# Ouvrir .env et remplir DATABASE_URL, JWT_SECRET, etc.

# Créer la base de données PostgreSQL
psql -U postgres -c "CREATE DATABASE joynit_dev;"

# Appliquer les migrations Prisma
pnpm prisma:migrate:dev

# Lancer le backend
pnpm start:dev
# → API sur http://localhost:3000
# → Swagger sur http://localhost:3000/api
# → Admin sur http://localhost:3000/admin
```

## Étape 4 — Configurer le mobile

```bash
cd joynit-mobile
pnpm install

cp .env.example .env
# Vérifier que EXPO_PUBLIC_API_URL=http://localhost:3000

pnpm start
# → Scanner le QR code avec Expo Go sur ton téléphone
```

## Étape 5 — Comprendre l'architecture

Lis ces fichiers dans l'ordre :
1. [`docs/architecture.md`](./architecture.md) — Vue d'ensemble technique
2. [`docs/git-conventions.md`](./git-conventions.md) — Workflow Git
3. README de chaque repo

## Workflow quotidien

```bash
# Toujours partir de develop à jour
git checkout develop && git pull

# Créer une branche pour ta feature
git checkout -b feature/ma-feature

# Travailler...
git add .
git commit -m "feat(scope): description"
# → Husky vérifie automatiquement ESLint + Prettier

# Pousser et ouvrir une PR vers develop sur GitHub
git push origin feature/ma-feature
```

## Commandes utiles

```bash
# Backend
pnpm start:dev          # Lancer en dev
pnpm prisma:studio      # Ouvrir l'UI Prisma Studio (voir la DB visuellement)
pnpm prisma:migrate:dev # Appliquer une nouvelle migration

# Mobile
pnpm start              # Lancer Expo
pnpm ios                # Simulateur iOS
pnpm android            # Émulateur Android
```

## En cas de problème

1. Vérifier que PostgreSQL tourne : `pg_ctl status`
2. Vérifier les variables `.env`
3. Supprimer `node_modules` et relancer `pnpm install`
4. Consulter les issues GitHub du repo concerné
