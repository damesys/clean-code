# Clean Code — les règles universelles

Les règles universelles du clean code, écrites pour être suivies par **les agents IA de code** : Claude Code, Codex, Cursor, Gemini CLI, GitHub Copilot et tout agent qui lit le format [Agent Skills](https://agentskills.io). Elles valent pour tous les langages : Python, JavaScript/TypeScript, PHP, Java, C#, Go, Rust, C/C++, SQL, Bash…

> Le code est lu bien plus souvent qu'il n'est écrit.

Ce dépôt reprend ma fiche de référence *Clean Code : les règles universelles* et la rend directement utilisable par les agents, sans avoir à leur faire lire un PDF à chaque fois. Les règles sont rédigées en français.

## Ce que contient le dépôt

| Élément | Où | Rôle | Agents |
|---|---|---|---|
| Skill `clean-code` | `skills/clean-code/` | L'agent la charge de lui-même dès qu'il écrit, modifie ou relit du code. Elle contient l'essentiel des règles et la checklist finale, et renvoie vers 7 fiches détaillées qu'il n'ouvre qu'au besoin. | Tous |
| Skill `revue-clean-code` | `skills/revue-clean-code/` | Relit tes modifications et rend un rapport classé **BLOQUANT / À AMÉLIORER / SUGGESTION**, avec `VERDICT: VALIDE` ou `VERDICT: A CORRIGER` en première ligne. | Tous |
| Agent `controleur-clean-code` | `agents/` | Contrôleur en lecture seule qui relit le travail des autres agents. | Claude Code |
| Plugin et marketplace | `.claude-plugin/` | Installation en une commande dans Claude Code. | Claude Code |

Les règles couvertes : philosophie, nommage et conventions de casse par langage, fonctions, commentaires et documentation, mise en forme et outils, gestion des erreurs, données et dépendances, DRY / KISS / YAGNI, SOLID, paradigmes (objet, fonctionnel, scripts, SQL), tests, code smells, refactoring, design patterns, hygiène Git et sécurité.

## Installation

Les deux skills sont des dossiers au format Agent Skills : un `SKILL.md` et ses fichiers. Pour la plupart des agents, l'installation consiste à **copier `skills/clean-code` et `skills/revue-clean-code` dans le dossier de skills de l'agent**, en gardant chaque dossier entier.

Commence par récupérer le dépôt :

```bash
git clone https://github.com/damesys/clean-code.git
```

### Claude Code

```bash
claude plugin marketplace add damesys/clean-code
claude plugin install clean-code@damesys-plugins
```

Tu as alors la skill automatique, la commande `/clean-code:revue-clean-code` et l'agent `controleur-clean-code`. Pour mettre à jour : `claude plugin update clean-code@damesys-plugins`.

### Codex (CLI, extension IDE, application)

Copie les deux dossiers dans `~/.agents/skills/` pour tous tes projets, ou dans `.agents/skills/` à la racine d'un projet.

```bash
mkdir -p ~/.agents/skills
cp -r clean-code/skills/clean-code clean-code/skills/revue-clean-code ~/.agents/skills/
```

Codex choisit la skill tout seul quand la tâche correspond. Pour l'appeler toi-même, tape `$revue-clean-code` ou passe par `/skills`.

### Cursor

Copie les deux dossiers dans `.cursor/skills/` (ou `.agents/skills/`) à la racine du projet. Cursor lit aussi les skills de `~/.claude/skills/` et `~/.codex/skills/` : si tu les as déjà installées pour Claude Code ou Codex à cet endroit, il n'y a rien à refaire. Pour lancer la revue : `/revue-clean-code` dans le chat Agent.

### Gemini CLI

```bash
gemini skills install https://github.com/damesys/clean-code.git --path skills
```

Ajoute `--scope workspace` pour ne l'installer que dans le projet en cours (`.gemini/skills/`). Gemini CLI demande ton accord la première fois qu'il active une skill.

### GitHub Copilot (agent du cloud, Copilot CLI, mode agent de VS Code)

Copie les deux dossiers dans `.github/skills/` (ou `.agents/skills/`) du dépôt, ou dans `~/.copilot/skills/` pour tous tes projets. Avec GitHub CLI 2.90 ou plus récent, tu peux aussi utiliser `gh skill install` (en préversion).

### Autres agents

Si ton agent ne connaît pas les skills, il lit sûrement un fichier d'instructions (`AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, `.github/copilot-instructions.md`…). Copie le dossier `skills/clean-code` dans ton projet, puis ajoute dans ce fichier :

```markdown
## Clean code

Avant d'écrire ou de modifier du code, lis `.agents/skills/clean-code/SKILL.md`
et applique ses règles. Ouvre les fiches de son dossier `references/` seulement
quand tu as besoin du détail. Avant de rendre ton travail, passe sa checklist.
```

Adapte le chemin à l'endroit où tu as copié le dossier.

## Utilisation

- **Coder proprement** : rien à faire, l'agent charge la skill `clean-code` dès qu'il travaille sur du code. Tu peux aussi le lui rappeler : « applique la skill clean-code ».
- **Relire tes modifications en cours** : lance la skill `revue-clean-code` sans argument (dans Claude Code : `/clean-code:revue-clean-code`).
- **Relire des fichiers précis** : `/clean-code:revue-clean-code src/paiement.py src/commande.py`
- **Relire une branche** : `/clean-code:revue-clean-code main..HEAD`
- **Faire relire par l'agent contrôleur** (Claude Code) : `@agent-clean-code:controleur-clean-code relis la tâche que dev-1 vient de terminer`

### Dans tes propres agents Claude Code

Pour qu'un sous-agent ait les règles en tête dès le départ, précharge la skill dans son en-tête :

```yaml
---
name: dev
description: Développeur de l'équipe
skills:
  - clean-code:clean-code
---
```

Sans cette ligne, le sous-agent peut quand même charger la skill de lui-même quand il code.

## Contribuer

```bash
git clone https://github.com/damesys/clean-code.git
claude plugin validate ./clean-code
claude --plugin-dir ./clean-code
```

Règles du format Agent Skills à respecter : le `name` d'une skill est identique au nom de son dossier (minuscules et tirets), et tous les chemins à l'intérieur d'une skill sont relatifs à son dossier, pour qu'elle marche dans tous les agents. Pense à augmenter `version` dans `.claude-plugin/plugin.json` à chaque nouvelle version, sinon Claude Code ne proposera pas la mise à jour.

## Structure

```text
clean-code/
├── skills/                          # format Agent Skills, lisible par tous les agents
│   ├── clean-code/
│   │   ├── SKILL.md                 # l'essentiel des règles + la checklist
│   │   └── references/              # les 7 fiches détaillées
│   └── revue-clean-code/
│       └── SKILL.md                 # la revue avec verdict
├── agents/
│   └── controleur-clean-code.md     # agent contrôleur (Claude Code)
├── .claude-plugin/
│   ├── plugin.json                  # manifeste du plugin Claude Code
│   ├── marketplace.json             # fait de ce dépôt une marketplace Claude Code
│   └── icon.png
├── LICENSE
└── README.md
```

## Pour aller plus loin

Robert C. Martin, *Clean Code* (2008) · Martin Fowler, *Refactoring* (2e éd., 2018) · Andrew Hunt et David Thomas, *The Pragmatic Programmer* (2e éd., 2019) · Kent Beck, *Test-Driven Development: By Example* (2002) · Jeff Bay, « Object Calisthenics », dans *The ThoughtWorks Anthology* (2008).

## Licence

MIT — Samir MAMA, 2026.
