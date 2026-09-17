Everything on this page is about one question: where a marker file, an index and a configuration
file have to sit so that Quarkus finds them. The [workflow modules](Workflow-modules) page explains
what a workflow module is and why it exists.

1. [Runtime considerations](#runtime-considerations)<br>
   What Quarkus does not isolate for you, and the two conventions which keep modules apart.
1. [Defining a workflow module](#defining-a-workflow-module)<br>
   The marker file, and where it belongs in a single-module and in a multi-module project.
1. [Provide index for workflow modules](#provide-index-for-workflow-modules)<br>
   Why a sub-module needs a Jandex index, and what it needs one for.
1. [A shared base class does not move your workflow module](#a-shared-base-class-does-not-move-your-workflow-module)<br>
   Which class decides the module of a workflow service, and what the index has to do with it.
1. [A workflow service which is no bean stops the build](#a-workflow-service-which-is-no-bean-stops-the-build)<br>
   Why this platform meets a forgotten `@ApplicationScoped` while building rather than while starting.
1. [Publishing a workflow module](#publishing-a-workflow-module)<br>
   What a module consumed by a stranger has to bring, which is little, and what still collides.
1. [Where the BPMN files live](#where-the-bpmn-files-live)<br>
   The conventional location, and why a module's own test needs no property for it.
1. [Configuration](#configuration)<br>
   The files a module ships, where they are searched, and the ordinals which order them.

## Runtime considerations

### Classloader isolation

Quarkus gives workflow modules no classloader isolation, so you have to avoid classpath conflicts yourself, for classes as well as for resources.

Give each workflow module a Java package of its own for all its classes, and a subdirectory of its own
for all its resources. By convention that subdirectory is named after the workflow module ID. For the
*loan approval* module of an online banking application that reads:

1. Java package `com.awesomebank.onlinebanking.loanapproval`
1. Download guidelines in `loan-approval/downloads/guidelines.pdf`
1. Email templates in `loan-approval/templates/confirmation-email.tpl`

## Defining a workflow module

A workflow module is defined by a marker text file `META-INF/workflow-module` containing the workflow module ID.

Where that file belongs depends on your project setup:

1. In a single-module project, create the file in `src/main/resources/META-INF`.
1. In a multi-module project which represents a single use case, place the file in `src/main/resources/META-INF` of the main Quarkus application module.
1. In a multi-module project which represents several use cases, place one file per use case in `src/main/resources/META-INF` of each use case module, which marks it as a workflow module of its own.

Examples: *Microservice for online banking processes*
1. Project name `online-banking`
1. Single-module project:
   ```
   pom.xml
   src/
     main/
       resources/
         META-INF/
           workflow-module    -> with the text 'online-banking' in it
   ...
   ```
1. Multi-module project having all processes in one workflow module:
   ```
   pom.xml
   main-application/            -> main application
     pom.xml                    -> having dependencies to 'loan-approval' and 'loan-repayment'
     src/
       main/
         resources/
           META-INF/
             workflow-module    -> with the text 'online-banking' in it
   loan-approval/               -> use case 'loan approval'
     pom.xml                    -> add 'jandex-maven-plugin' - see next heading
     src/
       main/
         java/
            ...
   loan-repayment/              -> use case 'loan repayment'
     pom.xml                    -> add 'jandex-maven-plugin' - see next heading
     src/
       main/
         java/
            ...
   ...
   ```
1. Multi-module project having one workflow module per use case:
   ```
   pom.xml
   main-application/            -> main application
     pom.xml                    -> having dependencies to 'loan-approval' and 'loan-repayment'
      src/
       main/
         java/
            ...
   loan-approval/               -> use case 'loan approval'
     pom.xml                    -> add 'jandex-maven-plugin' - see next heading
     src/
       main/
         resources/
           META-INF/
             workflow-module    -> with the text 'online-banking-loan-approval' in it
         java/
            ...
   loan-repayment/              -> use case 'loan repayment'
     pom.xml                    -> add 'jandex-maven-plugin' - see next heading
     src/
       main/
         resources/
           META-INF/
             workflow-module    -> with the text 'online-banking-loan-repayment' in it
         java/
            ...
   ```

## Provide index for workflow modules

In a Maven/Gradle multi-module setup a workflow module is typically a separate sub-module and therefore not processed by `quarkus-maven-plugin`. Build a *Jandex index* to make `quarkus-maven-plugin` (run by the main module) aware of the classes the sub-module provides.

The Jandex index is only necessary for the discovery of `@WorkflowService` annotated classes (and other classes, like `AggregatePersistenceAware` implementations and the resolver beans named by `@MultiInstanceElement(resolverBean = ...)`) inside sub-modules. It is *not* necessary for the detection of the workflow module itself: the `META-INF/workflow-module` file is registered as an application-archive marker, so sub-modules containing only the descriptor and resources (e.g. BPMN files and configuration) are detected even without an index. This also means Gradle users, who cannot use the `jandex-maven-plugin`, only need to provide an index (e.g. using the [Jandex Gradle plugin](https://github.com/kordamp/jandex-gradle-plugin)) if the sub-module contains classes to be discovered.

Add this to your sub-module:

```xml
  <build>
    <plugins>
      <plugin>
        <groupId>io.smallrye</groupId>
        <artifactId>jandex-maven-plugin</artifactId>
        <version>3.6.0</version>
        <executions>
          <execution>
            <!-- every sub-module has to build its own index -->
            <id>make-index-to-be-processed-by-quarkus-in-main-module</id>
            <goals>
              <goal>jandex</goal>
            </goals>
          </execution>
        </executions>
      </plugin>
    </plugins>
  </build>
```

With the plugin in place, the sub-module needs only the dependencies which make the compiler happy. For *VanillaBP* that is, next to your workflow module's own dependencies:

```xml
  <dependencies>
    <dependency>
      <groupId>io.vanillabp</groupId>
      <artifactId>vanillabp-quarkus-support</artifactId>
      <version>2.0.0</version>
    </dependency>
  </dependencies>
```

The dependency brings into your project:
1. The [VanillaBP SPI](https://github.com/vanillabp/spi-for-java)
1. The Jakarta enterprise CDI-API
1. Helper classes used during development only, for the best developer experience

## A shared base class does not move your workflow module

A workflow service belongs to the workflow module of the archive its class sits in, and the class in question is the one you wrote `@WorkflowService` onto or the one you extended such a class into. So a library shipping an annotated base class for several applications to build on does not pull those applications' workflow services into the library's module: each subclass stays in the JAR it was compiled into, and that JAR's `META-INF/workflow-module` decides. The build resolves that itself, because the Jandex index reports the class an annotation sits on and knows nothing about `@Inherited`. [(why)](https://github.com/vanillabp/adapter-platform-integration/blob/main/DECISIONS.md#32-the-workflow-service-is-the-class-which-serves-not-the-class-which-declares)

The index is what this depends on: a subclass in a sub-module without one is a subclass the build never sees, and the abstract base class is then a declaration nobody serves, which the build says in as many words.

## A workflow service which is no bean stops the build

Knowing its bean set while building is what lets Quarkus be stricter than a warning here. Every class carrying `@WorkflowService` has to be satisfied by a bean of that type or of a subtype, and where none is, the build fails naming the class - a missing `@ApplicationScoped`, or a class the index reports without anything ever producing it. Nothing of that kind reaches a start, so a workflow service which does nothing is a case this platform does not have.

Spring Boot cannot answer the same question while building, so it answers it while starting: the report about [a process in the file which nothing serves](Workflow-tasks#a-process-in-the-file-which-nothing-serves) names the class there. Both messages point at the same section, and the difference is only when you meet them.

## Publishing a workflow module

A module which somebody else consumes needs nothing beyond the index above: its classes become visible to the build of the application, and CDI resolves beans by type, so two modules never fight over a bean name. What does collide once two modules meet in one application is everything named outside the type system - JPA entity names (`@Entity(name = "LoanRepayment")`, because one persistence unit cannot hold two entities called `Aggregate`), HTTP paths, and the identifiers the BPMS sees ([name clash avoidance](Workflow-modules#how-name-clashes-are-avoided)). The counterpart of this section for the other platform is [Publishing a workflow module](Workflow-modules-in-Spring-Boot#publishing-a-workflow-module-it-brings-its-own-wiring).

## Where the BPMN files live

Unless configured otherwise, the BPMN files of a workflow module are read from the conventional location `classpath*:<workflow-module-id>/processes/<adapter-id>`. Where the application's own artifact declares the single workflow module, `classpath*:processes/<adapter-id>` is searched as well, whichever of the two holds files. See [the convention and how to deviate from it](Workflow-modules#where-vanillabp-looks-for-bpmn-files).

That second location matters for testing: a workflow module tested inside its own Maven module is the root application archive of that test, so it counts as "the application IS the workflow module" - while its BPMN files sit below the module ID, where the packaged application needs them. Both are searched, so the module's own test needs no `resources-location` property.

## Configuration

As described in [Workflow modules](Workflow-modules#configuration), properties specific to a workflow module belong in separate files named after the workflow module ID:

- `loan-approval.properties`
- `loan-approval-prod.properties`
- `loan-approval.yaml`
- `loan-approval-prod.yaml`

Those files behave exactly like standard application property files (see [Quarkus docs](https://quarkus.io/guides/config-reference)). `.properties` is supported out of the box, `.yaml` once the Quarkus extension `quarkus-config-yaml` is added.

#### File locations

Configuration files are searched in several classpath locations. In a single-module project the classpath root (i.e. `src/main/resources/`) is sufficient. In multi-module projects put the file into a subdirectory named after the workflow module ID, the same convention as for all other workflow module resources, which keeps the modules free of classpath conflicts.

The following locations are searched (shown for `loan-approval.yaml`):

1. `loan-approval.yaml` — classpath root
1. `config/loan-approval.yaml` — config directory
1. `loan-approval/loan-approval.yaml` — workflow module subdirectory
1. `loan-approval/config/loan-approval.yaml` — config inside workflow module subdirectory

The same applies to `.properties` files and profile-specific variants.

Those four are styles and none of them ranks above another, so the same file may lie in
exactly one of them. A workflow module which ships `loan-approval.yaml` at the classpath root
and in `config` ends the boot, with a message naming both places and asking for one of them to
go. A ranking would leave you with a setting whose file you cannot see from the outside.

Quarkus and Spring Boot read the same four places, so a workflow module keeps its style
whichever platform it runs on.

A profile-specific file needs the file without the profile next to it. Quarkus reads
`loan-approval-prod.yaml` only where `loan-approval.yaml` lies in the same directory of the same
jar, so a workflow module which ships the first one alone ships settings nobody reads. The
application names such a file when it starts, and an empty `loan-approval.yaml` next to it is
enough to fix it. Spring Boot reads the file on its own, which is why a module built there can
arrive here with the file missing.

#### Priority

Within the workflow module those properties are read like any other, and a workflow module ships defaults: whatever the application configures wins, whichever file it uses. Quarkus orders its config sources by an *ordinal*, and the module's files sit below every file of the application (highest priority first):

| Source | Ordinal |
|---|---|
| system properties (`-Dloan-approval.risk.threshold=…`) | 400 |
| environment variables | 300 |
| `.env` next to the runner | 295 |
| `config/application.yaml` next to the runner | 265 |
| `config/application.properties` next to the runner | 260 |
| `application.yaml` on the classpath | 255 |
| `application.properties` on the classpath | 250 |
| **`loan-approval.yaml` on the classpath** | **235** |
| **`loan-approval.properties` on the classpath** | **230** |
| `META-INF/microprofile-config.properties` | 100 |

Profiles are not extra rows: Quarkus loads `name-prod.ext` a tick above `name.ext`, so `loan-approval-prod.yaml` beats `loan-approval.yaml` and `application-prod.yaml` beats `application.yaml`, each within its own band. The gap between 235 and 250 is what keeps the two bands apart however many profiles are active.

Both directions of that rule are in daily use:

```yaml
# application-prod.yaml of the application
urls:
  external-system: https://es.com

# loan-approval.yaml inside the module's jar
loan-approval:
  external-system:
    url: ${urls.external-system}          # resolved against the application
    timeout: PT10S                        # a default the application may override
```

```yaml
# application-prod.yaml of the application
loan-approval:
  external-system:
    timeout: PT30S                        # ... and here it does
```

Earlier snapshots of Version 2 used 256 and 251, one tick *above* the application's classpath files, and Spring Boot answered the question differently again. Both platforms now agree.

Level resolution of adapter properties is a different question and unaffected: `vanillabp.workflow-modules.loan-approval.adapters.camunda8.*` beats `vanillabp.adapters.camunda8.*` because it is [the more specific key](Workflow-modules#how-name-clashes-are-avoided), no matter which file either of them stands in. Precedence decides who wins for the *same* key; specificity decides between *different* ones. A module which writes its own `vanillabp.workflow-modules.<its id>.*` therefore still beats an adapter-wide value of the application, and the application takes that back by writing the module-level key itself.
