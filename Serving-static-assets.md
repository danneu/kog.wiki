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