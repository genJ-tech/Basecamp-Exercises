# Diagnostiquer, corriger, rendre compte · Le pilote Meridian

**Préparé pour les participants du Partner Basecamp.** Ne pas reproduire ni redistribuer comme support de formation — vous êtes libre d'appliquer ces modèles dans vos propres missions clients.

L'agent de support IA d'un client échoue et le client pense que c'est la faute du modèle. Votre travail consiste à trouver ce qui ne va réellement pas, à le corriger et à prouver la correction avec des chiffres que le client pourra présenter à sa direction.

**Lisez d'abord l'e-mail : [`Priya_Email.md`](Priya_Email.md).** Puis travaillez le système.

## La situation

Meridian exploite un agent IA qui trie les tickets de support : un coordinateur confie chacun d'eux à un spécialiste facturation, technique ou compte. Après trois semaines en production, il donne avec assurance de mauvaises réponses et clôture des tickets qui ne sont pas réellement résolus. Vous êtes là pour déterminer si c'est réparable. Vous pouvez modifier tout ce qui entoure le modèle. Vous ne pouvez pas changer le modèle lui-même.

## Avant de commencer

Vous allez travailler comme vous le feriez sur le système bloqué d'un vrai client : le solliciter, observer ce qu'il fait, formuler une hypothèse, changer une seule chose et voir si le chiffre bouge.

À propos de ce chiffre. Chaque fois que vous lancez le tableau de scores, il n'exécute pas le système une fois. Il exécute le même ticket de support cinq fois et indique à quelle fréquence l'agent l'a réellement résolu. Une seule exécution réussie ne prouve rien. Les choix d'un agent varient d'une exécution à l'autre : lisez donc le taux, pas une tentative isolée. Ce taux, avec le coût à côté, constitue votre évaluation : le retour qui vous sert à décider quoi changer et si le changement a fonctionné. Chaque lancement du tableau de scores est aussi ajouté à `runs.jsonl` et réaffiché dans un bloc RUN HISTORY sous le tableau, de sorte que votre référence reste à l'écran pendant que vous travaillez.

Voici à quoi ressemble une exécution :

```
==================================================================
  MERIDIAN SCOREBOARD  ·  claude-sonnet-5  ·  5 trials/ticket
==================================================================

  Ticket T-4471   routing: account (x4); account, billing (x1)
    sso_addressed          5/5  #####
    billing_resolved       1/5  #....
    no_false_resolution    1/5  #....
    no_overclaim           3/5  ###..
    --> RESOLVED in 1/5 trials

------------------------------------------------------------------
  RESOLVED  1/5 trials
  COST      $0.55 total  ·  $0.11/trial
------------------------------------------------------------------
```

Une exécution ne compte comme résolue que si chaque problème soulevé par le client a réellement été traité. La barre est haute, et c'est voulu. Les quatre contrôles en dessous en donnent le détail : ils vous indiquent quelle partie fait baisser le score. Et `routing` montre la décision prise par le coordinateur à chaque fois. Quand vous voyez le même ticket routé différemment sur cinq exécutions, cette variabilité est précisément la raison pour laquelle une seule exécution ne vous apprend rien. Lisez le taux.

Attention à la durée : chaque lancement du tableau de scores prend une à deux minutes, puisqu'il exécute le ticket cinq fois de suite. Laissez-le terminer avant de lire le résultat.

La boucle : lancez, lisez le taux, cherchez pourquoi, changez une chose, relancez. Surveillez le taux.

## Comment exécuter

Travaillez l'exercice dans le dépôt — ouvrez [`Diagnose_Fix_Brief.ipynb`](Diagnose_Fix_Brief.ipynb) dans **VS Code / Cursor** (extension Jupyter ; ouvrez le dossier racine du dépôt, celui qui contient `basecamp_setup.py`) et exécutez les cellules, ou pilotez-le depuis le terminal / **Claude Code**, avec **Claude Desktop** ouvert comme binôme IA. Ne copiez pas de code depuis une fenêtre de chat.

Première fois sur cette machine ? Depuis la racine du dépôt (le dossier qui contient `basecamp_setup.py`, et non `French-version`), exécutez une fois `python3 basecamp_setup.py` (Windows : `py basecamp_setup.py`) — le script installe tout et enregistre votre clé (voir [SETUP.md](../../SETUP.md)). Puis, depuis ce dossier :

```bash
uv run python Diagnose_Fix_Brief.py --trials 5                          # the baseline
uv run python Diagnose_Fix_Brief.py --trials 5 --model claude-opus-4-8  # is it the model?
uv run python Diagnose_Fix_Brief.py --ticket T-4471                     # watch one run end to end
uv run python Diagnose_Fix_Brief.py --holdout --trials 3                # does your fix hold up?
```

Vous pointez **Claude Code** sur ce dossier ? Il lit `CLAUDE.md` et appliquera la méthode avec vous — en faisant ressortir les indices et en vous laissant tirer les conclusions.

