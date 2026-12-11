# Fonctions et gestion des erreurs

## 3. Les fonctions

- **Petites** : idéalement quelques lignes, rarement plus d'une vingtaine. Si tu dois faire défiler l'écran, c'est trop long.
- **Une seule chose**, et bien. Si tu peux en extraire une autre fonction avec un nom qui a du sens, elle en fait plus d'une.
- **Un seul niveau d'abstraction** : ne mélange pas « traiter la commande » et « concaténer une chaîne SQL ».
- **Peu de paramètres** : 0 à 2 idéalement, 3 maximum. Au-delà, regroupe-les dans un objet / une structure / un dictionnaire.
- **Pas de paramètre booléen drapeau** : `render(true)` cache deux fonctions. Écris `renderForPrint()` et `renderForScreen()`.
- **Pas d'effets de bord cachés** : `checkPassword()` ne doit pas ouvrir une session.
- **Séparer commande et requête (CQS)** : une fonction modifie un état *ou* renvoie une information, pas les deux.
- **Clauses de garde / retour anticipé** : traite les cas invalides au début et sors ; le cas normal reste à gauche, sans `else`.
- **Pas de nombres magiques** : chaque valeur métier a une constante nommée.
- **Préfère les fonctions pures** quand c'est possible : même entrée = même sortie, sans toucher à l'extérieur. Elles se testent toutes seules.

**JavaScript : pyramide de if/else (à éviter)**

```javascript
function shipping(order) {
  if (order) {
    if (order.items.length > 0) {
      if (order.total < 100) {
        return 5;
      } else {
        return 0;
      }
    }
  }
  throw new Error("invalid");
}
```

**JavaScript : clauses de garde et constantes (mieux)**

```javascript
const FREE_SHIPPING_THRESHOLD = 100;
const SHIPPING_FEE = 5;

function shippingCost(order) {
  if (!order || order.items.length === 0) {
    throw new Error("Order is empty");
  }
  if (order.total >= FREE_SHIPPING_THRESHOLD) {
    return 0;
  }
  return SHIPPING_FEE;
}
```

## 6. La gestion des erreurs

Chaque langage a son mécanisme (exceptions, valeurs de retour, types `Result`), mais les règles sont les mêmes :

- **Ne jamais ignorer une erreur** : un `catch` vide, un `_ = err` ou un code de retour non vérifié est un bug en attente.
- **Échouer tôt et bruyamment** (*fail fast*) : valide les entrées dès qu'elles arrivent (constructeur, début de fonction).
- **Des erreurs explicites** : `PaymentFailedError` plutôt qu'une erreur générique ; un message qui dit quoi et où.
- **Pas de valeur « silencieuse »** pour signaler un échec (`false`, `-1`, `null`) quand le langage offre mieux.
- **Garder le contexte** : quand tu relances une erreur, chaîne l'erreur d'origine (`cause`, `from`, `%w`, `previous`).
- **Gérer l'erreur au bon niveau** : là où on sait quoi en faire, pas forcément là où elle se produit.
- **Limiter `null`** : préfère `Optional` / `Option` / types nullables explicites et l'opérateur de chaînage sûr.
- **Libérer les ressources** quoi qu'il arrive : `finally`, `with`, `using`, `defer`, `try-with-resources`, RAII.

| Langage | Mécanisme idiomatique |
|---|---|
| Python, Java, C#, PHP, JS | exceptions (`try` / `catch` / `finally`), exceptions métier dédiées |
| Go | valeur `error` renvoyée et testée : `if err != nil { return fmt.Errorf("...: %w", err) }` |
| Rust | `Result` et `Option`, opérateur `?` ; `unwrap()` réservé aux tests et prototypes |
| C | codes de retour à **toujours** vérifier, `errno` |
| Bash | `set -euo pipefail`, test de `$?` |

**Go : on vérifie, on ajoute du contexte, on propage**

```go
data, err := os.ReadFile(path)
if err != nil {
    return fmt.Errorf("lecture de la config %s : %w", path, err)
}
```
