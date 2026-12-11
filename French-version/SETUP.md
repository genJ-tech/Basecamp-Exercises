# Installation et dépannage

**Préparé pour les participants du Partner Basecamp.** Ne pas reproduire ni redistribuer comme support de formation — vous êtes libre d'appliquer ces modèles dans vos propres missions clients.

Une seule page pour faire tourner les notebooks du Basecamp sur n'importe quel ordinateur portable — y compris
un poste d'entreprise verrouillé.

> [!IMPORTANT]
> **L'installation tient en une commande.** Dans un terminal à la racine du dépôt (le dossier qui contient `basecamp_setup.py`, et non `French-version`), exécutez :
>
> ```bash
> python3 basecamp_setup.py        # macOS / Linux
> py basecamp_setup.py             # Windows (or: python basecamp_setup.py)
> ```
>
> Suivez les invites. Tout ce qui suit explique ce que fait le script et comment régler les rares problèmes qu'il ne peut pas résoudre.
>
> **Vous utilisez un assistant de programmation IA ?** Demandez-lui de « set up this repo ». [AGENTS.md](../AGENTS.md) lui indique d'ouvrir ce script dans une fenêtre de terminal, où vous collez vous-même votre clé.

---

## Lancer l'installation

**D'abord, ouvrez la racine du dépôt dans VS Code :** **File → Open Folder** et choisissez le dossier qui contient directement `day1`, `day2` et `basecamp_setup.py`. Si vous avez téléchargé un ZIP, vérifiez que vous n'êtes pas un niveau trop haut : certains outils créent un `Basecamp-Exercises-main/Basecamp-Exercises-main/` imbriqué, et c'est le dossier intérieur qu'il vous faut. Ouvrez la racine du dépôt elle-même, ni un dossier parent ni un dossier d'exercice, pour que VS Code trouve l'environnement Python des exercices.

Ouvrez ensuite un terminal à cet endroit (**Terminal → New Terminal**) et exécutez la commande ci-dessus. Le script vous guide
de bout en bout :

