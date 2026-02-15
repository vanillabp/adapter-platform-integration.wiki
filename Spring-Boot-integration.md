# Using VanillaBP in Spring Boot Projects

This section explains the minimum you need to know to get VanillaBP running in a Spring Boot project. No theory, no ceremony — just structure and dependencies.

1. [Choose an appropriate project structure](#choose-an-appropriate-project-structure)<br>
   VanillaBP works for both monolithic applications and microservices. It scales from small, single-module projects to large, multi-module Maven or Gradle builds. The chosen setup determines which dependencies are required.
2. [Add the required dependencies to the correct Maven/Gradle modules](#add-the-required-dependencies-to-the-correct-mavengradle-modules)<br>
   VanillaBP provides a small set of dependencies, each with a clearly defined purpose. Add them where they belong — no more, no less.

## Choose an appropriate project structure

VanillaBP supports business process applications built as a monolith or as microservices. Both approaches work for single-module setups as well as for large, multi-module Maven or Gradle projects.

If you use multiple modules, you will typically separate *workflow modules* from the main Spring Boot application. Concrete examples can be found on the [workflow modules explanation](Workflow-modules-in-Spring-Boot#defining-a-workflow-module) page.

To increase decoupling, each workflow module can provide its own configuration files (YAML and/or `.properties`) named after the [workflow module ID](Workflow-modules#workflow-module-id). These files are automatically loaded and merged into the Spring `Environment`, with higher priority than `application.yaml` / `application.properties`. Profile-specific variants (e.g. `loan-approval-prod.yaml`) are supported as well. In multi-module projects, the configuration files can be placed in a subdirectory named after the workflow module ID (e.g. `loan-approval/loan-approval.yaml`), following the same convention used for all other workflow module resources.

The key principle: place everything a workflow module needs into its own configuration files. The `application.yaml` should only contain values that are truly cross-cutting — such as database settings, server configuration, or VanillaBP adapter definitions. Module-specific properties like endpoint URLs, timeouts, or feature flags belong in the module's own files. This way, the workflow module increasingly becomes a self-contained application within the application. See [Configuration](Workflow-modules-in-Spring-Boot#configuration) for details and precedence rules.

## Add the required dependencies to the correct Maven/Gradle modules

Depending on your project structure, you need to add the following dependencies.

1. VanillaBP adapter dependencies:<br>
   For each BPMS used by your application, you must add exactly one corresponding VanillaBP adapter to the main application module (in multi-module setups) or to the single module that builds the Spring Boot application. The adapter dependency transitively includes the VanillaBP Spring Boot integration, so no additional VanillaBP dependency is needed. A list of available adapters can be found at https://www.vanillabp.io.

2. `io.vanillabp:vanillabp-spring-boot-support`:<br>
   This dependency contains the VanillaBP APIs required for compilation. It must be added to pure [workflow modules](Workflow-modules-in-Spring-Boot#defining-a-workflow-module) in multi-module setups.
   By using this dependency, workflow modules remain independent of the concrete BPMS. BPMS-specific APIs are intentionally not available, preventing accidental violations of the hexagonal architecture. Details about the included APIs can be found [here](https://github.com/vanillabp/adapter-platform-integration/tree/main/spring-boot-integration/spring-boot-support).
