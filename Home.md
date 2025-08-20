## Things to learn about VanillaBP before you start:

VanillaBP is about hexagonal architecture in the context of business processing applications. **It will decouple your application from the BPMS you are using to protect your business from external influences.** It supports you to achieve this goal by introducing some things simplifying your business application. We advise you to get to know these things to get the most out of VanillaBP for you:

1. **SPI for Java:**<br>
   This is the Java API, which consists of interfaces, annotations, and enumerations. Here you will find
   [how to use VanillaBP](https://github.com/vanillabp/spi-for-java) in your business applications ([SPI](https://en.wikipedia.org/wiki/Service_provider_interface) means Service Provider Interface).
   <br>&nbsp;
1. **Workflow modules:**<br>
   For each use-case to be implemented, the BPMN and the underlying implementation form a unit called workflow module.
   A workflow module is encapsulated and distinct to other workflow modules. It is used to provide a scope
   for each module to avoid name-clashes (e.g for BPMN Process IDs and BPMN event names) even if the BPMS used
   does not provide a mechanism to support scopes out of the box (e.g. multi-tenancy). [Learn more...](Workflow-modules)
   <br>&nbsp;
1. **Things specific to a certain VanillaBP platform integration:**<br>&nbsp;
   1. [Spring Boot](Spring-Boot-integration)
   1. [Quarkus](Quarkus-integration)
   <br>&nbsp;