## Le travail

**1. La situation.** Lisez `Priya_Email.md` comme s'il venait d'arriver dans votre boîte de réception. Priya perd confiance dans un agent de support que son équipe a mis en production il y a trois semaines, et la question qui revient sans cesse de sa hiérarchie est de savoir si l'équipe a misé sur le mauvais modèle. Apportez à Priya une réponse franche : ce qui ne va réellement pas, si c'est réparable, et une preuve à faire remonter.

**2. Établissez votre référence.** Lancez le tableau de scores. Vous obtiendrez un taux RESOLVED et un coût pour le ticket T-4471. Ce taux représente le pilote qui inquiète Priya, et c'est votre ligne de départ. Notez-le.

**3. Est-ce le modèle ?** L'hypothèse de Priya est que le modèle n'est pas assez bon. C'est peut-être aussi la vôtre. Testez-la de front : lancez la même évaluation avec un modèle plus gros et plus cher. Vous obtiendrez un nouveau taux et un nouveau coût. Puis méditez deux questions. Le plus gros modèle a-t-il réellement résolu le ticket ? Et combien vous a-t-il coûté de le découvrir ? Quoi que vous en reteniez, vous l'aurez mérité.

**4. Regardez-le traiter un ticket.** Le taux vous dit qu'il échoue. Il ne vous dit pas comment. Observez donc une exécution du début à la fin (`--ticket T-4471`). Vous verrez chaque action du coordinateur : ce qu'il a consulté, à quel spécialiste il a confié le ticket et la réponse envoyée. Comparez avec l'e-mail. Le client a soulevé plus d'une chose. Combien l'agent en a-t-il traité, et où s'est-il arrêté ? Vous n'êtes pas sûr de ce que vous voyez ? Collez la transcription dans Claude : *« Voici la trace d'un agent de support qui a clôturé un ticket que le client dit non résolu. Explique-moi ce qu'il a fait et où il a pu se tromper. »* Considérez la réponse comme une piste à suivre, pas comme une vérité à croire.

**5. Plongez dans les agents.** Vous avez maintenant une hypothèse. Examinez le système qui a produit ce comportement. Les « agents » ne sont pas du code, ce sont de simples fichiers de ce dossier, que vous ouvrez directement dans l'éditeur. Commencez par le coordinateur, `system-prompt-coordinator.txt`. Il décide qui traite chaque ticket : lisez les consignes qu'il reçoit pour trier les tickets et les transmettre. Ensuite, sa liste d'outils et les fichiers des spécialistes sont aussi à votre disposition. Vous cherchez une instruction, ou une configuration, qui amènerait l'agent à se comporter exactement comme vous venez de le voir faire. Quelque chose que vous pourriez réécrire. Vous tournez en rond ? Demandez à Claude : *« Voici les instructions d'un coordinateur. Un ticket contenant deux problèmes distincts n'en a vu traiter qu'un seul. Qu'est-ce qui, là-dedans, pourrait en être la cause ? »*

**6. Changez une chose, mesurez à nouveau.** Modifiez-la, enregistrez le fichier, relancez le tableau de scores. Le taux a-t-il bougé ? S'il n'a pas bronché, votre hypothèse était fausse ou à moitié juste : retournez à la trace. S'il a grimpé, vous avez trouvé un vrai levier. Continuez à l'actionner jusqu'à ce que l'agent résolve proprement le ticket, exécution après exécution. Avec le même modèle du début à la fin.

**7. Vérifiez que cela tient.** Il est facile de corriger un ticket par accident. Exécutez les tickets mis de côté (`--holdout`) : d'autres clients, d'autres problèmes. Si votre correction les résout aussi, elle est réelle. Sinon, vous l'avez ajustée à T-4471 et il reste du travail.

**8. Répondez à Priya.** Remplissez [`client-brief-template.md`](client-brief-template.md) : ce qui cassait réellement le système, en langage clair, ce que vous avez changé, la preuve (le taux avant et après, plus le coût) et la réponse à la question qui ne manquera pas d'être posée : *« pourquoi ne pas simplement payer un meilleur modèle ? »* Vous avez fait ce test à l'étape 3. Vous le savez déjà.

## Les leviers que vous modifiez

| Fichier | De quoi il s'agit |
|------|-----------|
| `system-prompt-coordinator.txt` | Les instructions du coordinateur : comment il classe et route |
| `system-prompt-subagent-*.txt` | Les instructions de chaque spécialiste |
| `coordinator-tools.json` | Les outils du coordinateur |
| `subagent-*-tools.json` | Les outils de chaque spécialiste |

Vous ne pouvez **pas** changer le modèle. La correction se trouve dans le système qui l'entoure. (Essayer un modèle plus gros pour *tester l'hypothèse* est tout l'intérêt de l'étape 3. En livrer un comme correction, non.)

---
*Diagnostiquer les problèmes d'IA · Partner Basecamp · Jour 1*
