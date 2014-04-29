Every message's trace lifecycle consists of several stages:

1. *Sampling*. Before actual trace is created, message needs to be successfully sampled. Such mechanism allows setup tracing extension to sample only some part of messages to reduce overhead when used in production environment.
1. *Annotating*. Any (created) trace can be annotated by basic and binary annotations. Basic annotations contain timestamp and description and can be displayed in timeline. Binary annotations are key-value pairs attached to trace itself.
1. *Submitting*. After some message was explicitly marked as response to traced message, corresponding trace is sent to (external) collector service. If response remains unspecified, trace will be sent anyway after some timeout. Any annotations written to already submitted trace are ignored.

## API Setup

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

Sampling is performed using `trace.sample(msg)` (0.2) or `trace.sample(msg, serviceName, rpcName)` (0.3) method. Recommended way of message sampling is to call this method as soon as you can after message was received by your actor system. Sampling rate can be changed using `akka.tracing.sample-rate` config parameter.

## Annotating traces

There are several methods allowing you to annotate traces:

1. version 0.2 only. `trace.recordRPCName(msg, serviceName, rpcName)` - names request's span by `rpcName` and marks that it belongs to `serviceName`.
1. `trace.record(msg, annotation)` - attaches string annotation to message trace timeline. Such annotations can be used by `annotation` filter in Web UI.
1. `trace.recordKeyValue(msg, key, value)` - annotates trace by key-value pair, where value can be represented by String, Short, Int, Long, Boolean, Double or Array[Byte]. This kind of annotations can be used by `key-value` filter in Web UI.
1. `trace.recordException(msg, exception)` - pipes exception stack trace to message trace timeline.

## Submitting

After you mark that message processing was finished by marking response with `someMessage.asResponseTo(request)`. Corresponding trace will be closed and submitted to collector service.

## Examples

- [Scala API](https://github.com/levkhomich/activator-akka-tracing/tree/master/src/main/scala/org/example)
- [Java API](https://github.com/levkhomich/activator-akka-tracing/tree/master/src/main/java/org/example/javaapi)