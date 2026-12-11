---
name: revue-clean-code
description: Relit du code selon les règles universelles du clean code et rend un rapport classé BLOQUANT / À AMÉLIORER / SUGGESTION avec un verdict VALIDE ou A CORRIGER. À utiliser seulement quand l'utilisateur demande une revue clean code.
license: MIT
---

# Revue clean code

Relis le code ciblé selon les règles universelles du clean code et rends un rapport. **Tu ne modifies aucun fichier** : tu relis, tu classes, tu proposes.

Cible demandée : $ARGUMENTS

(Si la ligne ci-dessus affiche encore `$ARGUMENTS` tel quel, ton outil ne remplace pas ce mot : prends la cible indiquée dans la demande de l'utilisateur.)

## 1. Déterminer ce qu'il faut relire

- **Cible vide ou non précisée** : les modifications en cours du dépôt (`git diff HEAD` et les fichiers non suivis listés par `git status --porcelain`). S'il n'y a aucune modification, dis-le et arrête-toi.
- **Fichiers ou dossier** : ces fichiers-là.
- **Référence git** (branche, commit, `main..HEAD`…) : `git diff <référence>`.

Relis **le code nouveau ou modifié**. Le code existant autour ne sert que de contexte : ne signale pas ses défauts, sauf s'ils rendent le code modifié dangereux.

## 2. Charger les règles

Lis la skill [`../clean-code/SKILL.md`](../clean-code/SKILL.md) (chemin relatif au dossier de cette skill), puis seulement les fichiers de [`../clean-code/references/`](../clean-code/references/) utiles aux langages et aux sujets du code relu.

## 3. Vérifier avec les outils du projet

Si le projet a déjà un formateur, un linter ou des tests configurés (`package.json`, `pyproject.toml`, `composer.json`, `Makefile`, `go.mod`, `Cargo.toml`…), lance-les en mode vérification seulement, sans corriger. **N'installe rien.** Si un outil manque, note-le dans le rapport sans le lancer.

## 4. Classer chaque remarque

| Niveau | Ce qui le déclenche |
|---|---|
| **BLOQUANT** | Faille de sécurité (secret dans le code, injection, sortie non échappée, entrée externe non validée) ; erreur ignorée ou avalée ; nom trompeur ; montant d'argent en flottant ; état global mutable ajouté ; tests cassés ; comportement nouveau sans aucun test alors que le projet a des tests ; comportement changé pendant un refactoring annoncé. |
| **À AMÉLIORER** | Fonction trop longue ou qui fait plusieurs choses ; plus de 3 paramètres ; booléen drapeau ; imbrication profonde ; nombre magique ; règle métier dupliquée ; code mort ou commenté ; commentaire qui paraphrase ; dépendance créée en dur ; convention du langage ou du projet non suivie ; avertissement du formateur ou du linter ; test sans cas limites. |
| **SUGGESTION** | Nommage améliorable sans être trompeur ; Object Calisthenics ; design pattern utile ; petit nettoyage boy-scout. **Les Object Calisthenics ne sont jamais bloquants.** |

Les sujets Git et intégration continue (messages de commit, branches, CI) sont hors du périmètre de la revue.

Ne gonfle pas le rapport : une remarque par problème réel, avec l'endroit exact. Si le code est propre, dis-le simplement.

## 5. Rendre le rapport

La **première ligne** du rapport est exactement l'une des deux suivantes :

- `VERDICT: VALIDE` : aucune remarque BLOQUANT ni À AMÉLIORER.
- `VERDICT: A CORRIGER` : au moins une remarque BLOQUANT ou À AMÉLIORER.

Puis :

```markdown
## Résumé
<2 ou 3 phrases : ce qui a été relu, l'état général, les outils lancés et leur résultat>

## BLOQUANT
- `chemin/fichier.ext:ligne` — <problème> → <correction proposée>

## À AMÉLIORER
- `chemin/fichier.ext:ligne` — <problème> → <correction proposée>

## SUGGESTION
- `chemin/fichier.ext:ligne` — <idée>

## Points positifs
- <ce qui est bien fait, une ou deux lignes>
```

Omets une section vide. Propose les corrections en quelques lignes de code au plus : c'est à l'auteur de les appliquer.
