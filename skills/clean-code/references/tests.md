# Les tests

## 11. Les règles F.I.R.S.T.

| Lettre | Signification | Concrètement |
|---|---|---|
| F | Fast (rapides) | On les lance en permanence, donc ils doivent tourner en secondes. |
| I | Independent (indépendants) | Aucun test ne dépend de l'ordre ou du résultat d'un autre. |
| R | Repeatable (reproductibles) | Même résultat partout : pas de dépendance au réseau, à l'heure, au hasard non contrôlé. |
| S | Self-validating (auto-vérifiants) | Vert ou rouge, sans lire de logs à la main. |
| T | Timely (au bon moment) | Écrits avec le code, voire avant (TDD). |

## Écrire de bons tests

- **Structure AAA** : *Arrange* (préparer), *Act* (agir), *Assert* (vérifier).
- **Un comportement par test**, avec un nom qui le décrit : « un paiement refusé ne confirme pas la réservation ».
- **Teste le comportement, pas l'implémentation** : un refactoring ne doit pas casser les tests.
- **Doublures de test** pour isoler : *stub* (réponse préparée), *fake* (implémentation simplifiée), *spy* (enregistre les appels), *mock* (vérifie les appels).
- **Teste les bornes** : 0, 1, la valeur limite, juste au-dessus, juste en dessous, vide, négatif.
- **Pyramide des tests** : beaucoup de tests unitaires, moins de tests d'intégration, peu de tests de bout en bout.
- **Tests de caractérisation** (golden master) avant de toucher à du code existant non testé.
- **TDD** : Rouge (un test qui échoue) → Vert (le code minimal) → Refactor.
- **Un test doit pouvoir échouer** : casse volontairement le code une fois pour vérifier qu'il le détecte.

**Python (pytest) : AAA et nom descriptif**

```python
def test_vip_customer_gets_ten_percent_above_threshold():
    # Arrange
    order = Order(customer=Customer(vip=True))
    order.add_item(price=60, quantity=2)
    # Act
    total = order.total()
    # Assert
    assert total == 108
```

| Langage | Frameworks courants |
|---|---|
| Python | pytest, unittest |
| JavaScript / TS | Vitest, Jest, Playwright (bout en bout) |
| PHP | PHPUnit, Pest |
| Java / Kotlin | JUnit 5, Mockito |
| C# | xUnit, NUnit |
| Go | `testing` (intégré), testify |
| Rust | `cargo test` (intégré) |
| C / C++ | GoogleTest, Catch2 |

Utilise le framework **déjà présent dans le projet**.
