---
name: clean-code
description: Règles universelles de clean code à appliquer dès que tu écris, modifies, refactores, testes ou relis du code, dans n'importe quel langage (Python, JavaScript/TypeScript, PHP, Java, C#, Go, Rust, C/C++, SQL, Bash…). Couvre le nommage, les fonctions, les commentaires, la mise en forme, les erreurs, la conception (SOLID, DRY, KISS, YAGNI), les tests, les code smells, le refactoring, la sécurité et la checklist avant de rendre son code.
license: MIT
---

# Clean Code : les règles universelles

> Le code est lu bien plus souvent qu'il n'est écrit.

Un code propre est un code qu'un autre développeur (ou toi dans six mois) comprend vite, modifie sans peur et teste facilement. Ce n'est pas de l'esthétique : un code illisible coûte du temps, cache des bugs et des failles de sécurité.

Les règles sont **universelles** : elles ne dépendent pas du langage. Ce qui change d'un langage à l'autre, ce sont les **conventions** (casse, formatage, outils).

## Comment travailler

1. **Avant d'écrire** : regarde les conventions du projet existant (casse, structure, formateur, linter, framework de tests). **Suis celles du projet et du langage** : un projet cohérent dans une convention « moins bonne » vaut mieux qu'un mélange.
2. **Pendant que tu écris** : applique les règles essentielles ci-dessous. Ouvre le fichier de référence du sujet quand tu as un doute (tableau en bas de page). Ne lis que celui dont tu as besoin.
3. **Avant de rendre** : passe la checklist finale. Lance le formateur, le linter et les tests du projet s'ils existent. N'installe aucun outil sans l'accord de l'utilisateur.
4. **Ne refactore pas au-delà de la demande** : règle du boy-scout = laisser le code *un peu* plus propre, pas un gros refactoring non demandé pendant une correction de bug.

## L'essentiel

### Nommage
- Des noms qui **révèlent l'intention** (`elapsedDays`, pas `d`), sans abréviations obscures (`id`, `url`, `html` restent acceptés), jamais trompeurs.
- Classes et types = **noms** ; fonctions = **verbes** ; booléens = **questions** (`isValid`, `hasPermission`).
- **Un mot par concept** (pas `get`/`fetch`/`retrieve` pour la même idée), pas de type codé dans le nom, **une seule langue** pour les identifiants.
- La longueur du nom suit sa portée.

### Fonctions
- **Petites** (quelques lignes, rarement plus d'une vingtaine), **une seule chose**, **un seul niveau d'abstraction**.
- **0 à 2 paramètres**, 3 maximum ; au-delà, un objet / une structure. **Pas de booléen drapeau.**
- **Pas d'effets de bord cachés** ; **CQS** : modifier un état *ou* renvoyer une information, pas les deux.
- **Clauses de garde** : cas invalides au début, cas normal à gauche, sans `else` en cascade.
- **Aucun nombre magique** : des constantes nommées. Préfère les **fonctions pures**.

### Commentaires
- Avant de commenter, **renomme ou extrais une fonction**.
- Bons : le *pourquoi*, les avertissements, la doc d'API publique, les TODO suivis.
- Mauvais : paraphrase, commentaires obsolètes, **code commenté** (supprime-le), journal de modifications (c'est le rôle de Git).

### Erreurs
- **Ne jamais ignorer une erreur** (`catch` vide, `_ = err`, code de retour non vérifié).
- **Échouer tôt** (valider les entrées dès leur arrivée), **erreurs explicites** et précises, pas de valeur silencieuse (`false`, `-1`, `null`) quand le langage offre mieux.
- **Garder le contexte** en chaînant l'erreur d'origine ; gérer l'erreur au bon niveau ; limiter `null` ; libérer les ressources quoi qu'il arrive.

### Données et conception
- Encapsulation, **Tell, don't ask**, loi de Déméter, types dédiés plutôt que des primitives (`Email`, `Money`).
- **Immutabilité par défaut**, **pas d'état global mutable**, **injection de dépendances**, composition plutôt qu'héritage.
- **Jamais de flottant pour l'argent** (entiers en centimes ou type décimal).
- DRY (une règle métier à un seul endroit), KISS, **YAGNI**, séparation des responsabilités, moindre surprise, fail fast, SOLID.
- Design patterns **seulement quand le problème existe**.

### Tests
- F.I.R.S.T. (rapides, indépendants, reproductibles, auto-vérifiants, écrits au bon moment).
- Structure **AAA**, **un comportement par test** avec un nom qui le décrit, tester le **comportement** et pas l'implémentation, tester les **bornes**.
- Un test doit pouvoir échouer. Tests de caractérisation avant de toucher à du code existant non testé.

### Refactoring
- Changer la **structure sans changer le comportement** : tests verts avant et après, petits pas, jamais mélangé avec une nouvelle fonctionnalité.

### Sécurité
- Ne jamais faire confiance aux entrées, **requêtes paramétrées**, échapper les sorties selon le contexte, **aucun secret dans le code**, moindre privilège, dépendances auditées, messages d'erreur sans détails internes pour l'utilisateur final.

## Checklist avant de rendre le code

- [ ] Les noms disent ce que font les choses, sans abréviations obscures.
- [ ] Chaque fonction est courte et fait une seule chose.
- [ ] Pas plus de 3 paramètres, pas de booléen drapeau.
- [ ] Pas d'imbrication profonde : clauses de garde plutôt que `else` en cascade.
- [ ] Aucun nombre magique : des constantes nommées.
- [ ] Aucune duplication de règle métier.
- [ ] Les erreurs sont gérées, jamais ignorées, avec des messages explicites.
- [ ] Les entrées sont validées dès leur arrivée.
- [ ] Les dépendances sont injectées, pas créées en dur.
- [ ] Pas d'état global modifiable.
- [ ] Pas de code mort ni de code commenté.
- [ ] Les commentaires expliquent le pourquoi, pas le comment.
- [ ] Le formateur et le linter passent sans avertissement.
- [ ] Les tests passent, couvrent les cas limites, et échouent si on casse le code.
- [ ] Aucun secret dans le code ni dans l'historique Git.
- [ ] Le code suit les conventions du langage et du projet.

## Références détaillées

Les chemins sont relatifs au dossier de cette skill (celui qui contient ce `SKILL.md`). Ouvre seulement le fichier utile :

| Sujet | Fichier |
|---|---|
| Philosophie, nommage, conventions de casse par langage | [`references/nommage.md`](references/nommage.md) |
| Fonctions et gestion des erreurs (mécanismes par langage) | [`references/fonctions-et-erreurs.md`](references/fonctions-et-erreurs.md) |
| Commentaires, formats de doc, mise en forme, formateurs et linters par langage | [`references/commentaires-et-mise-en-forme.md`](references/commentaires-et-mise-en-forme.md) |
| Données, principes généraux, SOLID, paradigmes (POO, fonctionnel, scripts, SQL), design patterns | [`references/conception.md`](references/conception.md) |
| Tests (F.I.R.S.T., AAA, TDD, frameworks par langage) | [`references/tests.md`](references/tests.md) |
| Code smells et refactorings | [`references/smells-et-refactoring.md`](references/smells-et-refactoring.md) |
| Git, travail en équipe et sécurité | [`references/hygiene-et-securite.md`](references/hygiene-et-securite.md) |

## À retenir

Le clean code n'est pas un ensemble de règles à appliquer aveuglément : c'est une façon d'écrire pour **le prochain humain** qui lira le code. Quand deux règles s'opposent, choisis la version la plus lisible et la plus simple à modifier.
