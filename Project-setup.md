## Dependencies

**Play**

```scala
libraryDependencies += "com.github.levkhomich" %% "akka-tracing-play" % "0.4"
```

**Spray**

```scala
libraryDependencies += "com.github.levkhomich" %% "akka-tracing-spray" % "0.4"
```

**Generic Akka Project**

```scala
libraryDependencies += "com.github.levkhomich" %% "akka-tracing-core" % "0.4"
```

## Configuration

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
