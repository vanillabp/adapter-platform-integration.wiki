Beyond the VanillaBP SPI, platform integrations provide implementations tailored to the platform you
are running on. Currently supported are:

1. *Spring Boot* — [Learn more...](Spring-Boot-integration)
1. *Quarkus* — [Learn more...](Quarkus-integration)

Do not confuse this with a BPMS adapter. A platform integration binds VanillaBP to the runtime
platform of your application, meaning dependency injection, configuration and transactions, while a
[BPMS adapter](BPMS-adapters) binds it to a concrete workflow engine. Every adapter runs on every
platform listed above.
