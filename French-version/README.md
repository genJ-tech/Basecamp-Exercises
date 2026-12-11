# Partner Basecamp · Supports de session

**Préparé pour les participants du Partner Basecamp.** Ne pas reproduire ni redistribuer comme support de formation — vous êtes libre d'appliquer ces modèles dans vos propres missions clients.

> [!NOTE]
> **Version française.** Seuls les textes sont traduits : le code, les prompts et les données restent en anglais. L'installation reste celle de la racine du dépôt (le dossier parent de `French-version`) : même `.venv`, même `.env`, même kernel.

Ce dépôt contient tous les notebooks et fichiers associés aux sessions du Partner Basecamp. Les supports sont organisés par jour et par session, dans l'ordre de déroulement.

> [!IMPORTANT]
> **L'installation tient en une commande.** Dans un terminal à la racine du dépôt (le dossier qui contient `basecamp_setup.py`, et non `French-version`), exécutez :
>
> ```bash
> python3 basecamp_setup.py        # macOS / Linux
> py basecamp_setup.py             # Windows (or: python basecamp_setup.py)
> ```
>
> Suivez les invites : le script installe tout, demande votre clé et vérifie votre connexion. Il n'y a rien d'autre à installer à la main.
>
> **Vous utilisez un assistant de programmation IA ?** Demandez-lui de « set up this repo ». [AGENTS.md](../AGENTS.md) lui indique d'ouvrir ce script dans une fenêtre de terminal, où vous collez vous-même votre clé.

**Agents IA :** vos instructions pour ce dépôt se trouvent dans [AGENTS.md](../AGENTS.md) (Claude Code les charge via [CLAUDE.md](../CLAUDE.md)). Lisez-le avant d'installer ou d'exécuter quoi que ce soit.

---

## Comment télécharger

### Option A — Télécharger en ZIP (sans Git)
1. Cliquez sur le bouton vert **Code** en haut à droite de la page.
2. Sélectionnez **Download ZIP**.
3. Décompressez le fichier sur votre ordinateur — vous obtenez un dossier `Basecamp-Exercises-main` avec tout à l'intérieur.
   Certains outils de décompression l'imbriquent d'un niveau (`Basecamp-Exercises-main/Basecamp-Exercises-main/`).
   Le dossier voulu est celui qui **contient directement `day1`, `day2` et `basecamp_setup.py`** :
   c'est la *racine du dépôt* à laquelle la suite de ces instructions fait référence.

### Option B — Cloner avec Git
```bash
git clone https://github.com/victorsteeb/Basecamp-Exercises.git
```

---

> ### ⚠️ Exécutez les exercices en local — pas dans OneDrive, Dropbox ou iCloud Drive
>
> Ces exercices s'exécutent **sur votre machine** : un environnement Python local, des fichiers locaux, un
> dépôt Git local. Les dossiers synchronisés dans le cloud ne sont pas des dossiers locaux ordinaires, et y placer les exercices
> les cassera. Décompressez ou clonez plutôt dans un emplacement simple — `C:\dev\`, `~/projects/`,
> votre Bureau.
>
> La raison est concrète, ce n'est pas qu'une précaution. Avec les **fichiers à la demande** de OneDrive, vos
> fichiers peuvent ne pas être réellement sur le disque — ce sont des espaces réservés téléchargés à l'ouverture.
> Un notebook qui semble normal dans l'Explorateur peut être lu tronqué, et l'enregistrer par-dessus
> détruit silencieusement le vrai contenu. De plus, la synchronisation entre en conflit avec ce que
> crée l'installation : elle verrouille les milliers de petits fichiers de `.venv` en pleine installation, et elle peut carrément corrompre
> un dossier `.git` — les outils de Microsoft eux-mêmes mettent en garde contre précisément cela.
>
> Un dernier point à connaître : votre clé API se trouve dans un `.env` ignoré par git. `.gitignore` la tient
> hors de Git. Il ne fait **rien** pour empêcher OneDrive de l'envoyer vers le stockage cloud de l'entreprise.
>
> **Déjà décompressé dans OneDrive ?** Déplacez le dossier dans un emplacement local, supprimez `.venv` et
> refaites l'installation. N'essayez pas de le réparer sur place.

---

## Contenu

### Jour 1
| Dossier | Session | Type |
|--------|---------|------|
| `day1/01_claude-code-workshop` | Atelier Claude Code | Guide hors ligne |
| `day1/02_developer-platform` | Developer Platform | Atelier pas à pas |
| `day1/03_prompt-rescue` | Sauvetage de prompt | Atelier pas à pas |
| `day1/04_diagnosing-ai-problems` | Diagnostiquer les problèmes d'IA | Supports de session |

### Jour 2
| Dossier | Session | Type |
|--------|---------|------|
| `day2/01_evals` | Évaluations | Atelier pas à pas |
| `day2/02_inference-optimization` | Optimisation de l'inférence | Atelier pas à pas |

Chaque dossier a son propre README avec la description de l'exercice et les instructions d'exécution pas à pas.

---

## Clé API
Il vous faut une clé pour tous les ateliers : une clé API Anthropic, une clé API Amazon Bedrock ou une clé pour la passerelle de votre entreprise. Le script d'installation (ci-dessous) la demande et l'enregistre dans un **`.env`** ignoré par git à la racine du dépôt. La cellule de mise en place de chaque notebook la lit à cet endroit et affiche une bannière verte **✓ verified** quand vous êtes connecté. La clé reste dans `.env`, jamais dans une cellule de notebook (les notebooks ont tendance à finir dans des dépôts clients), et un seul `.env` sert à tous les exercices.

---

## Où exécuter
Ces ateliers sont conçus pour s'exécuter dans vos propres outils, pas dans un brouillon de navigateur — et jamais en collant du code depuis une fenêtre de chat :

- **VS Code / Cursor** — ouvrez le dossier, puis le notebook (extension Jupyter), ou exécutez le `.py` dans le terminal.
- **Claude Code (CLI)** — `claude` dans le dépôt : exécutez le `.py`, ou travaillez l'exercice en binôme avec Claude Code.
- **Claude Desktop** — gardez-le ouvert à côté, comme binôme IA pour les concepts et le débogage.

Le README de chaque session donne les étapes exactes.

---

## Installation et dépannage

1. **Ouvrez la racine du dépôt dans VS Code :** **File → Open Folder** et choisissez le dossier qui contient directement `day1`, `day2` et `basecamp_setup.py` (voir « Comment télécharger » si la décompression a créé un dossier imbriqué). Ni un dossier parent, ni un dossier d'exercice.
2. **Lancez l'installation une fois :** ouvrez **Terminal → New Terminal** (il démarre à la racine du dépôt) et exécutez :

```bash
python3 basecamp_setup.py        # macOS / Linux
py basecamp_setup.py             # Windows — or: python basecamp_setup.py if py isn't found
```

Le script installe [uv](https://docs.astral.sh/uv/) si nécessaire, crée `.venv` avec tout ce qu'utilisent les exercices, enregistre le kernel **Anthropic Basecamp (.venv)**, demande votre clé et vérifie la connexion. Le Python de votre système n'est jamais modifié et aucun droit administrateur n'est requis. Si vous bloquez, **[SETUP.md](SETUP.md)** est la page de dépannage — elle couvre le piège du « mauvais kernel » dans VS Code, les proxys d'entreprise et les clés Bedrock ou de passerelle.

Consultez [SETUP.md](SETUP.md) pour le dépannage, les clés Bedrock et de passerelle, et [les étapes d'installation manuelle](SETUP.md#si-vous-préférez-exécuter-les-étapes-à-la-main).
