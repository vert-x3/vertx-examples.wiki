Welcome to the vertx-examples wiki!

As specified in the docs at http://vertx.io/docs/vertx-core/groovy/#_running_verticles_from_the_command_line
if you want to enable eventBus (HazelCast), then add the `-cluster` switch to your script. Example:

    $ cd vertx-examples/core-examples/src/main/groovy/io/vertx/example/core/eventbus
    $ vertx start pointtopoint/sender.groovy -cluster
    $ vertx run pointtopoint/receiver.groovy -cluster

## Groovy Examples

Most of the examples assume you are running them from the `vertx` [command line tool](http://vertx.io/download/) --but if you want to run them via `groovy` instead, then add these lines:

    @Grab("io.vertx:vertx-core:3.4.1")
    import io.vertx.core.Vertx

    Vertx vertx = Vertx.vertx()

And for some reason, the Web examples also require this:

    @Grab("io.vertx:vertx-auth-oauth2:3.4.1")
    import io.vertx.ext.auth.oauth2.OAuth2Auth
