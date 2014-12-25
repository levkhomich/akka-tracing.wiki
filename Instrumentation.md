## Marking traceable messages

### Scala

All you need is to mark all traceable messages your system uses with `TracingSupport` trait and mix all actors from which you want to annotate your traces with `ActorTracing`.

### Java

While you can access all tracing features from Java API, it can be confusing sometimes.

You have two options on how to mark your traceable messages:
- extend `japi.TracingSupport`
- implement `BaseTracingSupport` and it's methods as it done in [`japi.TracingSupport`](https://github.com/levkhomich/akka-tracing/blob/master/core/src/main/java/com/github/levkhomich/akka/tracing/japi/TracingSupport.java)

To access extension itself, define `trace` field:
```Java
TracingExtensionImpl trace = (TracingExtensionImpl) TracingExtension.apply(context().system());
```

## Additional steps

### Play

`TracingSettings` should be mixed in to your application's global settings:

```scala
object Global extends TracingSettings
```

Use `PlayActorTracing` instead of `ActorTracing`. Additionally, you can mix `PlayControllerTracing` in to controllers to support tracing features.

### Spray

Routes handling traced requests should be changed to use tracing directives.

Tracing directives are supplied by [`TracingDirectives`](https://github.com/levkhomich/akka-tracing/blob/master/spray/src/main/scala/com/github/levkhomich/akka/tracing/http/TracingDirectives.scala) trait. It should be mixed in to Spray service actor. Then you can use `tracedHandleWith` and `tracedComplete` directives which do exactly the same thing as original `handleWith` and `complete` but also enable tracing.

Firstly, both directives extract tracing headers from incoming HTTP request. Such headers can be set by zipkin-compatible service (Finagle, for example) and allow to continue external trace. Then, incoming request is sampled and passed into inner route. In case of `tracedComplete`, only requests with explicit tracing headers are processed (it doesn't have access to unmarshalled request), so `tracedHandleWith` should be preferred. After server response, trace is automatically finished.

### Other

If you not using Play or Spray, sampling needs to be instrumented explicitly using `trace.sample(msg, serviceName, rpcName)`. It's recommended to call this method right after message was received by your actor system. Sampling rate can be changed using `akka.tracing.sample-rate` config parameter or disabled by `akka.tracing.enabled` key.

## Annotating traces

There are several methods allowing you to annotate traces:

1. `trace.record(msg, annotation)` - attaches string annotation to message trace timeline. Such annotations can be used by `annotation` filter in Web UI.
1. `trace.recordKeyValue(msg, key, value)` - annotates trace by key-value pair, where value can be represented by String, Short, Int, Long, Boolean, Double or Array[Byte]. This kind of annotations can be used by `key-value` filter in Web UI.
1. `trace.recordException(msg, exception)` - writes exception's stack trace to trace.

## Customising names

Request's class simple name is used as a span name by default. You can change it by overriding `BaseTracingSupport.spanName` method. Service name written to span can be changed by overriding `ActorTracing.serviceName`.

## Submitting

After you mark that message processing was finished by marking response with `someMessage.asResponseTo(request)` or, if you have no response, with `trace.finish(request)`. Corresponding trace will be closed and submitted to collector service.

## Examples

- [activator template](https://github.com/levkhomich/activator-play-tracing) showing Play integration;
- [activator template](https://github.com/levkhomich/activator-akka-tracing) showing Scala and Java APIs, Spray integration;
- [Spray integration](https://github.com/levkhomich/activator-akka-tracing/blob/master/src/main/scala/sample/SprayDirectives.scala)
- [Scala API](https://github.com/levkhomich/activator-akka-tracing/tree/master/src/main/scala/sample)
- [Java API](https://github.com/levkhomich/activator-akka-tracing/tree/master/src/main/java/sample/javaapi)