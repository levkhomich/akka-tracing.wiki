### Play

Play support is available via:

```scala
libraryDependencies += "com.github.levkhomich" %% "akka-tracing-play" % "0.4"
```

Then you will need to mix `TracingSettings` into your application's global settings:

```scala
object Global extends TracingSettings
```

See [project's activator](https://github.com/levkhomich/activator-play-tracing) for more details.

### Spray

Spray support is available via:

```scala
libraryDependencies += "com.github.levkhomich" %% "akka-tracing-spray" % "0.4"
```

Tracing directives are supplied by [`TracingDirectives`](https://github.com/levkhomich/akka-tracing/blob/master/spray/src/main/scala/com/github/levkhomich/akka/tracing/http/TracingDirectives.scala) trait. It should be mixed in to Spray service actor. Then you can use `tracedHandleWith` and `tracedComplete` directives which do exactly the same thing as original `handleWith` and `complete` but also enable tracing.

Firstly, both directives extract tracing headers from incoming HTTP request. Such headers can be set by zipkin-compatible service (Finagle, for example) and allow to continue external trace. Then, incoming request is sampled and passed into inner route. In case of `tracedComplete`, only requests with explicit tracing headers are processed (it doesn't have access to unmarshalled request), so `tracedHandleWith` should be preferred. After server response, trace is automatically finished.

See [example](https://github.com/levkhomich/activator-akka-tracing/blob/master/src/main/scala/sample/SprayDirectives.scala) from project's activator for implementation details.

### Generic Akka Project

Include extension to the list of your project's dependencies:

```scala
libraryDependencies += "com.github.levkhomich" %% "akka-tracing-core" % "0.4"
```

You will need to [instrument request sampling](https://github.com/levkhomich/akka-tracing/wiki/Overview#sampling).

### Typesafe config

In addition to above, Zipkin collector endpoint should be configured in application's config.

```
akka.tracing {
  host = "localhost"
  port = 9410 # default
}
```

Also you can setup extension to be initialized with actor system (it's not required, though):

```
akka.extensions += "com.github.levkhomich.akka.tracing.TracingExtension"
```
