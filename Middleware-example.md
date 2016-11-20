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
