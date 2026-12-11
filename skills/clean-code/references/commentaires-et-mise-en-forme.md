# Commentaires, documentation et mise en forme

## 4. Commentaires et documentation

Un commentaire n'est pas une excuse pour un code confus. **Avant d'écrire un commentaire, essaie de renommer ou d'extraire une fonction.** Si le code devient clair, le commentaire est inutile.

### Les bons commentaires

- Le **pourquoi** d'une décision : « on arrondit au centime supérieur car la banque l'exige ».
- Les **avertissements** : « non thread-safe », « appel lent, ~2 s ».
- La **documentation d'API publique** : ce que fait la fonction, ses paramètres, ce qu'elle renvoie, ce qu'elle peut lever.
- Les `TODO` **suivis** (avec un ticket), pas ceux qui traînent depuis trois ans.

### Les mauvais commentaires

- Ceux qui **paraphrasent** le code : `i++ // incrémente i`.
- Ceux qui sont **obsolètes** et mentent sur ce que fait le code.
- Le **code commenté** « au cas où » : supprime-le, le gestionnaire de versions s'en souvient.
- Les journaux de modifications en tête de fichier : c'est le rôle de Git.

| Langage | Format de documentation |
|---|---|
| Python | docstrings (PEP 257), styles Google / NumPy / reST |
| JavaScript / TypeScript | JSDoc / TSDoc (`@param`, `@returns`, `@throws`) |
| PHP | PHPDoc (`@param`, `@return`, `@throws`) |
| Java / Kotlin | Javadoc / KDoc |
| C# | commentaires XML `///` |
| Go | commentaire qui commence par le nom de l'élément, lu par `go doc` |
| Rust | `///` et `//!`, lus par `rustdoc` (avec exemples testés) |
| C / C++ | Doxygen |

## 5. La mise en forme

- **Cohérence absolue** dans tout le projet : indentation, espaces, accolades, longueur de ligne.
- **Lecture de haut en bas**, comme un article : le haut niveau d'abord, les détails ensuite ; une fonction appelée est placée près de celle qui l'appelle.
- **Lignes vides** entre les idées, **lignes groupées** pour ce qui va ensemble.
- **Longueur de ligne raisonnable** (80 à 120 caractères selon les conventions).
- **Variables déclarées au plus près** de leur utilisation.
- **Automatise** : un formateur et un linter tranchent les débats de style à ta place.

| Langage | Guide de style | Formateur | Linter / analyse |
|---|---|---|---|
| Python | PEP 8 | Black, Ruff format | Ruff, Pylint, mypy |
| JavaScript / TS | Airbnb, Standard | Prettier | ESLint, tsc |
| PHP | PSR-12 / PER-CS | PHP-CS-Fixer | PHPStan, Psalm |
| Java | Google Java Style | google-java-format | Checkstyle, SpotBugs, PMD |
| Kotlin | Kotlin coding conventions | ktlint | detekt |
| C# | conventions .NET | `dotnet format` | analyseurs Roslyn |
| Go | Effective Go | `gofmt` (obligatoire) | `go vet`, staticcheck |
| Rust | Rust Style Guide | `rustfmt` | Clippy |
| C / C++ | Google / LLVM style | clang-format | clang-tidy, cppcheck |
| SQL | — | SQLFluff | SQLFluff |
| Bash | Google Shell Style | shfmt | ShellCheck |

Utilise le formateur et le linter **déjà configurés dans le projet**. N'en installe pas un nouveau sans l'accord de l'utilisateur.
