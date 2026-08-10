## Supported platforms

Beyond the VanillaBP SPI, platform integrations provide implementations tailored to the platform you are running on.  

Currently supported platforms are:
1. *Spring Boot* — [Learn more...](Spring-Boot-integration)
1. *Quarkus* — [Learn more...](Quarkus-integration)

*Not to be confused with BPMS adapters:* a platform integration binds VanillaBP to the runtime platform of your
application (dependency injection, configuration, transactions), while a [BPMS adapter](BPMS-adapters) binds it to
a concrete workflow engine. Every adapter runs on every platform listed above.