## What is a workflow module?

For each use-case to be implemented, the BPMN and the underlying implementation form a unit called workflow module. A simple application will consist of only one workflow module. Typically, workflow modules are distinct use cases forming together the entire application. Examples are different workflows of a taxi-ride like the main workflow of the ride and secondary workflows as changing the pickup time or cancelling the taxi-ride. In the sense of a hexagonal architecture, each use case should use interfaces to interact with others if required. So, it is up to you to decide which part of your application is an independent workflow module. *As a rule of thumb: If different teams could implement those use cases then they should be separate workflow modules.*

To encapsulate a workflow module in its runtime environment (e.g. Spring boot container, JEE application container) all configuration and dependencies necessary are bundled as if it was a standalone application. Therefore, each workflow module should be an independent Maven/Gradle module (jar) containing classes and resources (e.g. the BPMN file).

*Hint:* Encapsulation in the manner of workflow modules does not mean separation at runtime! Whether there is also separation at runtime depends on the platform.

## What is a workflow module good for?

1. **Encapsulation:** As mentioned a workflow module must not directly interact with other workflow modules, but instead uses well-defined APIs. Introducing the concept of a workflow module makes you as a developer aware of this separation and makes you think about the borders of your use cases. In the end this improves the stability of the application since changing one use case (in case of a change request) will not effect other use cases. This is one of the main goals of hexagonal architecture.
1. **Avoid name clashes**: If multiple teams develop multiple processes it might happen that names of BPMN objects (BPMN process ID, BPMN event name, etc.) are used twice unintended. Typically, this can only be avoided by inter team communication. To get rid of this, names used in workflow module are mapped either to a specific scope of visibility (e.g. multi-tenancy) or transparently prefixed to avoid clashes.
1. **Scopes of visibility**: Some BPMS support scopes of visibility. Each workflow module can map to a separate scope. In case of DevOps teams, users can be permitted to only see workflows of their responsibility. The simplifies operation to the teams.
1. **Separation at runtime**: A workflow module might have its own classloader for additional isolation at runtime. The availability of this feature depends on the platform at which VanillaBP is used. Currently, at no platform this is available but might be introduced in the future.

## Do I need to defined a workflow module?

Yes. It is needed for communication with the underlying BPMS. At least your entire business processing application is one workflow module. This concept can also be found in other systems for the same reason (e.g. Kafka defines group IDs for communication).

If there is more than one business use case covered by your application it is up to you, whether to separate them into workflow modules or not. However, in the sense of readability and maintainability of your application you should consider to introduce modules with clear defined borders (internal APIs, etc.) and if it makes sense to you, you can also mark them as a workflow module.

## Building a workflow module

### Maven/Gradle

Each workflow module is an independent Maven/Gradle module (jar). If the module does not contain the entire application but only
the use case the workflow module is about (e.g. in a multi-module setup) then it should follow this rules:

1. Only add dependencies to make the compiler happy. The runtime dependencies have to be added by the main application module.
1. Runtime dependencies for tests have to be scope "test".
1. Make the workflow module a encapsulated bundle holding:
   1. Classes to run the use case the workflow module is about.
   1. BPMS resources (BPMN files, etc.) driven by or driving those classes (see [VanillaBP SPI](https://github.com/vanillabp/spi-for-java)).
   1. Configuration files only needed by the workflow module (see [Configuration](#configuration)).

### Workflow module ID

Each workflow module has its own ID. This identifier is used to define scopes of visibility and to avoid name-clashes.
Choose a workflow module ID which names the use case to be implemented. This ID will be used in situations in which a certain group of users (e.g. DevOps) will see this ID. Therefor, it should not only identify the workflow module but also give a hint to persons what the workflow module is about without the need for additional context information. Often it is necessary to use shortcuts. In this case you should add a well known prefix which gives the context of this shortcut. This should help people, not aware of this shortcut, to find the right place in your organizations documentation explaining the shortcut.

Examples for the use case *loan approval* of department online banking:
1. *loan-approval*: self explaining ID
1. *onlinebanking-loan-approval*: self explaining ID with self explaining context prefix
1. *onlinebanking-la*: self explaining context prefix with shortcut `la` which has to be well known to members of online banking department
1. *ob-la* shortcut `ob` has to be well known in the organization as `onlinebanking`

The workflow module ID must not contain characters not accepted by any system involved. Therefor it is recommended to use only alphanumeric characters next to hyphen and underscore. Examples of systems are:

1. *file system*: The ID may be used as a directory name.
1. *BPMS tenant ID*: The ID may be used as a tenant ID in your BPMS.
1. *BPMN element IDs*: In case your BPMS does not support multi-tenancy the ID is used as a prefix for some BPMN elements (BPMN process ID, message ID, etc.) to avoid name clashes.

## Configuration

When using typical application platforms like Spring Boot or Quarkus the configuration of the application is stored in property files (e.g. `application.yaml`). Typically, there are properties specific to a target environment (running on your local machine, development- or production environment) and properties common to all those environments. To activate them a runtime *profile* has to be choosen (e.g. `java -Dspring.profiles.active=prod`) and files providing (e.g. `application-prod.yaml`) adding properties or overriding some common properties.

Since workflow modules are kind of a encapsulated application about a specific use case, properties only used by the workflow modules should be kept within the workflow module. Otherwise configuration is spread across multiple Maven/Gradle modules and hard to overlook and maintain. VanillaBP platform integration extends the default mechanism to load additional properties from files bundled in the workflow module. Instead of the name `application`, the workflow module ID is used as a file name. Also profiles are taken into account. Examples are:

- `loan-approval.properties`
- `loan-approval-prod.properties`
- `loan-approval.yaml`
- `loan-approval-prod.yaml`

So, every property only needed by the loan approval workflow module has to be place in one of those files. If there is a property derived from a common property (e.g. a URL having the same path in all environments but the hostname is different) then substitution may be used:

- `application-prod.yaml`:
  ```yaml
  external-systems:
    banking:
      hostname: prod.awesomebank.com
  ```
- `loan-approval-prod.yaml`:
  ```yaml
  loan-approval:
    banking:
      base-url: https://${external-systems.banking.hostname}/api/v1
  ```

*Hint:* The mechanism of property file loading and the conventions about it is specific to each platform. Checkout the respective link of the section [Platforms](#platforms) for details.

### Platforms

Checkout the documentation specific to the platform you use for details how to define a workflow module:
1. [Spring Boot](Workflow-modules-in-Spring-Boot)
1. [Quarkus](Workflow-modules-in-Quarkus)
