Clone project from its official repo:

```bash
git clone https://github.com/openzipkin/zipkin
cd zipkin
```

Tracing extension only requires `collector` service running:

```bash
./bin/collector
```

To actually search and inspect traces, launch `query` and `web` services in different terminal sessions:

```bash
./bin/query
./bin/web
```

Zipkin Web UI will be available at [http://localhost:8080](http://localhost:8080).

More comprehensive setup guide can be found [here](http://zipkin.io/pages/quickstart.html).