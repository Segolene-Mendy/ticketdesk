# Réponses — TP 1

## A1

L'option `--global` applique la configuration à **tous les dépôts de l'utilisateur** sur la machine, et non à un seul projet. Git la range dans le fichier `~/.gitconfig` (sous Windows : `C:\Users\mendy\.gitconfig`). Sans `--global`, la valeur serait enregistrée dans `.git/config`, propre au dépôt (niveau `--local`). Il existe aussi un niveau `--system`, commun à tous les utilisateurs de la machine.

## B1

`git status --short` affiche un code court par fichier :

- `??` : fichier **non suivi** (untracked). Il existe dans le répertoire de travail, mais Git ne le connaît pas encore.
- `A` : fichier **ajouté à l'index** (staging area) par `git add`. Il sera inclus dans le prochain commit.

Les zones à chaque étape :

1. Après la création des fichiers : `??`, ils sont seulement dans le **répertoire de travail**.
2. Après `git add .` : `A`, ils sont dans l'**index** (zone de préparation).
3. Après `git commit` : plus rien n'est affiché, ils sont dans le **dépôt** (historique) et le répertoire de travail est propre.

## B2

Le fichier `.gitignore` liste les fichiers et dossiers que Git doit **ignorer** : ils n'apparaissent pas dans `git status` et ne sont pas ajoutés par `git add .`. Ici : le cache Python (`__pycache__/`, `*.pyc`), l'environnement virtuel (`.venv/`) et `.env`.

On y met `.env` parce que ce fichier contient des **secrets** (mots de passe, clés d'API, tokens). S'il était commité puis publié sur GitHub, ces secrets seraient visibles par tous ceux qui ont accès au dépôt, et resteraient récupérables dans l'historique. Ce fichier est aussi propre à chaque environnement et ne doit pas être partagé.

## C1

« Fast-forward » signifie que `main` n'avait reçu **aucun nouveau commit** depuis la création de la branche `feature/priorite-critique` : la branche est le prolongement direct de `main`. Git n'a donc qu'à **avancer le pointeur** de `main` vers le dernier commit de la branche, sans créer de nouveau commit.

Git aurait créé un **commit de fusion** (merge commit) si les deux branches avaient **divergé**, c'est-à-dire si `main` avait aussi reçu au moins un commit après la création de la branche. Le commit de fusion a alors deux parents et réunit les deux historiques (avec un conflit possible si les mêmes lignes ont été modifiées).

## D1

Un secret publié dans un commit reste dangereux même si on supprime le fichier au commit suivant, car **Git conserve tout l'historique** : le commit d'origine contient toujours le fichier, et n'importe qui ayant accès au dépôt peut le retrouver (`git log`, `git checkout`, interface GitHub). De plus, le dépôt peut avoir été cloné, copié (fork) ou analysé par des robots qui scannent GitHub en continu avant la suppression. Le secret doit donc être considéré comme **compromis** : il faut le **révoquer** et en générer un nouveau, et pas seulement le supprimer du dépôt.

## E1

- **Événement déclencheur** : un `push` sur la branche `main` (défini dans `on: push: branches: [main]`). Le premier workflow exécuté correspond au push du commit `3fd66a7` (« Corrige l'indentation du workflow CI »).
- **Machine** : une machine virtuelle hébergée par GitHub, de type `ubuntu-latest` (Linux).
- **Durée** : 11 secondes.

## E2

`permissions: contents: read` applique le **principe du moindre privilège** : le workflow reçoit uniquement le droit de **lire** le code, ce qui suffit pour lancer les tests. Avec des droits plus larges (par exemple `contents: write`), un workflow compromis, une action tierce malveillante ou une pull request piégée pourrait **modifier le code, créer des releases, pousser des commits** ou abuser d'autres ressources du dépôt. Limiter les droits réduit les dégâts possibles en cas de problème.

## F1

Ligne du journal qui explique l'échec :

```
AssertionError: 3 != 5
```

(dans le test `FAIL: test_haute`, la fonction renvoie 3 alors que le test attend 5.)

`git revert` est préférable à la suppression d'un commit déjà poussé car il **ajoute un nouveau commit** qui annule l'effet de l'ancien, sans réécrire l'historique. Supprimer un commit publié (`git reset` puis `git push --force`) réécrit l'historique partagé : les personnes qui ont déjà récupéré ce commit se retrouvent avec un historique incohérent, et on perd la trace de l'erreur et de sa correction. Avec `revert`, l'historique reste fidèle, et l'opération est sûre.
