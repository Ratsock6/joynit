# 🏗️ Architecture globale — Joynit

## Vue d'ensemble

```
[joynit-mobile]  ──→  [joynit-backend]  ──→  [PostgreSQL]
                              │
                              ├──→  [Cloudflare R2]  (médias)
                              ├──→  [Stripe]          (paiements pro)
                              └──→  [APNs / FCM]      (notifications push)

[joynit-admin]   ──→  [joynit-backend]  (même API, rôle platform_admin)
```

## Responsabilités

### joynit-backend
- Authentification JWT + Refresh Token
- Logique métier (événements, invités, RSVP, médias)
- Gestion des rôles et permissions
- Feature gating (gratuit vs premium)
- Webhooks Stripe
- Envoi d'emails (invitations, notifications)

### joynit-mobile
- Expérience organisateur (créer, gérer un événement)
- Expérience invité (RSVP, galerie, questionnaire)
- Achats in-app (Apple IAP / Google IAP)
- Notifications push

### joynit-admin
- Dashboard global (utilisateurs, événements, revenus)
- Modération de contenu
- Gestion des utilisateurs (suspension, suppression)
- Analytics business
