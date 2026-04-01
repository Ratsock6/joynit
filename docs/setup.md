# ⚙️ Guide d'installation — Joynit

## Prérequis

| Outil | Version | Lien |
|-------|---------|------|
| Node.js | 20 LTS | https://nodejs.org |
| pnpm | 9.x | https://pnpm.io |
| PostgreSQL | 16.x | https://www.postgresql.org |
| Git | Dernière | https://git-scm.com |

## Installation de pnpm

```bash
npm install -g pnpm
```

## Cloner les repos

```bash
git clone https://github.com/Ratsock6/joynit-backend
git clone https://github.com/Ratsock6/joynit-mobile
git clone https://github.com/Ratsock6/joynit-admin
```

## Setup backend

```bash
cd joynit-backend
pnpm install
cp .env.example .env
# Remplir les variables dans .env
pnpm prisma migrate dev
pnpm start:dev
```

## Setup mobile

```bash
cd joynit-mobile
pnpm install
cp .env.example .env
# Remplir les variables dans .env
pnpm start
```
