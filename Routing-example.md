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