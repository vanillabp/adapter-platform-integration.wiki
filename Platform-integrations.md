The VanillaBP SPI (service provider interface) is the API your code uses. Platform integrations add
the parts which depend on the platform your application runs on. These platforms are supported
today:

1. *Spring Boot*: [Learn more...](Spring-Boot-integration)
1. *Quarkus*: [Learn more...](Quarkus-integration)

A platform integration is not a BPMS adapter. The platform integration connects VanillaBP to the
runtime platform of your application. That means dependency injection, configuration and
transactions. A [BPMS adapter](BPMS-adapters) connects VanillaBP to one workflow engine (BPMS =
business process management system). Every adapter runs on every platform listed above.
