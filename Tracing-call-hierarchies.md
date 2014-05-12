Single actor system
-------------------

It's a simple case that requires you to mark child requests using `childOf(parentRequest)` and their responses by `asResponseTo(childRequest)` methods. This case is covered in [following example](https://github.com/levkhomich/activator-akka-tracing/tree/master/src/main/scala/sample/TraceHierarchy.scala).

Multiple actor systems
----------------------

In addition to previous step, you should sample requests coming from external actor system to save tracing context locally. It can be implemented in HTTP layer using Spray integration, or in any other layer using [corresponding API call](https://github.com/levkhomich/akka-tracing/wiki/Overview#sampling).