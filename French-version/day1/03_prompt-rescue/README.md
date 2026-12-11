# Sauvetage de prompt · Atelier pas à pas

**Préparé pour les participants du Partner Basecamp.** Ne pas reproduire ni redistribuer comme support de formation — vous êtes libre d'appliquer ces modèles dans vos propres missions clients.

## Ce que vous faites
On vous fait intervenir comme consultant technique pour TechSupport Corp. L'entreprise a en production un prompt qui traite les tickets de support — classification de la priorité, extraction d'entités et rédaction de réponses. Il fonctionne sur des entrées propres mais échoue lourdement sur les tickets réels et brouillons. Sa réunion de renouvellement a lieu dans 48 heures. Votre mission : sauver le prompt.

## Apprentissage principal
Comment diagnostiquer et corriger méthodiquement un prompt défaillant. Vous étudierez des cas d'échec, identifierez les causes profondes (mauvaise classification de priorité, entités hallucinées, sortie JSON cassée) et itérerez avec un banc d'évaluation intégré qui note vos corrections sur un ensemble de cas de test réalistes.

---

## Comment exécuter

Travaillez l'exercice dans le dépôt — ne copiez pas de code depuis une fenêtre de chat. Première fois sur cette machine ? Depuis la racine du dépôt (le dossier qui contient `basecamp_setup.py`, et non `French-version`), exécutez une fois `python3 basecamp_setup.py` (Windows : `py basecamp_setup.py`) — le script installe tout et enregistre votre clé (voir [SETUP.md](../../SETUP.md)). Choisissez ensuite un environnement :

### VS Code / Cursor (recommandé)

1. **File → Open Folder** et sélectionnez la racine du dépôt — le dossier qui contient `basecamp_setup.py` (après décompression, vérifiez qu'il n'est pas imbriqué d'un niveau) — puis ouvrez le dossier de cet exercice (sous `French-version`) dans l'Explorateur.
2. Installez les extensions **Python** et **Jupyter** si on vous le propose.
3. Ouvrez [`Prompt_Rescue_solo.ipynb`](Prompt_Rescue_solo.ipynb) et choisissez le kernel **Anthropic Basecamp (.venv)** — exécutez les cellules avec **Shift+Enter** ou **Run All**.

### Claude Code (CLI)

Faites un `cd` dans ce dossier et travaillez l'exercice en binôme avec Claude Code :

```bash
cd French-version/day1/03_prompt-rescue
claude                            # work the exercise with Claude Code as your pair
```

### Claude Desktop

Gardez-le ouvert à côté comme binôme IA — demandez-lui d'expliquer une cellule, de déboguer une erreur ou de suggérer le prochain changement pendant que vous modifiez le code.

La cellule de mise en place lit votre clé dans le `.env` du dépôt (ou votre shell), la vérifie par un appel API réel et affiche une bannière verte **✓ API key verified** quand vous êtes connecté — ne collez jamais une clé dans une cellule.
