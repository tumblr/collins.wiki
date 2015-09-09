# Requirements

Play is currently at version `2.3.9` requiring the following dependencies

    "com.typesafe.play" %% "play-jdbc" % "2.3.9",
    "com.typesafe.play" %% "play-cache" % "2.3.9",
    "com.google.code.findbugs" % "jsr305" % "3.0.0"
    ws

Connection pooling requires `BoneCP`

    "com.jolbox" % "bonecp" % "0.8.0.RELEASE",

Guava library is used to implement in-memory model caching

    "com.google.guava" % "guava" % "18.0",

Both `H2` and `MySQL` databases are supported. `H2` is used for unit and acceptance testing

    "mysql" % "mysql-connector-java" % "5.1.35",
    "com.h2database" % "h2" % "1.4.187",

Javascript and style artifacts rely on `webjars`. _No_ custom styles are used within Colling

    "org.webjars" % "bootstrap" % "3.3.4",
    "org.webjars" % "bootstrap-datepicker" % "1.4.0",
    "org.webjars" % "datatables" % "1.10.7",
    "org.webjars" % "datatables-plugins" % "1.10.7",
    "org.webjars" % "jquery" % "2.1.4",
    "org.webjars" %% "webjars-play" % "2.3.0-3",

`Solr` is used for search in either _embedded_ or _external_ configuration

    "org.apache.solr" % "solr-solrj" % "5.2.0",
    "org.apache.solr" % "solr-core"  % "5.2.0",

`Apache Http Components` is used in multi-collins configuration and with the Softlayer plugin

    "org.apache.httpcomponents" % "httpclient" % "4.5",
    "org.apache.httpcomponents" % "httpmime" % "4.5",
    "commons-net" % "commons-net" % "3.3",

`Snakeyaml` is used for parsing permissions.

    "org.yaml" % "snakeyaml" % "1.15",

`Squeryl` is used for database access. _Callbacks_ rely heavily on use of `Squeryl`

    "org.squeryl" %% "squeryl" % "0.9.5-7",

Unit test are implemented in `Specs2`

    "org.specs2" %% "specs2" % "2.3.13" % "test",

Encryption requires the use of `Bouncy Castle`

    "org.bouncycastle" % "bcprov-jdk16" % "1.46",

`Hazelcast` is used in clustered mode for shared cache and to support the `firehose`

    "com.hazelcast" % "hazelcast" % "3.5.1",

Reporting requires

    "nl.grons" %% "metrics-scala" % "2.1.5",
    "com.addthis.metrics" % "reporter-config" % "2.3.1",

The following dependencies, need to be verified

    "org.jsoup" % "jsoup" % "1.8.2",
    "com.gilt" %% "jerkson" % "0.6.6",

# Setting up you development Environment

## Eclipse

# Building and Testing

# Verifying Docker
