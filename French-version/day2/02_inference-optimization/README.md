# Optimisation de l'inférence · **The Margin Call** · Atelier pas à pas

**Préparé pour les participants du Partner Basecamp.** Ne pas reproduire ni redistribuer comme support de formation — vous êtes libre d'appliquer ces modèles dans vos propres missions clients.

## Ce que vous faites
Vous héritez de **ClauseScan v0** — un agent de due diligence contractuelle que l'équipe de démonstration de votre cabinet a construit
la veille d'une soutenance commerciale gagnante. Il analyse des contrats fournisseurs pour l'acquisition
menée par un client de capital-investissement (portefeuille de 248 000 documents, SLA signé : précision ≥ 90 %, p50 ≤ 5 s en interactif,
coût de revient ≤ 0,02 $/contrat). v0 est *précis* — et assez lent et coûteux pour dévorer la
marge de la mission.

Le laboratoire se déroule en trois actes :

1. **Instrumenter et établir la référence (parties 1–2).** Construire la boîte à outils de mesure — TTFT, TTC, OTPS
   et coût *tenant compte du cache* — et lancer les premiers tests sur Haiku, Sonnet et Opus.
2. **Diagnostiquer et apprendre les leviers (parties 3–4).** Exécuter v0, lire le tableau de scores, puis travailler six
   leviers d'optimisation un par un, compteur en marche : **mise en cache des prompts · routage des
   modèles · sorties structurées et discipline de sortie · fusion des allers-retours + streaming ·
   parallélisme avec chauffe du cache · architecture à deux vitesses (Batch API).**
3. **Le sprint d'optimisation (parties 5–6).** Reconstruire le pipeline face à un classement
   noté — conditionné à la précision, donc rapide mais faux vaut zéro — vérifier sur un jeu de contrôle (holdout),
   et générer automatiquement la diapositive avant/après du comité de pilotage, avec les hypothèses explicites.

## Apprentissage principal
Comment faire passer une charge de travail IA de « ça marche en démo » à « défendable devant le comité de
pilotage » : mesurer d'abord, optimiser sous contrainte de précision et traduire l'économie des tokens
en économie de mission (coût de revient unitaire, respect du SLA, marge). Chaque levier correspond à une
conversation que vous aurez lors d'une vraie mission client.

**Notation :** `SCORE = 50 × (baseline $ / your $) + 50 × (baseline p50 / your p50)`, remis à zéro
si la précision passe sous 90 %. v0 est à l'indice 100. Publiez votre ligne de classement dans le chat de la
session ; une configuration solide dépasse 400.

> 💸 Budget : exécuter toutes les cellules coûte environ **2 à 4 $** d'utilisation de l'API — surtout à cause de
> la référence v0, délibérément gaspilleuse. Cela fait partie de la leçon.

---

## Comment exécuter

Travaillez l'exercice dans le dépôt — ne copiez pas de code depuis une fenêtre de chat. Première fois sur cette machine ? Depuis la racine du dépôt (le dossier qui contient `basecamp_setup.py`, et non `French-version`), exécutez une fois `python3 basecamp_setup.py` (Windows : `py basecamp_setup.py`) — le script installe tout et enregistre votre clé (voir [SETUP.md](../../SETUP.md)). Choisissez ensuite un environnement :

### VS Code / Cursor (recommandé)

1. **File → Open Folder** et sélectionnez la racine du dépôt — le dossier qui contient `basecamp_setup.py` (après décompression, vérifiez qu'il n'est pas imbriqué d'un niveau) — puis ouvrez le dossier de cet exercice (sous `French-version`) dans l'Explorateur.
2. Installez les extensions **Python** et **Jupyter** si on vous le propose.
3. Ouvrez [`Inference_Optimization.ipynb`](Inference_Optimization.ipynb) et choisissez le kernel **Anthropic Basecamp (.venv)** — exécutez les cellules avec **Shift+Enter** ou **Run All**. Le notebook est conçu pour supporter un **Run All** de bout en bout.
4. Vous préférez le terminal ? Exécutez-le d'une traite : `uv run python Inference_Optimization.py`.

### Claude Code (CLI)

Faites un `cd` dans ce dossier, puis exécutez le tout de bout en bout ou travaillez l'exercice en binôme avec Claude Code :

```bash
cd French-version/day2/02_inference-optimization
python3 Inference_Optimization.py     # run straight through
claude                                # …or work the exercise with Claude Code as your pair
```

### Claude Desktop

Gardez-le ouvert à côté comme binôme IA — demandez-lui d'expliquer une cellule, de déboguer une erreur ou de suggérer le prochain changement pendant que vous modifiez le code.

La cellule de mise en place lit votre clé dans le `.env` du dépôt (ou votre shell) et la vérifie par un appel API réel — ne collez jamais une clé dans une cellule.

---

## Fichiers

| Fichier | De quoi il s'agit |
|---|---|
| `Inference_Optimization.ipynb` | Le notebook de l'atelier (c'est celui à exécuter) |
| `Inference_Optimization.py` | Source au format jupytext percent, exécutable aussi comme simple script. Il est resté en anglais, contrairement au texte du notebook français. |
