You can use snapshot versions published to Sonatype repo. For example:

```scala
resolvers += "Sonatype snapshots" at "http://oss.sonatype.org/content/repositories/snapshots/"

libraryDependencies += "com.github.levkhomich" %% "akka-tracing-core" % "0.5-SNAPSHOT" changing()
```

Or, using maven:

```xml
<dependency>
    <groupId>com.github.levkhomich</groupId>
    <artifactId>akka-tracing-core_2.11</artifactId>
    <version>0.5-SNAPSHOT</version>
</dependency>
```

Also make sure you've [enabled Sonatype snapshots](http://stackoverflow.com/questions/7715321/how-to-download-snapshot-version-from-maven-snapshot-repository).