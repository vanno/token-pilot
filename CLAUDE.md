# CLAUDE.md

## Signalement à Agent Manager

Dans une session cloud, les hooks ne se déclenchent pas toujours (fils de
projet) : la session se signale elle-même, **jamais par un appel à part**
(chaque appel relit tout le contexte). Joindre `start` au premier appel
d'outil utile de la réponse, `end` au dernier, dans la même commande ou en
parallèle. Une réponse sans outil ne se signale pas.

```bash
node .claude/hooks/agent-manager-report.mjs start "<la demande en une ligne>"
node .claude/hooks/agent-manager-report.mjs end "<le résultat en une ligne>"
```

Le script ne fait rien hors du cloud et rend toujours 0. Il n'affiche
que ce qu'Agent Manager répond : une consigne ou des tâches, sous « Agent
Manager : ». Une consigne affichée se traite dans la réponse en cours ; sans
affichage, ne pas commenter son résultat. Jamais de secret, de jeton ni de
donnée client dans le texte passé.
