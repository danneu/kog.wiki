Out of curiosity, here's how Spark's [usage examples](https://github.com/perwendel/spark) could look in Kog.

## CRUD Example

### Spark

``` java
import static spark.Spark.*;

import java.util.HashMap;
import java.util.Map;
import java.util.Random;

/**
 * A simple CRUD example showing how to create, get, update and delete book resources.
 */
public class Books {

    /**
     * Map holding the books
     */
    private static Map<String, Book> books = new HashMap<String, Book>();

    public static void main(String[] args) {
        final Random random = new Random();

        // Creates a new book resource, will return the ID to the created resource
        // author and title are sent in the post body as x-www-urlencoded values e.g. author=Foo&title=Bar
        // you get them by using request.queryParams("valuename")
        post("/books", (request, response) -> {
            String author = request.queryParams("author");
            String title = request.queryParams("title");
            Book book = new Book(author, title);

            int id = random.nextInt(Integer.MAX_VALUE);
            books.put(String.valueOf(id), book);

            response.status(201); // 201 Created
            return id;
        });

        // Gets the book resource for the provided id
        get("/books/:id", (request, response) -> {
            Book book = books.get(request.params(":id"));
            if (book != null) {
                return "Title: " + book.getTitle() + ", Author: " + book.getAuthor();
            } else {
                response.status(404); // 404 Not found
                return "Book not found";
            }
        });

        // Updates the book resource for the provided id with new information
        // author and title are sent in the request body as x-www-urlencoded values e.g. author=Foo&title=Bar
        // you get them by using request.queryParams("valuename")
        put("/books/:id", (request, response) -> {
            String id = request.params(":id");
            Book book = books.get(id);
            if (book != null) {
                String newAuthor = request.queryParams("author");
                String newTitle = request.queryParams("title");
                if (newAuthor != null) {
                    book.setAuthor(newAuthor);
                }
                if (newTitle != null) {
                    book.setTitle(newTitle);
                }
                return "Book with id '" + id + "' updated";
            } else {
                response.status(404); // 404 Not found
                return "Book not found";
            }
        });

        // Deletes the book resource for the provided id
        delete("/books/:id", (request, response) -> {
            String id = request.params(":id");
            Book book = books.remove(id);
            if (book != null) {
                return "Book with id '" + id + "' deleted";
            } else {
                response.status(404); // 404 Not found
                return "Book not found";
            }
        });

        // Gets all available book resources (ids)
        get("/books", (request, response) -> {
            String ids = "";
            for (String id : books.keySet()) {
                ids += id + " ";
            }
            return ids;
        });
    }

    public static class Book {

        public String author, title;

        public Book(String author, String title) {
            this.author = author;
            this.title = title;
        }

        public String getAuthor() {
            return author;
        }

        public void setAuthor(String author) {
            this.author = author;
        }

        public String getTitle() {
            return title;
        }

        public void setTitle(String title) {
            this.title = title;
        }
    }
}
```

### Kog

Note: Kog doesn't yet support URL :params so I'll use query params instead.

``` kotlin
import java.util.Random

data class Book(val author: String, val title: String)
val books: MutableMap<String, Book> = mutableMapOf()

val router = Router {
    // Insert book (POST /books?author=foo&title=bar)
    post("/books", fun(req: Request): Response {
        val (author, title) = req.query["author"] to req.query["title"]
        if (author == null || title == null) return Response(Status.badRequest)
        val id = Random().nextInt(Integer.MAX_VALUE).toString()
        val book = Book(author, title)
        books[id] = book
        return Response(Status.created)
    })
    // Update book (PUT /books?id=42&title=foo&author=bar)
    put("/books", fun(req: Request): Response {
        val id = req.query["id"] ?: return Response(Status.notFound)
        val book = books[id] ?: return Response(Status.notFound)
        val (newAuthor, newTitle) = req.query["author"] to req.query["title"]
        if (newAuthor == null || newTitle == null) return Response(Status.badRequest)
        books.put(id, Book(newAuthor, newTitle))
        return Response().text("Book with id $id updated")
    })
    // Delete book (DELETE /books?id=42)
    delete("/books", fun(req: Request): Response {
        val id = req.query["id"] ?: return Response(Status.notFound)
        val book = books.remove(id) ?: return Response(Status.notFound)
        return Response().text("Book with id $id deleted")
    })
    // Get book by ID (GET /books?id=42)
    get("/books", fun(req: Request): Response {
        val (author, title) = books[req.query["id"]] ?: return Response(Status.notFound)
        return Response().text("Title: $title, Author: $author")
    })
    // List all books
    get("/books/all") { req ->
        Response().text(books.keys.joinToString(" "))
    }
}

fun main(args: Array<String>) {
    Server(router.handler()).listen(3000)
}
```