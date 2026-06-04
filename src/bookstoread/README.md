#  BookToRead — BookShelf Project

## Description

Ce projet est une application Java simple qui simule une étagère de livres (`BookShelf`).
Il est développé en suivant l'approche **TDD (Test Driven Development)** avec **JUnit 5**.

---

## Structure du projet

```
Chapitre08/
└── src/
    └── bookstoread/
        ├── BookShelf.java
        └── BookShelfSpec.java
```

---

## Classes

### `BookShelf.java`

Classe principale représentant une étagère de livres.

| Méthode | Description |
|---|---|
| `books()` | Retourne la liste immuable des livres |
| `add(String... booksToAdd)` | Ajoute un ou plusieurs livres à l'étagère |
| `arrange()` | Retourne une nouvelle liste triée alphabétiquement sans modifier l'original |

```java
public class BookShelf {
    private final List<String> books = new ArrayList<>();

    public List<String> books() {
        return Collections.unmodifiableList(books);
    }

    public void add(String... booksToAdd) {
        Arrays.stream(booksToAdd).forEach(books::add);
    }

    public List<String> arrange() {
        return books.stream()
                .sorted(Comparator.naturalOrder())
                .collect(Collectors.toList());
    }
}
```

---

### `BookShelfSpec.java`

Classe de tests unitaires avec **JUnit 5**.

| Test | Description |
|---|---|
| `shelfEmptyWhenNoBookAdded` | Vérifie que l'étagère est vide à l'initialisation |
| `bookshelfContainsTwoBooksWhenTwoBooksAdded` | Vérifie l'ajout de deux livres via varargs |
| `emptyBookShelfWhenAddIsCalledWithoutBooks` | Vérifie que `add()` sans argument ne modifie pas l'étagère |
| `booksReturnedFromBookShelfIsImmutableForClient` | Vérifie que la liste retournée est immuable |
| `bookshelfArrangedByBookTitle` | Vérifie le tri alphabétique des livres |

---

## Prérequis

- Java 11+
- Maven ou Gradle
- JUnit 5

---

## Dépendances Maven (`pom.xml`)

```xml
<dependency>
    <groupId>org.junit.jupiter</groupId>
    <artifactId>junit-jupiter</artifactId>
    <version>5.9.2</version>
    <scope>test</scope>
</dependency>
```

---

## Lancer les tests

```bash
# Avec Maven
mvn test

# Avec Gradle
gradle test
```

---

## Points clés du design

- `books()` retourne une liste **immuable** → le client ne peut pas modifier l'étagère directement
- `arrange()` retourne une **nouvelle liste triée** → la liste originale n'est jamais modifiée
- `add()` utilise les **varargs** → on peut ajouter un ou plusieurs livres en une seule ligne
