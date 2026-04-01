# 🎉 Joynit — Organise. Invite. Celebrate.

> Application mobile de gestion d'événements privés (anniversaires, soirées, mariages…)

---

## 📦 Repositories

| Repo | Description | Stack |
|------|-------------|-------|
| [joynit](https://github.com/Ratsock6/joynit) | Hub central — doc, roadmap, issues globales | — |
| [joynit-backend](https://github.com/Ratsock6/joynit-backend) | API REST | NestJS · PostgreSQL · Prisma |
| [joynit-mobile](https://github.com/Ratsock6/joynit-mobile) | Application mobile | React Native · Expo |
| [joynit-admin](https://github.com/Ratsock6/joynit-admin) | Panel d'administration | AdminJS |

---

## 🗺️ Documentation

- [Architecture globale](./docs/architecture.md)
- [Guide d'installation](./docs/setup.md)
- [Onboarding développeur](./docs/onboarding.md)
- [Conventions de code](./docs/conventions.md)

---

## 🧱 Stack technique

- **Mobile** : React Native + Expo (TypeScript)
- **Backend** : NestJS + Prisma + PostgreSQL (TypeScript)
- **Admin** : AdminJS intégré au backend
- **Stockage médias** : Cloudflare R2 (prod) / VPS local (dev)
- **Paiements** : Apple IAP + Google IAP (particuliers) · Stripe (pros)
- **Auth** : JWT + Refresh Token

---

## 🌍 Internationalisation

Langue maître : **Français** → Anglais dans une seconde phase.

---

## 🔐 Rôles

| Rôle | Description |
|------|-------------|
| `platform_admin` | Fondateur — accès total |
| `organizer` | Crée et gère ses événements |
| `guest` | Accède à un événement via lien/code |

---

## 📋 Roadmap

Voir les [GitHub Projects](https://github.com/Ratsock6/joynit/projects) pour le backlog et la roadmap MVP.
