# AI-Fi Server API

The Server API is the gateway role in the original AI-Fi cluster design. Its overview describes routing between the web client and persistence layer, access checks and requests to worker services.

[Read the original server overview](docs/original-overview.md) · [Web client archive](https://github.com/kunleulysses/aifi-web-client)

### What the archive establishes

The historical overview records responsibilities and an intended service setup. This snapshot contains documentation. Reproducing the service would require the router or application entry point, its dependency manifest and a configuration contract describing its connections.

A clone can list the tracked application inputs alongside the overview.

```sh
git ls-files -- docs/original-overview.md package.json 'src/**' 'server/**' 'snap/**'
```

The overview is the only matching file in this revision. No API endpoints or access-control behavior have been verified from this repository.
