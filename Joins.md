# Select with linked entities

Linked entities can be fetched using a single select query, using the `SelectQuery` class in a repository.
Select can also contains conditions on linked entities.

For example for a one to many relationship between Author and Book:

```java
@Table
public class Book {
  @Id @GeneratedValue
  private Long id;

  @ForeignKey
  private Author author;
  
  [...]
}

@Table
public class Author {
  @Id @GeneratedValue
  private Long id;
  
  @ForeignTable(joinKey = "author")
  private Set<Book> books;
  
  [...]
}
```

The repository can retrieve an Author together with its books in a single select query:

```java
public interface AuthorRepository extends LcR2dbcRepository<Author, Long> {

  default Mono<Author> getAuthorWithBooks(long authorId) {
    return SelectQuery.from(Author.class, "author")          // SELECT author FROM Author
      .where(Criteria.property("author", "id").is(authorId)) // WHERE author.id = :authorId
      .join("author", "books", "book")                       // JOIN author.books as book
      .execute(getLcClient()).next();
  }
  
  default Flux<Author> findAuthorByBookName(String bookName) {
    return SelectQuery.from(Author.class, "author")          // SELECT author FROM Author
      .join("author", "books", "book")                       // JOIN author.books as book
      .where(Criteria.property("book", "name").is(bookName)) // WHERE book.name = :bookName
      .execute(getLcClient());
  }

}
```

Here the repository extends `LcR2dbcRepository` to have access to the method `getLcClient`.

The first method `getAuthorWithBooks` selects an author by its id and fetch books associated with the author.

The second method `findAuthorByBookName` searches for authors having a book with the given name.
