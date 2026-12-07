# Usage de l'IA : TP 1

## 1. Usages pendant le TP

| Outil | Usage |
|---|---|
| Claude (Anthropic) | Aide à la compréhension de l'énoncé, au dépannage de Git Bash et de nano (collage, indentation), à la lecture des messages d'erreur (indentation Python, YAML, mauvais dépôt distant), et rédaction d'un brouillon pour les réponses aux questions. |
| Claude (Anthropic) | Activité IA de la partie G (ci-dessous). |

Les réponses de l'IA ont été relues et vérifiées sur mon dépôt avant d'être utilisées.

## 2. Activité IA : architecture CI/CD

**Outil utilisé :** Claude (Anthropic)

**Prompt :**
> Propose une architecture CI/CD pour une petite API de tickets.

**Résumé de la réponse :**
L'IA propose un pipeline en plusieurs étapes déclenché à chaque push et pull request :
1. lint du code (ruff), puis tests unitaires avec rapport de couverture ;
2. build d'une image Docker, publiée dans un registre (GitHub Container Registry) ;
3. scan de l'image et des dépendances (Trivy) ;
4. déploiement automatique en staging, puis en production après validation manuelle ;
5. supervision avec logs centralisés, métriques et alertes (Prometheus, Grafana).
Elle recommande aussi des secrets stockés dans GitHub Secrets et une protection de la branche `main`.

## 3. Analyse critique : hypothèses non justifiées

| # | Hypothèse de l'IA | Pourquoi elle n'est pas justifiée | Ce que je proposerais à la place |
|---|---|---|---|
| 1 | Il faut Docker, un registre d'images et un orchestrateur (Kubernetes ou cloud managé). | **Coût et taille** : pour une petite API pédagogique, c'est disproportionné et peut devenir payant. Rien dans le labo n'impose ces outils. | Commencer par lint + tests (déjà en place), puis un Dockerfile simple et un déploiement sur une seule machine (VM ou service gratuit). |
| 2 | Deux environnements (staging et production) avec approbation manuelle. | **Contraintes du labo** : un projet individuel de TP n'a ni équipe de validation ni budget pour deux environnements. | Un seul environnement de démonstration, et la protection de `main` (job `tests` obligatoire) comme garde-fou. |
| 3 | Un compte cloud, un registre et des outils de supervision (Prometheus, Grafana) sont disponibles et maintenus. | **Sécurité et charge de travail** : ces services ajoutent des secrets à gérer et une surface d'attaque, et demandent du temps de configuration que le TP n'a pas. | Garder `permissions: contents: read`, aucun secret inutile, et se limiter aux logs de GitHub Actions au début. |
| 4 | Le projet a déjà une couverture de tests suffisante pour s'y fier. | **Qualité** : TicketDesk n'a que 4 tests pour une fonction. Un pipeline vert ne prouve presque rien tant que les tests sont aussi peu nombreux. | Ajouter des tests avant d'ajouter des étapes, et mesurer la couverture. |

## 4. Ce que je retiens

L'IA donne un modèle d'architecture générique, adapté à une équipe et à un budget réels. Je dois l'adapter à la taille du projet, aux contraintes du labo et à mon niveau, et ajouter les étapes progressivement (une par séance) plutôt que toutes d'un coup.
