# Hygiène de projet et sécurité

## 15. Git et travail en équipe

- **Petits commits** qui font une seule chose, avec un message clair à l'impératif : « Corrige le refus de paiement PayFast ».
- Une **branche par fonctionnalité** ou par ticket, fusionnée après relecture.
- **Revue de code** : on relit le code des autres et on fait relire le sien, avec bienveillance.
- **Intégration continue** : formateur, linter et tests lancés automatiquement à chaque push.
- **Pas de fichiers parasites** dans le dépôt (archives, binaires, dépendances) : un `.gitignore` propre.

Ne pousse, ne fusionne et ne réécris jamais l'historique Git sans que l'utilisateur te l'ait demandé.

## Sécurité : le code propre est plus sûr

- **Ne jamais faire confiance aux entrées** : valide et nettoie tout ce qui vient de l'utilisateur, d'un fichier ou du réseau.
- **Requêtes paramétrées** pour toute base de données : la concaténation de chaînes ouvre la porte aux injections SQL.
- **Échapper les sorties** selon le contexte (HTML, shell, URL) pour éviter XSS et injections de commandes.
- **Aucun secret dans le code** (mots de passe, clés d'API) : variables d'environnement ou gestionnaire de secrets.
- **Moindre privilège** : chaque composant n'a accès qu'à ce dont il a besoin.
- **Dépendances à jour** et auditées (`npm audit`, `pip-audit`, `composer audit`, `cargo audit`…).
- **Messages d'erreur** utiles pour le développeur dans les logs, mais sans détails internes pour l'utilisateur final.

## 16. Checklist avant de rendre son code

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

## Pour aller plus loin

Robert C. Martin, *Clean Code* (2008) · Martin Fowler, *Refactoring* (2e éd., 2018) · Andrew Hunt et David Thomas, *The Pragmatic Programmer* (2e éd., 2019) · Kent Beck, *Test-Driven Development: By Example* (2002) · Jeff Bay, « Object Calisthenics », dans *The ThoughtWorks Anthology* (2008).
