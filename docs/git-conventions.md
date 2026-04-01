# 🌿 Conventions Git — Joynit

## Branches

```
main          → Production. Jamais de commit direct. Toujours via PR.
develop       → Branche d'intégration. Merge des features ici.
feature/xxx   → Nouvelle fonctionnalité
fix/xxx       → Correction de bug
chore/xxx     → Tâche technique (config, deps, CI…)
docs/xxx      → Documentation uniquement
```

### Exemples de noms de branches

```
feature/auth-jwt
feature/rsvp-system
feature/event-creation
fix/rsvp-count-calculation
chore/update-prisma-deps
docs/setup-readme
```

## Conventional Commits

Format : `type(scope): description courte en français`

```
feat(auth): ajouter l'authentification JWT
fix(rsvp): corriger le calcul du nombre de présents
chore(deps): mettre à jour Prisma vers 5.10
docs(readme): ajouter les instructions de setup
refactor(events): simplifier le service de création d'événement
test(auth): ajouter les tests unitaires du service auth
style(events): reformater le contrôleur events
```

### Types disponibles

| Type | Usage |
|---|---|
| `feat` | Nouvelle fonctionnalité |
| `fix` | Correction de bug |
| `chore` | Tâche technique (pas de code métier) |
| `docs` | Documentation uniquement |
| `refactor` | Réécriture sans changer le comportement |
| `test` | Ajout ou modification de tests |
| `style` | Formatage uniquement (aucune logique changée) |
| `perf` | Amélioration de performance |
| `ci` | Modification de la CI/CD |

## Règles de Pull Request

1. Toujours créer une PR pour merger dans `develop`
2. Toujours créer une PR pour merger `develop` dans `main`
3. La PR doit avoir un titre en Conventional Commits
4. Décrire ce qui a changé et pourquoi dans la description
5. Vérifier que les checks CI passent avant de merger

## Protection des branches

- `main` : PR obligatoire, 0 commit direct autorisé
- `develop` : PR recommandée

## Workflow quotidien

```bash
# 1. Partir toujours de develop à jour
git checkout develop
git pull origin develop

# 2. Créer sa branche
git checkout -b feature/mon-feature

# 3. Travailler, committer régulièrement
git add .
git commit -m "feat(events): ajouter la création d'événement"

# 4. Pousser et ouvrir une PR vers develop
git push origin feature/mon-feature
```
