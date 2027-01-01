# AGENTS.md — `solr-osgi-services/src/main/java/hu/blackbelt/solr/osgi`

OSGi services that create and manage an embedded Solr `CoreContainer`: configset resolution, core start/stop, `solr.xml` generation and the container manager component.

| File | Purpose |
| --- | --- |
| `OsgiConfigSetService.java` | `ConfigSetService` subclass. `locateInstanceDir(cd)` resolves `cd.getConfigSet()` under `instancePath`, else uses `cd.getInstanceDir()`. Throws `SolrException` when the configset directory is missing. |
| `OsgiSolrFactory.java` | Static factory: `createServer`, `stopServer`, `getServer`, `createCoreContainer`, `setupJvmMetrics`. `createCoreContainer` sets `coreConfigService` and `solrHome` by reflection; an `IllegalAccessException` is only logged. The `stopServer` javadoc describes creating a core. |
| `SolrCoreContainerConfig.java` | Package-private metatype `@interface`, name `Solr container manager`. Defaults: `solrHome` `/tmp/solr`, `configSetBaseDir` `configsets`, `shardHandleFactoryClass` `HttpShardHandlerFactory`. Many `int` attributes use `-1` as the unset sentinel. |
| `SolrCoreContainerManager.java` | `@Component(name = "solr.corecontainer")` that builds the `CoreContainer` in a Jimfs file system. Bundles with the `Solr-Configset` header and `solr.core` configurations start and stop cores. `startCore` marks a core started before `createServer` and does not clear it on failure. |
| `SolrXmlGenerator.java` | Builds `solr.xml` text in `getSolrXml(SolrCoreContainerConfig)`. Bugs: `getInfoHandler` writes name `collectionHandler`; `getShareSchema` writes name `sharedLib`; `getSharedLib` checks `coreRootDirectory`; `getShardHandlerFactory` is emitted twice when `zkRun` or `zkHost` is set; `shardHandleFactoryClass` lands inside `solrcloud`. |
