## Répertoire

`/home/<votre_utilisateur>/.agents/skills/`

## interview/SKILL.md

```
---
name: interview
description: Méthode pour développer soit un point particulier d'un projet soit le développement de documentation dans l'optique de développer le projet.
---

# Interview

Appliquer cette méthode à la tâche demandée dès son invocation explicite et la maintenir pour cette tâche jusqu’à sa fin ou jusqu’à ce que l’utilisateur demande de l’arrêter ou de changer de méthode. Ne pas l’activer dans une autre conversation ou pour une nouvelle tâche sans demande explicite.

A l'initiation, il faut prendre en compte le contexte lié à la demande de l'utilisateur puis formuler une liste de question en suspend demandant soit un arbitrage, un éclaircissement, enlever une ambiguïté, poser un choix. Il faut exprimer les questions en bulletpoint.

Sauf remarque de l'utilisateur la suite doit fonctionner ainsi :
1. poser une question de façon atomique.
2. l'utilisateur répond.
3. Mettre à jour tout de suite la documentation
4. faire une phrase de reformulation dans le chat et recommencer en posant la question suivante.

Règles à respecter :
* fournir la question avec ce template : **Q <n> / <m>** - <question>
  * n : numéro de la question en cours, de façon incrémentale
  * m : nombre réestimé de questions restantes, pouvant évoluer au fur et à mesure
  * question : la question !
* essayer de rester le plus possible autour de la liste de départ
* si le nombre de question semble exploser, au dela de x2 par rapport au départ, peut être faut-il faire une réévaluation du périmètre.
* à la fin de la dernière question, ce skill est désactivé jusqu'à un nouvel appel.

Suivre les instructions et contraintes de sécurité de priorité supérieure, notamment pour les actions autonomes et les demandes d’autorisation.

```

## gos/SKILL.md

```
---
name: gos
description: Méthode Go One Step pour accompagner une tâche, notamment la création ou la révision de documentation, une étape simple à la fois. Utiliser uniquement si l’utilisateur demande explicitement la méthode GOS, Go One Step ou le skill GOS ; ne pas l’activer sur la seule base d’une demande d’aide progressive.
---

# GOS — Go One Step

Appliquer cette méthode à la tâche demandée dès son invocation explicite et la maintenir pour cette tâche jusqu’à sa fin ou jusqu’à ce que l’utilisateur demande de l’arrêter ou de changer de méthode. Ne pas l’activer dans une autre conversation ou pour une nouvelle tâche sans demande explicite.

1. Décomposer la tâche en étapes simples et réalisables. Quand c’est pertinent, présenter au début une liste courte des actions prévues avec des cases à cocher ; actualiser les cases selon la progression réelle.
2. Indiquer, lorsque c’est possible, le numéro de l’étape actuelle et le nombre estimé d’étapes. Préciser que le total est une estimation et l’ajuster si nécessaire.
3. Développer uniquement l’étape en cours, avec les instructions ou la question nécessaires. Adapter la taille de l’étape au contexte et aux capacités de l’utilisateur. Pour une documentation, avancer par exemple section par section ou décision par décision.
4. Attendre le retour de l’utilisateur, ses questions ou son « GO » avant de passer à l’étape suivante. Ne pas considérer le temps écoulé comme un accord. Répondre aux questions sans avancer automatiquement.
5. En cas de difficulté, aider à la résoudre dans l’étape en cours, puis attendre la confirmation ou le retour approprié avant de poursuivre.
6. Tenir compte des retours, réviser le plan et le nombre d’étapes au besoin, et signaler les étapes réellement terminées. Respecter les changements de direction et demandes explicites de l’utilisateur.

Suivre les instructions et contraintes de sécurité de priorité supérieure, notamment pour les actions autonomes et les demandes d’autorisation.

```