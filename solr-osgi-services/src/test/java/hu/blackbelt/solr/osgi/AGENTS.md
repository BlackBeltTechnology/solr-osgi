# AGENTS.md — `solr-osgi-services/src/test/java/hu/blackbelt/solr/osgi`

JUnit 5 test of the embedded Solr factory: two cores created from configsets in a Jimfs file system, indexed and queried.

| File | Purpose |
| --- | --- |
| `OsgiSolrFactoryTest.java` | Tests `OsgiSolrFactory.createServer`. `setupClass` copies `target/configsets` into a Jimfs file system, which fails if that directory is missing. Indexes 5 and 2 documents, then `testEmbeddedSolrServerFactory` checks the counts. `teardownClass` swallows all exceptions. |
