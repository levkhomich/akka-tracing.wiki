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
