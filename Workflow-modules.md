## What is a workflow module?

For each use-case to be implemented, the BPMN and the underlying implementation form a unit called workflow module. A simple application will consist of only one workflow module. Typically, workflow modules are distinct use cases forming together the entire application. Examples are different workflows of a taxi-ride like the main workflow of the ride and secondary workflows as changing or cancelling the taxi-ride. In the sense of a hexagonal architecture, each use case should use interfaces to influence the others if required. So, it is up to you to decide which part of your application is an independent workflow module. *As a rule of thumb: If different teams could implement those use cases then they should be separate workflow modules.*

To encapsulate a workflow module in its runtime environment (e.g. Spring boot container, JEE application container) all configuration and dependencies necessary are bundled as if it were a standalone application. Therefore, each workflow module should be an independent Maven/Gradle module (jar) containing classes and resources (e.g. the BPMN file). *Hint:* Encapsulation in the manner of workflow modules does not mean separation at runtime! Whether there is also separation at runtime depends on the platform.

## What is a workflow module good for?

1. **Encapsulation:** As mentioned a workflow module must not directly interact with other workflow modules, instead using well-defined APIs. Introducing the concept of a workflow module makes you as a developer aware of this separation and makes you think about the borders of your use cases. In the end this improves the stability of the application since changing one use case (in case of a change request) will not effect other use cases. This is one of the main goals of hexagonal architecture.
1. **Scopes of visibility**: Some BPMS support scopes of visibility. Each workflow module can map to a separate scope. In case of DevOps teams, users can be permitted to only see workflows of their responsibility. The simplifies operation to the teams.
1. **Avoid name clashes**: If multiple teams develop multiple processes it might happen that names of BPMN objects (BPMN process ID, BPMN event name, etc.) a used twice unintended. This is not wanted and can only be avoided by inter team communication. To get rid of this, names used in workflow module are mapped either to a specific scope of visibility or transparently prefixed to avoid clashes.
1. **Separation at runtime**: A workflow module might have its own classloader for additional isolation at runtime. The availability of this feature depends on the platform at which VanillaBP is used. Currently, at no platform this is available but might be introduced in the future.

## How to define a workflow module?

Each workflow module is an independent Maven/Gradle module (jar). Additionally, each workflow module has its own ID. This identifier is used to define scopes of visibility and to avoid name-clashes.

Checkout the documentation of the integration into the platform you use for details how to define a workflow module:
1. [Spring Boot](../tree/main/spring-boot-integration)
1. [Quarkus](../tree/main/quarkus-integration)
