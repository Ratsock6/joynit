# 📐 Conventions de code — Joynit

## Branches Git

```
main          → production uniquement, jamais de commit direct
develop       → branche d'intégration
feature/xxx   → nouvelle fonctionnalité
fix/xxx       → correction de bug
chore/xxx     → tâche technique (config, deps…)
```

## Conventional Commits

Format : `type(scope): description courte`

### Types

| Type | Usage |
|------|-------|
| `feat` | Nouvelle fonctionnalité |
| `fix` | Correction de bug |
| `chore` | Tâche technique |
| `docs` | Documentation |
| `refactor` | Réécriture sans changement de comportement |
| `test` | Ajout ou modification de tests |
| `style` | Formatage uniquement |

### Exemples

```
feat(auth): ajouter l'authentification JWT
fix(rsvp): corriger le calcul du nombre de présents
chore(deps): mettre à jour Prisma vers 5.10
docs(readme): ajouter les instructions de setup
```

## Nommage

| Contexte | Convention | Exemple |
|----------|-----------|---------|
| Fichiers NestJS | kebab-case | `event.service.ts` |
| Composants React Native | PascalCase | `EventCard.tsx` |
| Variables / fonctions | camelCase | `getUserById` |
| Constants | SCREAMING_SNAKE_CASE | `MAX_GUESTS_FREE` |
| Types / Interfaces | PascalCase | `CreateEventDto` |

## Langues dans le code

- **Code** (variables, fonctions, classes) : **anglais**
- **Commentaires** : français autorisé
- **Messages d'erreur API** : anglais (clés i18n)
- **UI / Labels** : via fichiers de traduction (i18n)