1. **Installe [uv](https://docs.astral.sh/uv/)** si vous ne l'avez pas (il demande d'abord). uv
   gère les paquets Python des exercices.
2. **Demande votre clé** et l'enregistre dans `.env` à la racine du dépôt, fichier
   ignoré par git, donc jamais commité. Il reconnaît ce que vous collez :
   - une **clé API Anthropic** (`sk-ant-…`) : rien d'autre à répondre.
   - une **clé API Amazon Bedrock** : il demande votre région AWS.
   - **toute autre chose** est traitée comme une **clé de passerelle d'entreprise** : il demande l'URL de la passerelle
     et le préfixe des identifiants de modèle (appuyez sur Entrée pour accepter `bedrock.anthropic.`).
3. **Crée `.venv`** et y installe tout ce dont les exercices ont besoin (`uv sync`). Le Python
   de votre système n'est jamais modifié.
4. **Enregistre le kernel « Anthropic Basecamp (.venv) »** pour VS Code et Jupyter, et configure VS Code pour
   utiliser `.venv` dans ce dossier.
5. **Teste les certificats** de votre point d'accès Claude et, seulement si la machine en a besoin, enregistre
   le réglage qui fonctionne dans `.env` (voir [erreurs de certificat](#proxy-dentreprise-pypi-bloqué-ou-erreurs-de-certificat)).
6. **Vérifie votre connexion** par un appel réel à Claude.

Ouvrez ensuite n'importe quel notebook. Si VS Code n'a pas déjà choisi le kernel, cliquez sur le nom du kernel
(en haut à droite) et choisissez **Anthropic Basecamp (.venv)**. Exécutez la cellule de mise en place ; une bannière verte **✓ verified**
signifie que vous êtes connecté.

Relancez le script à tout moment, par exemple pour changer de clé. Il conserve ce qui est déjà fait.

---

## Utiliser une clé Amazon Bedrock

Les exercices fonctionnent avec une clé API Anthropic ou une clé Amazon Bedrock — la cellule de mise en place
détecte laquelle vous avez et se connecte en conséquence. Vous ne modifiez aucun code
d'exercice ; seuls les identifiants changent.

`basecamp_setup.py` reconnaît une clé API Bedrock et demande votre région. Pour la configurer à la
main, placez **ces deux** lignes dans votre `.env` (ou exportez-les dans votre shell), et
commentez ou supprimez la ligne `ANTHROPIC_API_KEY` :

```
# ANTHROPIC_API_KEY=paste-your-key-here
AWS_BEARER_TOKEN_BEDROCK=<your Bedrock API key>
AWS_REGION=us-east-1
```

`AWS_REGION` est obligatoire — Bedrock n'a pas de valeur par défaut. Utilisez la région dans laquelle vos modèles Claude sont
activés. À la connexion, une bannière verte nomme le fournisseur et la région :
**"✓ Bedrock key verified (us-east-1) — you're connected to Claude as
anthropic.claude-sonnet-5."**

Deux choses à savoir :

- **L'accès aux modèles dépend du compte *et* de la région.** Une clé valide peut tout de même échouer avec
  « model isn't available to you in `<region>` » — cela signifie que le modèle n'est pas activé pour
  votre compte à cet endroit. Activez-le dans la console Bedrock sous **Model access**, ou changez
  `AWS_REGION` pour une région où il l'est. La cellule de mise en place le vérifie d'emblée : vous le découvrez
  à l'installation plutôt que quatre cellules plus loin.
- **Les identifiants de modèle diffèrent.** Bedrock les préfixe (`anthropic.claude-sonnet-5`) ;
  l'API Anthropic utilise l'identifiant nu (`claude-sonnet-5`). Les notebooks gèrent cela pour vous
  via les variables `MODEL` / `FAST_MODEL` / `BIG_MODEL` que définit la cellule de mise en place — utilisez-les
  plutôt que d'écrire un identifiant en dur, et votre code fonctionnera avec les deux.

**Si les deux identifiants sont définis, la clé API Anthropic l'emporte.** Pour forcer la voie Bedrock,
supprimez ou commentez `ANTHROPIC_API_KEY`.

**Un exercice diffère sur Bedrock :** l'optimisation de l'inférence du jour 2 présente la
Batch API, un point d'accès de l'API Anthropic que Bedrock n'expose pas. Le notebook
le détecte, construit et affiche les requêtes du lot, et n'ignore que la soumission réelle —
le modèle de coût qui suit est le véritable objet pédagogique et n'est pas affecté. (Bedrock a
son propre produit d'inférence par lots, avec une API différente.)

---

## Passer par une passerelle ou un proxy d'entreprise

Certaines entreprises placent une passerelle devant Claude, souvent un proxy devant Bedrock. Si c'est le cas de la
vôtre, l'équipe qui gère la passerelle vous donne une clé et une adresse, parfois un préfixe d'identifiant de modèle.
`basecamp_setup.py` reconnaît une clé non standard et demande les deux autres. À la main, le
`.env` ressemble à ceci :

```
ANTHROPIC_API_KEY=<the key your gateway issued>
ANTHROPIC_BASE_URL=https://your-gateway.example.com
ANTHROPIC_MODEL_PREFIX=bedrock.anthropic.     # only if the gateway expects one
```

- **La clé n'a pas à commencer par `sk-ant-`.** Les clés émises par une passerelle ont d'autres formats.
- **`ANTHROPIC_BASE_URL` fait passer chaque appel par la passerelle.** Cela fonctionne avec l'un ou l'autre
  identifiant : une `ANTHROPIC_API_KEY` comme ci-dessus, ou `AWS_BEARER_TOKEN_BEDROCK` pour une passerelle
  devant Bedrock Mantle (`AWS_REGION` est alors facultatif).
- **`ANTHROPIC_MODEL_PREFIX` remplace le préfixe par défaut.** Avec la ligne ci-dessus, `MODEL`
  devient `bedrock.anthropic.claude-sonnet-5`. Omettez-la si la passerelle accepte les identifiants nus.
- **En cas d'échec avec « doesn't know model … »**, le préfixe est erroné. Demandez à l'équipe de la passerelle
  le format exact des identifiants de modèle. **Si aucune connexion n'est possible**, vérifiez que vous êtes sur le
  VPN ou le réseau qu'exige la passerelle.

À la connexion s'affiche **"✓ Gateway key verified via https://… — you're connected
to Claude as bedrock.anthropic.claude-sonnet-5."** Comme sur Bedrock, l'optimisation de l'inférence
n'ignore que la soumission réelle à la Batch API quand vous passez par une passerelle.

---

## Problèmes courants

### « 📦 Packages missing » à l'exécution d'un notebook
Le notebook n'utilise pas le kernel Basecamp, il ne voit donc pas les paquets de `.venv`. Dans
le notebook ouvert, cliquez sur le nom du kernel (en haut à droite) → **Select Another Kernel** → choisissez
**Anthropic Basecamp (.venv)** (sous Jupyter Kernels, ou l'entrée `.venv` sous Python
Environments). Absent de la liste ? Vérifiez que VS Code a bien ouvert la racine du dépôt (le dossier qui contient directement `day1`, `day2` et `basecamp_setup.py`),
lancez le script d'installation, puis **Developer: Reload Window** et regardez à nouveau.

### uv ne s'installe pas
Le script essaie l'installateur officiel, puis winget (Windows), puis pip, mais un réseau d'entreprise
peut bloquer les trois. Installez uv autrement, puis relancez le script d'installation :
- macOS : `brew install uv`
- Windows : `winget install --id=astral-sh.uv -e`
- Autre : [docs.astral.sh/uv/getting-started/installation](https://docs.astral.sh/uv/getting-started/installation/)

### « Couldn't reach … » ou un dépassement de délai
Le point d'accès n'a pas répondu en quelques secondes : c'est le réseau qui bloque, pas votre clé.
Pour une passerelle d'entreprise, vérifiez que vous êtes sur le VPN de l'entreprise ; si c'est le cas, passez sur le partage
de connexion de votre téléphone, gardez le VPN actif et réessayez. Pour l'API Anthropic ou Bedrock, le réseau
que vous utilisez les bloque peut-être : passez sur le partage de connexion de votre téléphone. Pendant l'installation, le script attend
que vous changiez de réseau et appuyiez sur Entrée, puis réessaie.

### Proxy d'entreprise, PyPI bloqué ou erreurs de certificat
- **Derrière un proxy :** définissez-le avant de lancer le script.
  ```bash
  export HTTPS_PROXY=http://user:pass@proxy.company.com:8080      # macOS / Linux
  python3 basecamp_setup.py
  ```
  ```powershell
  $env:HTTPS_PROXY="http://user:pass@proxy.company.com:8080"     # Windows PowerShell
  py basecamp_setup.py
  ```
- **Erreurs de certificat :** les réseaux qui inspectent le trafic HTTPS le resignent avec un certificat
  d'entreprise, auquel le magasin de certificats de votre système fait confiance. Parfois,
  `SSL_CERT_FILE` est défini sur la machine et pointe vers un ensemble de certificats incomplet,
  et les outils Python font confiance à ce fichier. Le script gère les deux cas, pour les
  exercices uniquement (les réglages de votre shell et de votre système ne sont jamais modifiés) :
  - **Installation des paquets :** si un téléchargement échoue à cause d'un certificat, il réessaie avec le magasin
    de certificats du système, en mettant `SSL_CERT_FILE` de côté pour cette installation.
  - **Notebooks :** il teste quels certificats atteignent votre point d'accès Claude et, si le réglage par
    défaut échoue, enregistre celui qui fonctionne dans `.env` sous `BASECAMP_TLS`. La cellule de mise en place
    l'utilise, et sa bannière verte l'indique.

  Si un notebook signale plus tard une erreur de certificat (après un changement de réseau, ou après une mise à jour
  de vos certificats par le service informatique), retestez sans refaire toute l'installation :
  ```bash
  python3 basecamp_setup.py --check-tls     # macOS / Linux
  py basecamp_setup.py --check-tls          # Windows
  ```
- **PyPI entièrement bloqué :** demandez au service informatique le miroir de paquets interne et pointez uv dessus :
  `UV_DEFAULT_INDEX=https://<your-mirror>/simple python3 basecamp_setup.py` (macOS / Linux) ou
  `$env:UV_DEFAULT_INDEX="https://<your-mirror>/simple"; py basecamp_setup.py` (Windows PowerShell)

### Pas de droits administrateur
Vous n'en avez pas besoin. uv s'installe dans votre dossier personnel et `.venv` se trouve dans le dépôt, les deux
vous appartiennent.

### « Je n'ai pas Python » / mauvaise version
Il faut Python 3.8 ou plus récent pour lancer le script ; vérifiez avec `python3 --version` (Windows :
`py --version`). Les
exercices eux-mêmes exigent 3.10+, et si votre Python est plus ancien, uv en télécharge automatiquement un adapté
pour `.venv` (sauf si votre réseau bloque cela aussi). Pas de Python du tout ? Installez-le
depuis [python.org](https://www.python.org/downloads/) ou le portail logiciel de votre entreprise,
puis rouvrez le terminal.

### Clé API
Votre clé se trouve dans `.env` à la racine du dépôt, jamais dans une cellule de notebook (les notebooks ont tendance
à finir dans des dépôts clients). `basecamp_setup.py` l'écrit pour vous ; pour la modifier à la main, copiez
`.env.example` vers `.env` et remplissez une des options. Après toute modification, relancez simplement la cellule
de mise en place du notebook : elle relit `.env` à chaque fois, sans redémarrage du kernel. Une valeur exportée
dans votre shell l'emporte sur `.env`. Une clé API Anthropic commence par `sk-ant-` ; une clé émise par une passerelle
pas forcément.

---

## Toujours bloqué ?
Lisez la bannière de la cellule de mise en place : chaque échec indique une prochaine étape précise plutôt qu'une
trace brute. Relancer le script d'installation résout la plupart des problèmes, car il
revérifie chaque étape et vous dit laquelle échoue.

---

## Si vous préférez exécuter les étapes à la main

Le script est la voie recommandée. Si vous préférez tout faire vous-même, voici les mêmes
étapes, avec uv à la place de l'ancien `python -m venv` + `pip install`. Exécutez-les depuis la racine
du dépôt.

1. **Installez uv** (voir [uv ne s'installe pas](#uv-ne-sinstalle-pas) si c'est bloqué) :
   ```bash
   curl -LsSf https://astral.sh/uv/install.sh | sh                        # macOS / Linux
   ```
   ```powershell
   powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"   # Windows
   ```
   Ouvrez ensuite un nouveau terminal pour que `uv` soit dans votre PATH.
2. **Créez `.venv` et installez les paquets :** cela remplace `python -m venv .venv` et
   `pip install -r requirements.txt`. uv lit `pyproject.toml` et télécharge Python 3.10+
   pour `.venv` si le vôtre est plus ancien.
   ```bash
   uv sync
   ```
3. **Enregistrez le kernel** pour que VS Code et Jupyter le proposent :
   ```bash
   uv run python -m ipykernel install --user --name basecamp-exercises --display-name "Anthropic Basecamp (.venv)"
   ```
4. **Ajoutez votre clé :** copiez le modèle et remplissez une des options (clé API Anthropic, clé
   Bedrock ou clé de passerelle, comme décrit dans le fichier) :
   ```bash
   cp .env.example .env          # macOS / Linux
   copy .env.example .env        # Windows
   ```
5. **Vérifiez votre connexion :**
   ```bash
   uv run python -c "import basecamp_setup; basecamp_setup.connect()"
   ```
   Une ligne commençant par ✓ signifie que vous êtes connecté. En cas d'erreur de certificat, exécutez
   `uv run python basecamp_setup.py --check-tls`, puis vérifiez à nouveau.

Inutile d'activer `.venv` : `uv run` l'utilise automatiquement. Si vous voulez tout de même l'activer
dans votre shell, exécutez `source .venv/bin/activate` (macOS / Linux) ou
`.venv\Scripts\activate` (Windows). Dans VS Code, ouvrez un notebook et choisissez
**Anthropic Basecamp (.venv)** comme kernel.
