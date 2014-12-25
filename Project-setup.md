## Dependencies

### Play

```scala
libraryDependencies += "com.github.levkhomich" %% "akka-tracing-play" % "0.4"
```

### Spray

```scala
libraryDependencies += "com.github.levkhomich" %% "akka-tracing-spray" % "0.4"
```

### Generic Akka Project

```scala
libraryDependencies += "com.github.levkhomich" %% "akka-tracing-core" % "0.4"
```

### Snapshots

```scala
resolvers += "Sonatype snapshots" at "http://oss.sonatype.org/content/repositories/snapshots/"

libraryDependencies += "com.github.levkhomich" %% "akka-tracing-core" % "0.5-SNAPSHOT" changing()
```

Or, using maven:

```xml
<dependency>
    <groupId>com.github.levkhomich</groupId>
    <artifactId>akka-tracing-core_${project.scala.version}</artifactId>
    <version>0.5-SNAPSHOT</version>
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