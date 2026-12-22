# stop-asking-me

> **Fait maintenant partie d'[agent-aftercare](https://github.com/Mr-Aurevo-X/agent-aftercare)**, une seule installation avec cinq autres skills, sous le nom `/aftercare:rules`.
> Les corrections et nouveautés vont là-bas : cette version n'est plus mise à jour.

**« Je fais le commit ? » Oui. « Je fais le commit ? » Oui. « Je fais le commit ? »...**

[English](README.md)

Un skill qui relit ton historique Claude Code, compte les questions auxquelles tu réponds toujours
la même chose, et rédige les règles qui y répondent. Tu valides chacune d'elles.

```text
312 of your 900 messages answered a question from the agent.    (exemple inventé)

TOPICS                asked   yes  yes,but   no  other
    commit              41    36        2    1      2   worth a rule
    test                12     5        0    4      3   your answers vary: keep asking
  ! publish             38    35        1    0      2   hard to undo: at most 'ask once for everything'
```

> **Règle 1.** Fais le commit en local sans demander quand les tests passent. Demande si le
> changement touche des fichiers sur lesquels tu n'as pas travaillé. *(41 questions, 1 non)*

## Pourquoi

- **Tes propres chiffres.** Comptés sur ce que tu as vraiment répondu, pas une liste d'astuces.
- **C'est toi qui décides.** L'agent a pour consigne de n'écrire que les règles acceptées, mot pour mot.
- **Jamais de chèque en blanc.** Pour publier, supprimer, envoyer, payer, installer ou toucher à la
  sécurité, il peut regrouper les questions, mais a pour consigne de ne jamais proposer « fais-le
  sans demander ».
- **Chaque « non » est montré.** C'est là que la règle doit s'arrêter.
- **Local.** Un seul fichier Python qui ne fait que lire, sans dépendance ni réseau. Ton agent lit
  en revanche le résultat, selon ses propres règles de confidentialité.

## Installation

Il faut Python 3.10+. Dans Claude Code :

```text
/plugin marketplace add Mr-Aurevo-X/stop-asking-me
/plugin install stop-asking-me@stop-asking-me
```

Tape ensuite `/stop-asking-me:rules`, ou dis *« tu me poses trop de questions »*.

Seulement les chiffres, sans agent :

```
python skills/rules/scripts/stop_asking_me.py
```

## Limites

- Claude Code seulement, questions et réponses en français ou en anglais.
- Les sujets et les oui/non sont devinés d'après les mots. L'agent lit les vraies réponses avant de rédiger.
- Une règle rend les questions plus rares, sans toutes les supprimer. Les demandes d'autorisation
  sont un autre réglage de Claude Code.
- Claude Code efface son vieil historique, au bout de 30 jours par défaut.

Tu cherches plutôt des règles tirées de tes *corrections* ? Vois
[claude-reflect-system](https://github.com/haddock-development/claude-reflect-system).

Fonctionnement : [docs/design.md](docs/design.md). Tests : `python tests/test_stop_asking_me.py`. Licence : MIT.
