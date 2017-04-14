Welcome to the vertx-examples wiki!

## Groovy Examples

Most of the examples assume you are running them from the `vertx` [command line tool](http://vertx.io/download/) --but if you want to run them via `groovy` instead, then add these lines:

    @Grab("io.vertx:vertx-core:3.4.1")
    import io.vertx.core.Vertx

    Vertx vertx = Vertx.vertx()

And for some reason, the Web examples also require this:

    @Grab("io.vertx:vertx-auth-oauth2:3.4.1")
    import io.vertx.ext.auth.oauth2.OAuth2Auth
