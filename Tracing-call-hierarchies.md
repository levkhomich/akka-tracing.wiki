Child request should be filled up by additional tracing info to be properly tracked. 
It also should be properly sampled if it leaves origin actor system (it can be done in HTTP layer using Spray integration, or in any other layer using [corresponding API call](https://github.com/levkhomich/akka-tracing/wiki/Overview#sampling)). Depending on type of child request, you can use following approaches to correctly prepare it.

### Any class mixed with TracingSupport

It's a simple case that requires you to mark child requests using `childOf(parentRequest)` and their responses by `asResponseTo(childRequest)` methods. This case is covered in [following example](https://github.com/levkhomich/activator-akka-tracing/tree/master/src/main/scala/sample/TraceHierarchy.scala).

### HttpRequests made using Spray client

WIP, see [#28](https://github.com/levkhomich/akka-tracing/issues/28)