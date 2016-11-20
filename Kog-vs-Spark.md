Out of curiosity, here's how Spark's [usage examples](https://github.com/perwendel/spark) could look in Kog.

Helps me reflect on basic functionality that's missing in Kog or things that need improvement.

## Basic Routing Example

### Spark

```  java
import static spark.Spark.*;

/**
 * A simple example just showing some basic functionality
 */
public class SimpleExample {

    public static void main(String[] args) {

        //  port(5678); <- Uncomment this if you want spark to listen to port 5678 instead of the default 4567

        get("/hello", (request, response) -> "Hello World!");

        post("/hello", (request, response) ->
            "Hello World: " + request.body()
        );

        get("/private", (request, response) -> {
            response.status(401);
            return "Go Away!!!";
        });

        get("/users/:name", (request, response) -> "Selected user: " + request.params(":name"));

        get("/news/:section", (request, response) -> {
            response.type("text/xml");
            return "<?xml version=\"1.0\" encoding=\"UTF-8\"?><news>" + request.params("section") + "</news>";
        });

        get("/protected", (request, response) -> {
            halt(403, "I don't think so!!!");
            return null;
        });

        get("/redirect", (request, response) -> {
            response.redirect("/news/world");
            return null;
        });

        get("/", (request, response) -> "root");
    }
}
```

### Kog

``` kotlin
val router = Router {
    get("/hello") { Response().text("Hello World!") }
    post("/hello") { req -> Response().text("Hello world: ${req.utf8}") }
    get("/private") { Response(Status.unauthorized).text("Go away") }
    // TODO: URL :params (req.params) aren't yet implemented in kog
    // get("/users/:name") { req -> Response().text("Selected user: ${req.params["name"]}") }
    // get("/news/:category") { req -> Response().setHeader("Content-Type", "text/xml").setBody(ResponseBody.String("""<?xml version="1.0" encoding="UTF-8"?><news>""" + req.params["section"] + "</news>")) }
    get("/protected") { Response(Status.forbidden) }
    get("/redirect") { Response().redirect("/new/world") }

}

fun main(args: Array<String>) {
    Server(router.handler()).listen(3000)
}
```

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

## Middleware Example

### Spark

``` java
import static spark.Spark.*;

import java.util.HashMap;
import java.util.Map;

/**
 * Example showing a very simple (and stupid) authentication filter that is
 * executed before all other resources.
 *
 * When requesting the resource with e.g.
 *     http://localhost:4567/hello?user=some&password=guy
 * the filter will stop the execution and the client will get a 401 UNAUTHORIZED with the content 'You are not welcome here'
 *
 * When requesting the resource with e.g.
 *     http://localhost:4567/hello?user=foo&password=bar
 * the filter will accept the request and the request will continue to the /hello route.
 *
 * Note: There is a second "before filter" that adds a header to the response
 * Note: There is also an "after filter" that adds a header to the response
 */
public class FilterExample {

    private static Map<String, String> usernamePasswords = new HashMap<String, String>();

    public static void main(String[] args) {

        usernamePasswords.put("foo", "bar");
        usernamePasswords.put("admin", "admin");

        before((request, response) -> {
            String user = request.queryParams("user");
            String password = request.queryParams("password");

            String dbPassword = usernamePasswords.get(user);
            if (!(password != null && password.equals(dbPassword))) {
                halt(401, "You are not welcome here!!!");
            }
        });

        before("/hello", (request, response) -> response.header("Foo", "Set by second before filter"));

        get("/hello", (request, response) -> "Hello World!");

        after("/hello", (request, response) -> response.header("spark", "added by after-filter"));
    }
}
```

### Kog

``` kotlin
val users: Map<String, String> = mapOf("foo" to "password1", "bar" to "password2")

val router = Router {
    group("/hello") {
        // Only applies when request hits GET /hello
        use { handler -> fun(req: Request): Response {
            // Check ?user ?password combo
            val (user, password) = Pair(req.query["user"], req.query["password"])
            val isAuthentic = (users[user]?.equals(password) ?: false)
            if (!isAuthentic) { return Response(Status.unauthorized).text("You are not welcome here") }

            // Let downstream handler handle the request
            val response = handler(req)

            // Add response headers
            response.setHeader("Foo", "Set in middleware")
            response.setHeader("Spark", "Set in middleware")

            return response
        }}
        get("/") { Response().text("Hello World!") }
    }
}

fun main(args: Array<String>) {
    Server(router.handler()).listen(3000)
}
```

## Serving Static Assets

### Spark

``` java
import static spark.Spark.*;

public class StaticResources {

    public static void main(String[] args) {

        // Will serve all static file are under "/public" in classpath if the route isn't consumed by others routes.
        // When using Maven, the "/public" folder is assumed to be in "/main/resources"
        staticFileLocation("/public");

        get("/hello", (request, response) -> "Hello World!");
    }
}
```

### Kog

``` kotlin
import com.danneu.kog.batteries.serveStatic

val router = Router {
    use(serveStatic("public"))
    get("/hello") { Response().text("Hello World!") }
}

fun main(args: Array<String>) {
    Server(router.handler()).listen(3000)
}
```