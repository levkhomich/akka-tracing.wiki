## What is it?

A distributed tracing Akka extension based on Twitter's [Zipkin](http://twitter.github.io/zipkin/).
Extension can be used as performance diagnostics or debugging tool for distributed applications.
Sampled traces can contain not only timing info, but custom annotations and key-value pairs,
furthermore, such annotations can be used as filtering parameters in Zipkin's Web UI.

![trace example](https://raw.githubusercontent.com/levkhomich/akka-tracing/gh-pages/screenshots/timeline.png)
![annotations example](https://raw.githubusercontent.com/levkhomich/akka-tracing/gh-pages/screenshots/annotations.png)