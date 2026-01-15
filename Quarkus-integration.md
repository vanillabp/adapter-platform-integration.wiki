# Using VanillaBP in Quarkus Projects

This section explains the minimum you need to know to get VanillaBP running in a Quarkus project. No theory, no ceremony — just structure and dependencies.

1. [Choose an appropriate project structure](#choose-an-appropriate-project-structure)<br>
   VanillaBP works for both monolithic applications and microservices. It scales from small, single-module projects to large, multi-module Maven or Gradle builds. The chosen setup determines which dependencies are required.
2. [Add the required dependencies to the correct Maven/Gradle modules](#add-the-required-dependencies-to-the-correct-mavengradle-modules)<br>
   VanillaBP provides a small set of dependencies, each with a clearly defined purpose. Add them where they belong — no more, no less.

## Choose an appropriate project structure

VanillaBP supports business process applications built as a monolith or as microservices. Both approaches work for single-module setups as well as for large, multi-module Maven or Gradle projects.

If you use multiple modules, you will typically separate *workflow modules* from the main Quarkus application. Concrete examples can be found on the [workflow modules explanation](Workflow-modules-in-Quarkus#defining-a-workflow-module) page.

## Add the required dependencies to the correct Maven/Gradle modules

Depending on your project structure, you need to add the following dependencies.

1. `io.vanillabp:vanillabp-quarkus-integration`:<br>
   This is the core VanillaBP Quarkus extension. Add it to the main application module (in multi-module setups) or to the single module that builds the Quarkus application. It performs validation and wires your business code to the BPMS APIs at build time.

2. VanillaBP adapter dependencies:<br>
   For each BPMS used by your application, you must add exactly one corresponding VanillaBP adapter. Adapters are provided as separate Quarkus extensions and belong in the same module as the Quarkus application build. A list of available adapters can be found at https://www.vanillabp.io.

3. `io.vanillabp:vanillabp-quarkus-support`:<br>
   This dependency contains the VanillaBP APIs required for compilation. It must be added to pure [workflow modules](Workflow-modules-in-Quarkus#defining-a-workflow-module) in multi-module setups (see also [this note](https://github.com/vanillabp/adapter-platform-integration/wiki/Workflow-modules-in-Quarkus#provide-index-for-workflow-modules)).  
   By using this dependency, workflow modules remain independent of the concrete BPMS. BPMS-specific APIs are intentionally not available, preventing accidental violations of the hexagonal architecture. Details about the included APIs can be found [here](https://github.com/vanillabp/adapter-platform-integration/tree/main/quarkus-integration/quarkus-support).
