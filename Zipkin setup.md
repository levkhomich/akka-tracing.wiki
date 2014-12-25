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
