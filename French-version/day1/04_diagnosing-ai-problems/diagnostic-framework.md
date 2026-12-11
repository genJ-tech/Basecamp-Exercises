# La boucle de diagnostic

Un cadre reproductible pour diagnostiquer n'importe quelle défaillance d'un système d'IA — d'un simple prompt cassé à un pipeline de cinquante agents.

*(Les consignes ci-dessous vous indiquent comment appliquer vous-même chaque étape à Meridian ; votre animateur ou animatrice présentera les réponses commentées à la fin de la session.)*

---

## Étape 1 — Symptôme
**Ce que le client rapporte, avec ses mots.**

Ne le reformulez pas encore. N'ajoutez pas votre interprétation. Notez exactement ce que le client dit ne pas aller, tel qu'il le dit.

*Chez Meridian :* avant toute chose, écrivez la plainte de Priya en une phrase simple, avec ses mots — pas les vôtres.

---

## Étape 2 — Hypothèses
**Ce que vous soupçonnez avant d'avoir vu les rouages.**

Obligez-vous à formuler au moins trois hypothèses à partir du seul symptôme. Ne vous précipitez pas sur les artefacts. Nommer des hypothèses avant de regarder vous engage sur une position — et vous apprend où vos réflexes de diagnostic sont forts ou faibles.

Hypothèses structurelles courantes :
- Échec de routage / de classification
- Description d'outil trop vague pour un usage fiable
- Voie d'escalade absente ou erronée
- Sous-agent qui affirme à tort avoir résolu
- Contexte qui n'atteint pas le modèle qui en a besoin
- Placement du cache qui casse les zones de prompt partagées

*Chez Meridian :* à partir du seul e-mail — avant d'ouvrir le moindre fichier — arrêtez trois hypothèses, tirées de la liste ci-dessus ou de votre cru. Notez-les ; vous les confronterez aux preuves à l'étape 3.

---

## Étape 3 — Preuves
**Ce que les artefacts confirment ou écartent.**

Pour tout système agentique, les trois premières choses à demander :
1. **Les system prompts** — qu'essaie de faire l'agent ?
2. **Les descriptions d'outils** — que voit le modèle et quand utiliserait-il chaque outil ?
3. **Les traces d'exécution** — que s'est-il réellement passé, étape par étape ?

Lisez chaque artefact à la lumière de vos hypothèses. Désignez la ligne précise qui confirme ou écarte chacune. « Le prompt a l'air bizarre » n'est pas une preuve — « la ligne 12 dit à l'agent de réessayer indéfiniment sans délai maximal » en est une.

*Chez Meridian :* lisez d'abord la trace, puis le prompt et la liste d'outils du coordinateur. Pour chaque hypothèse de l'étape 2, trouvez la ligne exacte qui la confirme ou la tue — et citez-la. Une hypothèse que vous ne pouvez rattacher à une ligne n'est pas encore confirmée.

---

## Étape 4 — Recommandation
**Une correction à la mesure de la véritable cause profonde.**

Pas « améliorer le prompt ». Ciblée : quel prompt, quelle ligne, quel changement, et pourquoi il empêcherait la défaillance précise que vous venez de diagnostiquer.

Si vous ne pouvez pas rédiger une recommandation qui désigne l'artefact et la ligne exacts, retournez à l'étape 3.

*Chez Meridian :* pour chaque cause profonde confirmée, écrivez la correction sous la forme : fichier → ligne → changement → défaillance évitée. Puis appliquez le changement et relancez le tableau de scores. L'étape 4 n'est terminée que lorsque le taux bouge.

---

## Aide-mémoire

| Étape | Question | Livrable |
|------|----------|--------|
| Symptôme | Que rapporte réellement le client ? | Énoncé du problème en langage clair |
| Hypothèses | Qu'est-ce qui pourrait le causer ? (3 minimum, avant les artefacts) | Liste d'hypothèses classées |
| Preuves | Quelle hypothèse chaque artefact confirme-t-il ou écarte-t-il ? | Preuves avec lignes citées, par hypothèse |
| Recommandation | Quel changement, dans quel fichier, empêche cette défaillance ? | Correction ciblée par cause profonde |

---

*Diagnostiquer les problèmes d'IA · Partner Basecamp, jour 1*
