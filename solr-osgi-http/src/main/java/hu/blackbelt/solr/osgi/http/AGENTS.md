# AGENTS.md — `solr-osgi-http/src/main/java/hu/blackbelt/solr/osgi/http`

Solr HTTP integration for OSGi: whiteboard registrations for the admin UI, static content, REST schema API and dispatch filter under one servlet context.

| File | Purpose |
| --- | --- |
| `SolrContentServlet.java` | Serves bundle resources for the Solr admin UI: `doGet` maps the request URI to a resource, defaults to `/index.html`, sets content type by extension, else `application/octet-stream`. Returns 404 when missing. The `admin == null` check is dead, since `substring` never returns null. `mimetypesFileTypeMap` is built and never used. |
| `SolrHttpConfig.java` | Package-private metatype `@interface` with `contextRoot()` (default `/solr`) and `excludePatterns()`, a comma-separated regex list. Its `@ObjectClassDefinition` name is misspelled `Solr HTTP Configration`. |
| `SolrHttpServiceManager.java` | OSGi `@Component(name = "solr.http")`, requires configuration. `activate` registers the HTTP context, static servlet, dispatch filter, admin UI servlet and `/schema/*` REST servlet. Exceptions are logged only, so a failed registration leaves the component active. Field `httpService` is a `@Reference` that is never used. |
| `SolrOsgiDispatchFilter.java` | Extends `SolrDispatchFilter`. The constructor splits `exclude` on commas into regexes; `doFilter` passes a request matching one with `lookingAt` straight to the chain. A null `exclude` disables exclusion. `init` and `destroy` are empty. |
| `SolrOsgiHttpContext.java` | `ServletContextHelper` and `HttpContext` backed by the bundle. `NAME` is `solr`. `handleSecurity` always returns true (`TODO support security`). `getMimeType(null)` throws a NullPointerException at `actualName.equals`. |
