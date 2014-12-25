### Sampling

Before a trace is created, message needs to pass sampling phase. This mechanism allows to trace only some part of messages to reduce overhead when used in production environment. Sample rate can be set using application config.

### Annotating

Any trace can be annotated by basic and binary annotations. Basic annotations contain timestamp and description and can be displayed on a timeline. Binary annotations are key-value pairs attached to trace itself. Following example shows both of them:

![annotations example](https://raw.githubusercontent.com/levkhomich/akka-tracing/gh-pages/screenshots/annotations.png)

### Submitting

After some message was explicitly marked as response to traced message, corresponding trace is sent to (external) collector service. If response remains unspecified, trace will be sent anyway after some timeout. Any annotations written to already submitted trace are ignored.
