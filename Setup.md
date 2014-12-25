You will need to setup collector service and provide additional settings in project's config.

## Zipkin

Clone project from its official repo:

```bash
mkdir ~/opt && cd ~/opt
git clone https://github.com/twitter/zipkin.git && cd zipkin
```

Tracing extension only requires `collector` service running:

```bash
bin/collector
```

To actually search and inspect traces, launch `query` and `web` services in different bash sessions:

```bash
bin/query
bin/web
```

Zipkin Web UI will be available via [http://localhost:8080](http://localhost:8080).

More comprehensive setup guide can be found [here](http://twitter.github.io/zipkin/Quickstart.html).

## Project

### SBT

Include extension to the list of your project's dependencies:

```scala
libraryDependencies += "com.github.levkhomich" %% "akka-tracing-core" % "0.4"
```

or, if you want to experiment with snapshot:

```scala
resolvers += "Sonatype snapshots" at "http://oss.sonatype.org/content/repositories/snapshots/"

libraryDependencies += "com.github.levkhomich" %% "akka-tracing-core" % "0.5-SNAPSHOT" changing()
```

### Maven

To use latest stable version:

```xml
<dependency>
    <groupId>com.github.levkhomich</groupId>
    <artifactId>akka-tracing-core_2.10</artifactId>
    <version>0.4</version>
</dependency>
```

To use snapshot:

```xml
<dependency>
    <groupId>com.github.levkhomich</groupId>
    <artifactId>akka-tracing-core_2.11</artifactId>
    <version>0.5-SNAPSHOT</version>
</dependency>
```

Also make sure you've [enabled Sonatype snapshots](http://stackoverflow.com/questions/7715321/how-to-download-snapshot-version-from-maven-snapshot-repository).

### Typesafe config

You will need to define collector's endpoint:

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