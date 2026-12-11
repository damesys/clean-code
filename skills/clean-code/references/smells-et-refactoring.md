# Code smells et refactoring

## 12. Les code smells

Un *code smell* n'est pas forcément un bug : c'est un signal qu'il faut regarder de plus près.

| Odeur | Symptôme | Remède classique |
|---|---|---|
| Fonction trop longue | Il faut faire défiler pour la lire. | Extraire des fonctions nommées. |
| Classe / module « dieu » | Un fichier qui fait tout et que tout le monde modifie. | Découper par responsabilité. |
| Code dupliqué | La même logique copiée-collée. | Extraire une fonction commune. |
| Longue liste de paramètres | 4, 5, 6 arguments… | Objet / structure de paramètres. |
| `switch` / `if` sur un type | Le même branchement répété à plusieurs endroits. | Polymorphisme, Strategy, table de fonctions. |
| Feature envy | Une fonction manipule surtout les données d'un autre module. | Déplacer la fonction vers ces données. |
| Shotgun surgery | Un petit changement oblige à toucher 10 fichiers. | Regrouper ce qui change ensemble. |
| Obsession des primitives | Des `string` et `float` partout pour des notions métier. | Créer des types dédiés. |
| Nombres magiques | `if (x > 86400)` | Constantes nommées. |
| Code mort | Fonctions jamais appelées, code commenté. | Supprimer. |
| Commentaire déodorant | Un commentaire qui explique un code incompréhensible. | Renommer, extraire, simplifier. |
| Généralité spéculative | Abstractions prévues « pour plus tard ». | Supprimer (YAGNI). |

## 13. Le refactoring

Refactorer, c'est **changer la structure sans changer le comportement**. Si le résultat change, ce n'est plus du refactoring.

- **Toujours sous filet** : des tests verts avant, des tests verts après.
- **Petits pas** : une transformation, on relance les tests, on commite.
- **Ne mélange pas** refactoring et nouvelle fonctionnalité dans le même commit.
- **Utilise les outils de l'éditeur** (renommer, extraire) : ils évitent les oublis.

| Refactoring | Quand l'utiliser |
|---|---|
| Renommer | Le nom ne dit pas ce que fait l'élément. |
| Extraire une fonction / variable | Un bloc mérite un nom, ou une expression est trop complexe. |
| Inliner | Une fonction ou variable n'apporte rien de plus que son contenu. |
| Introduire un objet paramètre | Plusieurs paramètres voyagent toujours ensemble. |
| Remplacer une condition par du polymorphisme | Le même `switch` sur un type revient partout. |
| Remplacer un nombre magique par une constante | Une valeur métier apparaît en dur. |
| Déplacer une fonction | Elle utilise surtout les données d'un autre module. |
| Remplacer les if imbriqués par des clauses de garde | Pyramide d'indentation. |
