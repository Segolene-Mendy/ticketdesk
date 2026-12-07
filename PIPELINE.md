# Pipeline TicketDesk : du commit au déploiement

## Schéma annoté

```
  Poste du développeur                 GitHub                          Cible (futur)
 ─────────────────────        ──────────────────────────        ─────────────────────────

  [1] Code + tests locaux
      python3 -m unittest
            │
            ▼
  [2] git add / git commit
      (historique local)
            │
            ▼  git push
            ├────────────────────►  [3] Dépôt distant (origin/main)
                                          │
                                          │ événement : push sur main
                                          │ ou pull_request
                                          ▼
                                    [4] GitHub Actions
                                        workflow CI (.github/workflows/ci.yml)
                                        machine : ubuntu-latest
                                          │
                                          ├─► checkout du code
                                          ├─► installation de Python 3.13
                                          └─► [5] Tests unitaires
                                                python -m unittest discover
                                                    │
                                          ┌─────────┴──────────┐
                                          ▼                    ▼
                                      ROUGE (échec)        VERT (succès)
                                      on corrige,          │
                                      git revert           │  (pas encore automatisé)
                                                           ▼
                                                    [6] Lint        (à ajouter)
                                                    [7] Build image (à ajouter)
                                                    [8] Scan sécu   (à ajouter)
                                                           │
                                                           ▼
                                                    [9] Déploiement staging / prod
                                                        (à ajouter) ───────────────►  [10] Supervision
                                                                                          (à ajouter)
```

### Annotations

1. **Code et tests locaux** : on vérifie à la main avant de commiter.
2. **Commit** : enregistre une version dans l'historique local (zone « dépôt »).
3. **Push** : envoie les commits sur GitHub. C'est l'événement qui lance la suite.
4. **GitHub Actions** : lit `ci.yml` et exécute le workflow sur une machine virtuelle `ubuntu-latest`, avec les droits minimaux (`contents: read`).
5. **Tests unitaires** : seule vérification automatisée aujourd'hui. Rouge, on bloque et on corrige ; vert, le code est sain.
6 à 10. Étapes non automatisées pour l'instant (voir tableau).

## Tableau de l'état du pipeline

| Étape | Automatisée aujourd'hui ? | Outil ou séance où on l'ajoutera |
|---|---|---|
| Commit et push | Non (manuel, mais déclenche la suite) | Git et GitHub : déjà en place (séance 01) |
| Lint (style, syntaxe) | Non | Un linter Python (par exemple ruff ou flake8) ajouté au workflow, séance à venir |
| Tests unitaires | **Oui** | GitHub Actions + `unittest` : séance 01 |
| Build d'une image | Non | Docker (Dockerfile + build dans le workflow), séance conteneurs |
| Scan de sécurité | Non | Scan d'image et de dépendances (par exemple Trivy), séance sécurité |
| Déploiement staging / prod | Non | Workflow de déploiement (CD), séance déploiement |
| Supervision | Non | Logs, métriques et alertes (par exemple Prometheus/Grafana), séance supervision |

> Les séances exactes sont à confirmer avec le plan du cours ; les outils cités sont des choix courants, pas des obligations.

## CI, livraison continue et déploiement continu

- **CI (intégration continue)** : à chaque modification, le code est construit et testé automatiquement. C'est ce qu'on a aujourd'hui.
- **Livraison continue** : en plus, chaque version validée est prête à être déployée, mais le déclenchement reste une décision humaine.
- **Déploiement continu** : chaque version qui passe tous les contrôles est déployée en production sans intervention.
