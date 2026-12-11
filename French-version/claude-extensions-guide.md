# Étendre Claude : outils, MCP, skills, sous-agents, workflows, hooks, plugins

Un guide rapide des façons d'étendre Claude : ce qu'est chacune, comment elles s'articulent et quand les utiliser.

Source principale : [Extend Claude Code](https://code.claude.com/docs/en/features-overview.md), la page de comparaison d'Anthropic. Les expressions citées proviennent de la documentation officielle et sont laissées en anglais.

---

## 1. En bref

- **Outils et MCP :** ce que Claude *peut faire* (accès à des systèmes)
- **Skills et CLAUDE.md :** ce que Claude *sait* (instructions et contexte)
- **Hooks :** ce qui *arrive toujours* (exécuté par le harness, non décidé par Claude)
- **Sous-agents et workflows :** *qui fait le travail* (un assistant, ou plusieurs)
- **Plugins :** la façon de *regrouper et partager* tout ce qui précède

---

## 2. Ce qu'est chaque élément

| Élément | De quoi il s'agit | Source |
|---|---|---|
| **Outils** | Des fonctions que Claude peut appeler. Claude Code a des outils intégrés (lire et modifier des fichiers, chercher, exécuter des commandes, utiliser le web). Avec l'API, vous définissez vos propres outils. Tout le reste de ce guide repose sur les outils. | [Tool use](https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview.md) |
| **MCP** | Un standard ouvert qui connecte Claude à des outils, bases de données et API externes, comme Slack, Gmail, Notion ou vos propres systèmes. | [MCP](https://code.claude.com/docs/en/mcp.md) |
| **Skill** | Un fichier `SKILL.md` d'instructions, avec éventuellement des scripts et des fichiers de référence. Seule la description du skill est dans le contexte tant que Claude ne le juge pas pertinent ou que vous ne le lancez pas avec `/name`. | [Skills](https://code.claude.com/docs/en/skills.md) |
| **Commande slash** | Un prompt que vous déclenchez en tapant `/name`. Les commandes personnalisées ont été *"merged into skills"* : `.claude/commands/x.md` et `.claude/skills/x/SKILL.md` créent toutes deux `/x`. | [Commands](https://code.claude.com/docs/en/commands.md) |
| **CLAUDE.md / mémoire** | *"Persistent context loaded every conversation."* Anthropic la décrit comme du *contexte, pas une configuration imposée*. | [Memory](https://code.claude.com/docs/en/memory.md) |
| **Sous-agent** | Un Claude distinct qui prend en charge une tâche dans sa propre fenêtre de contexte et ne renvoie que le résultat. | [Subagents](https://code.claude.com/docs/en/sub-agents.md) |
| **Workflow** (Claude Code) | *"A JavaScript script that orchestrates many subagents at once."* Le script détient le plan : par exemple déployer en parallèle, vérifier, puis fusionner. | [Workflows](https://code.claude.com/docs/en/workflows.md) |
| **Hook** | Une commande que le harness exécute à des moments du cycle de vie (avant ou après un appel d'outil, à l'arrêt, etc.). Il vous donne un *"deterministic control"*. | [Hooks](https://code.claude.com/docs/en/hooks-guide.md) |
| **Plugin** | *"A directory of skills, agents, hooks, MCP servers, or other components that Claude Code installs and loads as one unit."* | [Plugins](https://code.claude.com/docs/en/plugins/overview.md) |

---

## 3. La place des plugins

Un plugin ne donne à lui seul aucune nouvelle capacité à Claude. C'est un moyen de regrouper les autres éléments et de les partager.

```
my-plugin/
├── skills/        → how to do things
├── agents/        → specialized subagents
├── hooks/         → things that always run
├── .mcp.json      → connections to outside systems
└── commands/      → slash commands
```

- Sans plugins, vous copieriez à la main chaque skill, configuration de hook et réglage MCP sur la machine ou le dépôt de chaque personne.
- Avec un plugin, on l'installe une fois (généralement depuis une marketplace) et on obtient toute la configuration d'un bloc, versionnée.
- La documentation précise que les skills, sous-agents, hooks et MCP *"all work on their own, without a plugin."* Vous n'avez donc pas besoin d'un plugin pour commencer. Regroupez-les quand vous avez quelque chose qui mérite d'être partagé.

**Exemple :** un plugin « petite entreprise » peut livrer des dizaines de skills (relance de factures, préparation de la paie, etc.) avec les connecteurs MCP dont ils dépendent (QuickBooks, Gmail, Stripe). L'équipe l'installe une fois et dispose de tout.

---

## 4. Le degré de déterminisme de chacun

Une idée reçue veut que les skills soient l'option « déterministe ». Ce n'est pas le cas.

```
More flexible  ◄────────────────────────────────────────────►  More deterministic
  CLAUDE.md        Skill            Subagent       Workflow           Hook
  (context)    (instructions    (Claude runs   (code runs the    (code, every
               Claude reads)     a side task)   agents; each       time, no
                                                agent's work is    model choice)
                                                still model
                                                output)
```

- **Skill :** Claude décide *s'il* le charge et *comment* le suivre. Le modèle détient le plan.
- **Workflow :** le script détient le plan. La structure s'exécute de la même façon à chaque fois ; pas le travail à l'intérieur de chaque étape.
- **Hook :** entièrement déterministe. Si quelque chose doit arriver sans aucune exception, utilisez un hook.

### Skills et workflows

Ils se complètent. Chaque agent d'un workflow peut charger un skill pour savoir *comment* accomplir son étape, tandis que le script décide *quand et où* chaque étape s'exécute. Un skill peut aussi lancer un workflow quand une tâche devient assez grosse.

**Règle empirique :** commencez par un skill. Passez à un workflow quand un seul agent ne peut pas porter tout le travail, ou quand le travail exige la même structure à chaque exécution.

---

## 5. Quand utiliser chacun

| Utilisez… | Quand… | Évitez-le quand… |
|---|---|---|
| **Outils** | Vous construisez sur l'API et Claude doit *agir*, pas seulement répondre. | Claude Code dispose déjà d'un outil intégré ou d'un serveur MCP pour la tâche. |
| **MCP** | Claude doit accéder à un système qu'il ne peut pas atteindre. L'indice donné par la documentation : *"you find yourself copying data into chat from another tool."* | Claude a déjà l'accès, et ce qui lui manque est le bon *processus*. C'est un skill. |
| **Skill** | *"You keep pasting the same instructions, checklist, or multi-step procedure into chat."* | Cela vaut pour toutes les conversations (utilisez CLAUDE.md), ou doit arriver à chaque fois (utilisez un hook). |
| **Commande slash** | Vous voulez déclencher à la main un prompt enregistré. Écrivez-le désormais comme un skill. | Claude devrait le prendre en compte automatiquement. Écrivez plutôt un skill avec une bonne description. |
| **CLAUDE.md** | Vous avez des conventions de projet du type « toujours faire X » et un contexte valables pour chaque session. | Les instructions sont longues ou ne comptent que parfois (utilisez un skill), ou doivent être imposées (utilisez un hook). |
| **Sous-agent** | *"A side task would flood your main conversation with search results, logs, or file contents you won't reference again."* | La tâche demande des allers-retours avec vous. Gardez-la dans la conversation principale. |
| **Workflow** | *"A task needs more agents than one conversation can coordinate."* De gros travaux parallélisables qui doivent se dérouler de la même façon à chaque fois. | Un seul agent peut s'en charger. Les workflows coûtent plus cher : optez-y délibérément. |
| **Hook** | Cela doit arriver *"the same way every time and doesn't need Claude to think"* : lint après les modifications, blocage de commandes dangereuses, envoi de notifications. | L'étape exige du jugement ou du contexte. Utilisez un skill. |
| **Plugin** | Vous voulez *"several skills, subagents, hooks, or MCP servers packaged as one unit"* à partager avec une équipe ou la communauté. | Vous n'avez qu'un skill pour vous. Placez-le dans `.claude/skills/`. |

---

## 6. Parcours de décision

1. Claude a-t-il besoin d'accéder à un nouveau système ? Utilisez **MCP**, ou des **outils** si vous êtes sur l'API.
2. Claude doit-il connaître *votre processus* ? Écrivez un **skill**.
3. Cela doit-il s'appliquer à chaque session ? Mettez-le dans **CLAUDE.md**.
4. Cela doit-il arriver à chaque fois, sans exception ? Ajoutez un **hook**.
5. Une tâche annexe encombrerait-elle la conversation ? Utilisez un **sous-agent**.
6. Le travail demande-t-il de nombreux agents suivant une structure fixe ? Utilisez un **workflow**.
7. Voulez-vous partager toute la configuration ? Regroupez-la dans un **plugin**.

---

## Une remarque sur le mot « workflow »

Le mot « workflow » désigne deux choses différentes :

- **Le « dynamic workflow » de Claude Code :** le script multi-sous-agents décrit ci-dessus.
- **[Building Effective Agents](https://www.anthropic.com/engineering/building-effective-agents) :** ici, les « workflows » sont des *"systems where LLMs and tools are orchestrated through predefined code paths,"* par opposition aux **agents**, où *"LLMs dynamically direct their own processes and tool usage."* La recommandation est de trouver *"the simplest solution possible, and only [increase] complexity when needed."*

Les deux idées se ressemblent (dans les deux cas, le code détient le plan), mais aucun document d'Anthropic ne les relie : traitez-les comme des termes distincts.
