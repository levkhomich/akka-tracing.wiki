## Dependencies

### Play

```scala
libraryDependencies += "com.github.levkhomich" %% "akka-tracing-play" % "0.5.1"
```

### Akka HTTP

```scala
libraryDependencies += "com.github.levkhomich" %% "akka-tracing-http" % "0.5.1"
```

### Spray

```scala
libraryDependencies += "com.github.levkhomich" %% "akka-tracing-spray" % "0.5.1"
```

### Generic Akka Project

```scala
libraryDependencies += "com.github.levkhomich" %% "akka-tracing-core" % "0.5.1"
```

### Snapshots

```scala
resolvers += Resolver.sonatypeRepo("snapshots")

libraryDependencies += "com.github.levkhomich" %% "akka-tracing-core" % "0.6-SNAPSHOT" changing()
```

Or, using maven:

```xml
<dependency>
    <groupId>com.github.levkhomich</groupId>
    <artifactId>akka-tracing-core_${project.scala.version}</artifactId>
    <version>0.6-SNAPSHOT</version>
</dependency>
```

Make sure you have [enabled Sonatype snapshots](http://stackoverflow.com/questions/7715321/how-to-download-snapshot-version-from-maven-snapshot-repository).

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