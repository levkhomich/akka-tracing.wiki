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

## Sampling

*This step can be skipped if you are using one of integration modules (i.e. Play or Spray).*

Sampling is performed using `trace.sample(msg, serviceName, rpcName)` method. It's recommended to call this method right after message was received by your actor system. Sampling rate can be changed using `akka.tracing.sample-rate` config parameter or disabled by `akka.tracing.enabled` key.

## Annotating traces

There are several methods allowing you to annotate traces:

1. `trace.record(msg, annotation)` - attaches string annotation to message trace timeline. Such annotations can be used by `annotation` filter in Web UI.
1. `trace.recordKeyValue(msg, key, value)` - annotates trace by key-value pair, where value can be represented by String, Short, Int, Long, Boolean, Double or Array[Byte]. This kind of annotations can be used by `key-value` filter in Web UI.
1. `trace.recordException(msg, exception)` - writes exception's stack trace to trace.

## Submitting

After you mark that message processing was finished by marking response with `someMessage.asResponseTo(request)` or, if you have no response, with `trace.finish(request)`. Corresponding trace will be closed and submitted to collector service.

## Examples

- [Scala API](https://github.com/levkhomich/activator-akka-tracing/tree/master/src/main/scala/sample)
- [Java API](https://github.com/levkhomich/activator-akka-tracing/tree/master/src/main/java/sample/javaapi)