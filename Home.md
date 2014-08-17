# Introduction
EMap is a simple way to map your EMF-Objects into a relational datastore like H2, Oracle, Firebird. The mapping between EMF and the datastore is defined using a DSL which as an output generates multiple things:
* Java-Mapping code you can use to fetch, create, update and delete data EMF-Objects
* DDL scripts to create and drop your database
EMap is fully integrated in OSGi and requires an OSGi-Environment to run and while it should run on any OSGi-Framework we're only testing it on Equinox
# Getting started
