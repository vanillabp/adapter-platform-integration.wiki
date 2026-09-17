Everything on this page is about one question: where a marker file, a bean definition and a
configuration file have to sit so that Spring Boot finds them. The [workflow modules](Workflow-modules)
page explains what a workflow module is and why it exists.

1. [Runtime considerations](#runtime-considerations)<br>
   What Spring Boot does not isolate for you, and the two conventions which keep modules apart.
1. [Defining a workflow module](#defining-a-workflow-module)<br>
   The marker file, and where it belongs in a single-module and in a multi-module project.
1. [Publishing a workflow module: it brings its own wiring](#publishing-a-workflow-module-it-brings-its-own-wiring)<br>
   What a module consumed by a stranger has to declare, and what the symptoms look like without it.
1. [Where the BPMN files live](#where-the-bpmn-files-live)<br>
   The conventional location, and the second one searched for the application's own module.
1. [Configuration](#configuration)<br>
   The files a module ships, where they are searched, and what beats what.

## Runtime considerations

### Classloader isolation

Spring Boot gives workflow modules no classloader isolation, so you have to avoid classpath conflicts yourself, for classes as well as for resources.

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

1. In a multi-module project which represents a single use case, place the file in `src/main/resources/META-INF` of the main Spring Boot application module.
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
     pom.xml
     src/
       main/
         java/
            ...
   loan-repayment/              -> use case 'loan repayment'
     pom.xml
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
     pom.xml
     src/
       main/
         resources/
           META-INF/
             workflow-module    -> with the text 'online-banking-loan-approval' in it
         java/
            ...
   loan-repayment/              -> use case 'loan repayment'
     pom.xml
     src/
       main/
         resources/
           META-INF/
             workflow-module    -> with the text 'online-banking-loan-repayment' in it
         java/
            ...
   ```

## Publishing a workflow module: it brings its own wiring

A Spring Boot application scans its own package and everything below it. As long as the application sits above the workflow module in the package tree, its beans, entities and repositories are found by accident of that layout. A module which somebody else consumes does not sit there: it is a JAR from a registry, written by another team, in a package the application never heard of.

Such a module says what it contributes, once, and every application using it is spared the knowledge:

```java
@AutoConfiguration
@ComponentScan
@EntityScan
@EnableJpaRepositories(nameGenerator = FullyQualifiedAnnotationBeanNameGenerator.class)
@EnableConfigurationProperties(LoanApprovalProperties.class)
public class LoanApprovalAutoConfiguration {
}
```

registered in a file Spring Boot reads from every JAR on the classpath:

```
META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports
  -> blueprint.workflowmodule.loanapproval.LoanApprovalAutoConfiguration
```

Together with `META-INF/workflow-module` this is the second and last resource of a module which does not live below its own directory, and both locations are prescribed rather than chosen.

**What the symptoms look like without it.** A workflow service is found because it is a bean [(why)](https://github.com/vanillabp/adapter-platform-integration/blob/main/DECISIONS.md#21-a-workflow-service-is-found-because-it-is-a-bean), so a module nothing scans contributes none. Its BPMN is deployed nevertheless, since the module descriptor and the BPMN files are read from the classpath, and the application starts with a WARN per workflow module naming the BPMN processes nothing serves, which is [what such a process costs](Workflow-tasks#a-process-in-the-file-which-nothing-serves). The report reads like a process somebody else owns while the real cause is a module nobody scanned, so it is worth reading whenever a workflow of that module does nothing. It names the classes it found, too: a boot which reports an unclaimed process reads the class files of that module and names every class carrying `@WorkflowService` for the process which never became a bean, with the ways to make it one - which is what turns *my workflow service does nothing* into a line you can act on. An aggregate whose entity is not scanned fails later still, as *Not a managed type*, and a repository which was never created fails as a missing bean of that type.

**What has to be renamed once two modules meet in one application**, none of which the compiler mentions:

| What collides | What it looks like | What to do |
|---|---|---|
| bean names | *conflicts with existing, non-compatible bean definition of same name* | name the beans: `@RestController("loanApprovalApiController")`, and the same for the service and the other classes a module has once per use case |
| repository beans | `BeanDefinitionOverrideException` for `aggregateRepository` | `@EnableJpaRepositories(nameGenerator = FullyQualifiedAnnotationBeanNameGenerator.class)`, which names them after their class |
| JPA entities | *Duplicate entity name* | `@Entity(name = "LoanRepayment")`, because one persistence unit cannot hold two entities called `Aggregate` |
| HTTP paths | the second mapping wins or the boot fails | one path prefix per module |
| identifiers inside the BPMS | nothing, until two workflows are mixed up | [name clash avoidance](Workflow-modules#how-name-clashes-are-avoided) |

**The fallback**, for a module which brings no auto-configuration: the application declares `@ComponentScan`, `@EntityScan` and `@EnableJpaRepositories` naming the module's packages. It works, and it means the application knows things about a module which it should not - every consumer of that module has to know them again.

**What else belongs into a published module:** its configuration per environment (`<module-id>-<profile>.yaml`, see [Configuration](#configuration) below) and, where it owns tables, its own schema management, initialized by that same auto-configuration.

## Where the BPMN files live

Unless configured otherwise, the BPMN files of a workflow module are read from the conventional location `classpath*:<workflow-module-id>/processes/<adapter-id>`. Where the application's own artifact declares the single workflow module, `classpath*:processes/<adapter-id>` is searched as well, whichever of the two holds files. See [the convention and how to deviate from it](Workflow-modules#where-vanillabp-looks-for-bpmn-files).

## Configuration

As described in [Workflow modules](Workflow-modules#configuration), properties specific to a workflow module belong in separate files named after the workflow module ID:

- `loan-approval.properties`
- `loan-approval-prod.properties`
- `loan-approval.yaml`
- `loan-approval-prod.yaml`

Those files behave exactly like standard application property files (see [Spring Boot docs](https://docs.spring.io/spring-boot/reference/features/external-config.html)). Both `.properties` and `.yaml` are supported.

One thing they cannot do: multi-document YAML using `spring.config.activate.on-profile` is not supported inside workflow module config files. Put profile-specific properties into files carrying the profile as a file-name suffix instead, `loan-approval-prod.yaml` for example.

#### File locations

Configuration files are searched in several classpath locations. In a single-module project the classpath root (i.e. `src/main/resources/`) is sufficient. In multi-module projects put the file into a subdirectory named after the workflow module ID, the same convention as for all other workflow module resources, which keeps the modules free of classpath conflicts.

The following locations are searched (shown for `loan-approval.yaml`):

1. `loan-approval.yaml` — classpath root
1. `config/loan-approval.yaml` — config directory
1. `loan-approval/loan-approval.yaml` — workflow module subdirectory
1. `loan-approval/config/loan-approval.yaml` — config inside workflow module subdirectory

The same applies to `.properties` files and profile-specific variants.

The two `config` locations are read here and nowhere on Quarkus, which searches the classpath
root and the subdirectory named after the workflow module and nothing else. A workflow module is
a library and the platform it ends up on is not always the one it was built on, so a file in a
`config` directory arrives there where nobody reads it. The boot names such a file of yours
together with the place it belongs at, which is the same path one directory up. Moving it there
makes the module work on both platforms, see
[workflow modules in Quarkus](Workflow-modules-in-Quarkus#file-locations).

A profile-specific file is read here on its own, `loan-approval-prod.yaml` without
`loan-approval.yaml` included. Quarkus is stricter and reads it only where the file without the
profile lies next to it, so a workflow module meant for both platforms ships that file as well,
and an empty one is enough. The boot names a file of yours which a Quarkus application would
skip, see [workflow modules in Quarkus](Workflow-modules-in-Quarkus#file-locations).

#### Priority

Within the workflow module those properties are read like any other, and a workflow module ships defaults: whatever the application configures wins, whichever file it uses. This is the resulting order (highest priority first):

1. system properties (`-Dloan-approval.risk.threshold=…`)
1. environment variables
1. everything the application configures, in Spring Boot's [own order](https://docs.spring.io/spring-boot/reference/features/external-config.html): its `application.*` files on the classpath and next to the runner, locations added with `spring.config.import` or `spring.config.additional-location`, and `defaultProperties`
1. `loan-approval-prod.yaml`
1. `loan-approval-prod.properties`
1. `loan-approval.yaml`
1. `loan-approval.properties`

The property sources of a workflow module are appended at the end of the environment, which is why the middle line can stay that vague: the module does not have to know what the application brings, it loses against all of it, including sources added by a starter or another `EnvironmentPostProcessor`. Both directions of that rule are in daily use:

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

Version 1 answered this the same way; earlier snapshots of Version 2 did not. An application coming from version 1 finds the detail under [Migrating from Version 1](Migrating-from-version-1#a-workflow-modules-own-files-are-still-defaults).

Level resolution of adapter properties is a different question and unaffected: `vanillabp.workflow-modules.loan-approval.adapters.camunda8.*` beats `vanillabp.adapters.camunda8.*` because it is [the more specific key](Workflow-modules#how-name-clashes-are-avoided), no matter which file either of them stands in. Precedence decides who wins for the *same* key; specificity decides between *different* ones. A module which writes its own `vanillabp.workflow-modules.<its id>.*` therefore still beats an adapter-wide value of the application, and the application takes that back by writing the module-level key itself.
