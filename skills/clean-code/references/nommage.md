# Philosophie et nommage

## 1. La philosophie

Un code propre est un code qu'**un autre développeur** (ou toi dans six mois) comprend vite, modifie sans peur et teste facilement. Il ne s'agit pas d'esthétique : un code illisible coûte du temps, cache des bugs et des failles de sécurité.

- **Le code est lu bien plus souvent qu'il n'est écrit** : on optimise pour la lecture.
- **La lisibilité passe avant l'astuce** : une ligne « maligne » qu'il faut cinq minutes à décoder est une mauvaise ligne.
- **Le code exprime l'intention** : on doit comprendre le *quoi* et le *pourquoi* sans lire le *comment*.
- **Le moins de surprises possible** : une fonction fait ce que son nom annonce, rien de plus (principe de moindre surprise).
- **Règle du boy-scout** : laisse le code un peu plus propre que tu ne l'as trouvé.

## 2. Le nommage

### Les règles

- **Des noms qui révèlent l'intention** : `elapsedDays` plutôt que `d`, `customerEmails` plutôt que `list2`.
- **Pas d'abréviations obscures** : `calculateTotal` plutôt que `calcTot`. Les abréviations universelles (`id`, `url`, `html`) restent acceptées.
- **Pas de noms trompeurs** : `accountList` ne doit pas être un dictionnaire.
- **Classes et types = noms** (`Invoice`, `PaymentGateway`) ; **fonctions = verbes** (`sendEmail`, `parseDate`).
- **Booléens = questions** : `isValid`, `hasPermission`, `canRetry`, `shouldNotify`.
- **Un mot par concept** : ne mélange pas `get`, `fetch` et `retrieve` pour la même idée.
- **Des noms qu'on peut chercher** : une constante `MAX_LOGIN_ATTEMPTS` se trouve avec une recherche, un `5` non.
- **La longueur suit la portée** : `i` va pour une boucle de 3 lignes ; une variable globale mérite un nom complet.
- **Pas de codage du type dans le nom** (notation hongroise `strName`, `iCount`) : le langage ou l'éditeur s'en charge.
- **Une seule langue** pour les identifiants, en général l'anglais, et on s'y tient dans tout le projet.

**Python : à éviter**

```python
d = 86400           # ?
def proc(l):        # proc quoi ? l c'est quoi ?
    return [x for x in l if x[2]]
```

**Python : mieux**

```python
SECONDS_PER_DAY = 86400

def active_users(users):
    return [user for user in users if user.is_active]
```

### Les conventions de casse selon le langage

| Langage | Variables / fonctions | Classes / types | Constantes |
|---|---|---|---|
| Python | `snake_case` | `PascalCase` | `UPPER_SNAKE` |
| JavaScript / TypeScript | `camelCase` | `PascalCase` | `UPPER_SNAKE` ou `camelCase` |
| PHP (PSR-1/12) | `camelCase` (méthodes), `$camelCase` | `PascalCase` | `UPPER_SNAKE` |
| Java / Kotlin | `camelCase` | `PascalCase` | `UPPER_SNAKE` |
| C# | `camelCase` (locales), `PascalCase` (méthodes) | `PascalCase` | `PascalCase` |
| Go | `camelCase` ; majuscule initiale = exporté | `PascalCase` | `PascalCase` / `camelCase` |
| Rust | `snake_case` | `PascalCase` | `UPPER_SNAKE` |
| C / C++ | `snake_case` ou `camelCase` (selon le projet) | `PascalCase` (C++) | `UPPER_SNAKE` |
| SQL | `snake_case` pour tables et colonnes | — | mots-clés en `MAJUSCULES` |
| Bash | `snake_case` (locales) | — | `UPPER_SNAKE` (variables d'environnement) |

> **La vraie règle** : plus important que n'importe quelle convention, **suis celle du langage et du projet existant**. Un projet cohérent dans une convention « moins bonne » vaut mieux qu'un mélange.
