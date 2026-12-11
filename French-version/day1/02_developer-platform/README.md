# Developer Platform · Atelier pas à pas

**Préparé pour les participants du Partner Basecamp.** Ne pas reproduire ni redistribuer comme support de formation — vous êtes libre d'appliquer ces modèles dans vos propres missions clients.

## Ce que vous construisez
Un agent de tickets de support multi-outils pour TechFlow, un éditeur SaaS B2B qui traite plus de 500 tickets par jour. L'agent lit le détail des tickets, interroge une base de connaissances et produit une résolution structurée — en utilisant directement l'API Claude, sans framework.

## Apprentissage principal
Comment construire une boucle agentique avec utilisation d'outils via l'API Claude. Vous définirez des schémas d'outils, gérerez des appels d'outils en plusieurs étapes et utiliserez le raisonnement adaptatif de Claude Sonnet 5 pour laisser le modèle raisonner automatiquement sur le triage de tickets complexes.

---

## Comment exécuter

Travaillez l'exercice dans le dépôt — ne copiez pas de code depuis une fenêtre de chat. Première fois sur cette machine ? Depuis la racine du dépôt (le dossier qui contient `basecamp_setup.py`, et non `French-version`), exécutez une fois `python3 basecamp_setup.py` (Windows : `py basecamp_setup.py`) — le script installe tout et enregistre votre clé (voir [SETUP.md](../../SETUP.md)). Choisissez ensuite un environnement :

### VS Code / Cursor (recommandé)

1. **File → Open Folder** et sélectionnez la racine du dépôt — le dossier qui contient `basecamp_setup.py` (après décompression, vérifiez qu'il n'est pas imbriqué d'un niveau) — puis ouvrez le dossier de cet exercice (sous `French-version`) dans l'Explorateur.
2. Installez les extensions **Python** et **Jupyter** si on vous le propose.
3. Ouvrez [`Developer_Platform.ipynb`](Developer_Platform.ipynb) et choisissez le kernel **Anthropic Basecamp (.venv)** — exécutez les cellules avec **Shift+Enter** ou **Run All**. C'est un atelier pas à pas : implémentez les ébauches ✏️ au fil de la session et ré-exécutez au fur et à mesure.

### Claude Code (CLI)

Faites un `cd` dans ce dossier et travaillez l'exercice en binôme avec Claude Code :

```bash
cd French-version/day1/02_developer-platform
claude                            # work the exercise with Claude Code as your pair
```

### Claude Desktop

Gardez-le ouvert à côté comme binôme IA — demandez-lui d'expliquer une cellule, de déboguer une erreur ou de suggérer le prochain changement pendant que vous modifiez le code.

La cellule de mise en place lit votre clé dans le `.env` du dépôt (ou votre shell) et la vérifie par un appel API réel — ne collez jamais une clé dans une cellule.
