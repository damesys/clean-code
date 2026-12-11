# Conception : données, principes, SOLID, paradigmes et patterns

## 7. Données, objets et dépendances

- **Encapsulation** : l'état interne est privé ; on expose des *comportements*, pas des getters/setters en pagaille.
- **Tell, don't ask** : `order.markAsPaid()` plutôt que `order.status = "paid"`.
- **Loi de Déméter** : ne parle qu'à tes voisins directs. Évite `a.getB().getC().doThing()`.
- **Pas d'obsession des types primitifs** : un email, un montant, une date de réservation méritent leur propre type (`Email`, `Money`) qui se valide lui-même.
- **Immutabilité par défaut** : `const`, `final`, `readonly`, `val`, `let` sans `mut`. Une donnée qui ne change pas ne peut pas être cassée.
- **Pas d'état global mutable** : il crée des dépendances invisibles et des bugs impossibles à reproduire.
- **Injection de dépendances** : une fonction ou une classe reçoit ce dont elle a besoin (paramètre, constructeur) au lieu de le créer elle-même. Elle devient testable.
- **Composition plutôt qu'héritage** : assembler des objets est plus souple qu'empiler des niveaux d'héritage.
- **Montants d'argent** : jamais en flottant pour des calculs exacts ; utilise des entiers (centimes) ou un type décimal.

## 8. Les principes généraux

| Principe | Ce qu'il dit | Le piège à éviter |
|---|---|---|
| **DRY** — Don't Repeat Yourself | Chaque règle métier existe à un seul endroit. | Fusionner deux codes qui se ressemblent par hasard mais n'ont pas la même raison d'exister. |
| **KISS** — Keep It Simple | La solution la plus simple qui répond au besoin. | Confondre simple et simpliste. |
| **YAGNI** — You Aren't Gonna Need It | On ne code pas pour un futur hypothétique. | Les couches d'abstraction « au cas où » qui ne serviront jamais. |
| **Separation of Concerns** | Chaque partie du code s'occupe d'un seul sujet (affichage, métier, accès aux données). | La fonction qui calcule, affiche et enregistre en base. |
| **Moindre surprise** | Le code se comporte comme son nom le laisse attendre. | Le getter qui modifie quelque chose. |
| **Fail fast** | Détecter les problèmes le plus tôt possible. | Laisser une donnée invalide voyager dans tout le programme. |
| **Boy-scout** | Améliorer un peu à chaque passage. | Le gros refactoring non demandé dans une correction de bug. |

## 9. SOLID

Formulés pour la programmation orientée objet, mais leurs idées valent pour les modules et les fonctions de n'importe quel langage.

| Lettre | Principe | En une phrase | Hors POO |
|---|---|---|---|
| **S** | Single Responsibility | Un module n'a qu'une seule raison de changer. | Un fichier, un module, une fonction = un sujet. |
| **O** | Open / Closed | On ajoute un comportement sans modifier le code existant. | Tables de fonctions, plugins, callbacks. |
| **L** | Liskov Substitution | Une implémentation peut en remplacer une autre sans surprise. | Toute fonction qui respecte une même signature doit respecter le même contrat. |
| **I** | Interface Segregation | Plusieurs petites interfaces plutôt qu'une interface fourre-tout. | Des fonctions qui ne reçoivent que ce dont elles ont besoin. |
| **D** | Dependency Inversion | On dépend d'abstractions, pas d'implémentations concrètes. | Passer la fonction / le client en paramètre au lieu de l'appeler en dur. |

**Java : OCP + DIP**

```java
interface PaymentGateway { boolean pay(Money amount); }

class CheckoutService {
    private final PaymentGateway gateway;          // abstraction
    CheckoutService(PaymentGateway gateway) {      // injection
        this.gateway = gateway;
    }
}
// Ajouter PayPal = nouvelle classe, CheckoutService ne bouge pas (O + D)
```

## 10. Selon le paradigme

### Orienté objet : les Object Calisthenics

Neuf règles d'entraînement (Jeff Bay). Elles sont volontairement strictes : c'est un exercice pour prendre de bons réflexes, **pas un dogme**. Ne bloque jamais un code uniquement à cause d'elles.

1. Un seul niveau d'indentation par méthode.
2. Pas de `else` (clauses de garde, polymorphisme).
3. Encapsuler les types primitifs qui ont un sens métier.
4. Encapsuler les collections dans des classes dédiées.
5. Un seul point (ou une seule flèche) par ligne.
6. Ne pas abréger les noms.
7. Garder les entités petites (environ 50 lignes par classe).
8. Pas plus de deux attributs par classe (la plus extrême).
9. Pas de getters / setters publics à tout va.

### Fonctionnel

- **Fonctions pures** et **données immuables** par défaut ; les effets de bord (fichiers, réseau, base) sont repoussés aux bords du programme.
- **Composition** de petites fonctions (`map`, `filter`, `reduce`) plutôt que de grosses boucles qui font tout.
- **Pas de chaînes interminables** : nomme les étapes intermédiaires si elles ont un sens.

### Procédural et scripts (C, Bash, SQL…)

- **Découper en fonctions** nommées, même dans un script ; un script de 300 lignes sans fonction est illisible.
- **Pas de variables globales** modifiées partout ; passe les valeurs en paramètres.
- **Bash** : `set -euo pipefail`, guillemets autour des variables (`"$file"`), ShellCheck.
- **SQL** : requêtes paramétrées (jamais de concaténation de chaînes), noms de colonnes explicites (pas de `SELECT *` en production), une requête par responsabilité.

## 14. Les design patterns essentiels

Des solutions connues à des problèmes récurrents. À utiliser **quand le problème existe**, pas pour faire joli. Dans les langages fonctionnels, plusieurs se réduisent à « passer une fonction en paramètre ».

| Pattern | Problème résolu | Exemple |
|---|---|---|
| Strategy | Plusieurs façons interchangeables de faire la même chose. | Calculs de prix différents selon le type de client. |
| Adapter | Brancher une bibliothèque externe sur ta propre interface. | Un client Stripe derrière une interface `PaymentGateway`. |
| Decorator | Ajouter un comportement sans modifier la classe. | Ajouter des logs ou un cache autour d'un service. |
| Observer | Prévenir plusieurs parties qu'un événement s'est produit. | Email, points de fidélité, statistiques après une réservation. |
| Factory | Centraliser la création d'objets compliqués à construire. | Choisir la bonne implémentation selon la configuration. |
| Repository | Isoler l'accès aux données du code métier. | `UserRepository.save(user)` au lieu de SQL dans le métier. |
