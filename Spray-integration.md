Spray support available only in snapshot version. SBT dependency:

```scala
resolvers += "Sonatype snapshots" at "http://oss.sonatype.org/content/repositories/snapshots/"

libraryDependencies += "com.github.levkhomich" %% "akka-tracing-spray" % "0.3-SNAPSHOT" changing()
```

Tracing directives are supplied by [`TracingDirectives`](https://github.com/levkhomich/akka-tracing/blob/master/spray/src/main/scala/com/github/levkhomich/akka/tracing/http/TracingDirectives.scala) trait. It should be mixed with Spray service actor. Then you can use `tracedHandleWith` and `tracedComplete` directives which do exact the same thing as original `handleWith` and `complete` but also enable tracing.

Firstly, both directives extract tracing headers from incoming HTTP request. Such headers can be set by zipkin-compatible service (Finagle, for example) and allow to continue external trace. Then, incoming request is sampled and passed into inner route. In case of `tracedComplete`, only requests with explicit tracing headers are processed (it doesn't have access to unmarshalled request), so `tracedHandleWith` should be preferred. After server response, trace is automatically finished.

See [example](https://github.com/levkhomich/activator-akka-tracing/blob/master/src/main/scala/sample/SprayDirectives.scala) from project's activator for implementation details.