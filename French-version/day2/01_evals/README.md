# Évaluations · Atelier pas à pas

**Préparé pour les participants du Partner Basecamp.** Ne pas reproduire ni redistribuer comme support de formation — vous êtes libre d'appliquer ces modèles dans vos propres missions clients.

## Ce que vous construisez
Une suite d'évaluation pour `boutique`, un assistant d'achat IA simple qui consulte les prix des produits et fait des calculs. L'agent fonctionne — la plupart du temps. Votre travail est de découvrir exactement où il casse, pourquoi, et comment le réparer par une démarche méthodique pilotée par les évaluations.

## Apprentissage principal
Comment construire des évaluations pour des agents IA : définir des tâches de test, écrire des correcteurs, exécuter le banc et utiliser les résultats pour des améliorations ciblées. Vous passerez du « essayer et voir » à une boucle de rétroaction reproductible, avec des chiffres à montrer avant de livrer à un client.

---

## Comment exécuter

Travaillez l'exercice dans le dépôt — ne copiez pas de code depuis une fenêtre de chat. Première fois sur cette machine ? Depuis la racine du dépôt (le dossier qui contient `basecamp_setup.py`, et non `French-version`), exécutez une fois `python3 basecamp_setup.py` (Windows : `py basecamp_setup.py`) — le script installe tout et enregistre votre clé (voir [SETUP.md](../../SETUP.md)). La cellule **Mise en place — se connecter à Claude** en haut affiche alors une bannière verte **✓ verified** une fois la connexion établie. Choisissez un environnement :

### VS Code / Cursor (recommandé)

1. **File → Open Folder** et sélectionnez la racine du dépôt — le dossier qui contient `basecamp_setup.py` (après décompression, vérifiez qu'il n'est pas imbriqué d'un niveau) — puis ouvrez le dossier de cet exercice (sous `French-version`) dans l'Explorateur.
2. Installez les extensions **Python** et **Jupyter** si on vous le propose.
3. Ouvrez [`Building_an_Eval.ipynb`](Building_an_Eval.ipynb) et choisissez le kernel **Anthropic Basecamp (.venv)** — exécutez les cellules avec **Shift+Enter**, ou **Run All** (la cellule de chat démarre automatiquement une session interactive ; tapez `quit` pour la dépasser, ou mettez d'abord `INTERACTIVE_CHAT = False` dans cette cellule pour aller directement aux sections d'évaluation).

### Claude Code (CLI)

Faites un `cd` dans ce dossier et travaillez l'exercice en binôme avec Claude Code :

```bash
cd French-version/day2/01_evals
claude                          # work the exercise with Claude Code as your pair
```

### Claude Desktop

Gardez-le ouvert à côté comme binôme IA — demandez-lui d'expliquer une cellule, de déboguer une erreur ou de suggérer le prochain changement pendant que vous modifiez le code.

La cellule de mise en place vérifie votre clé par un appel API réel — bannière verte = vous êtes connecté. Ne collez jamais une clé dans une cellule.
