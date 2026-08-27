## Runtime considerations

### Classloader isolation

In Spring Boot there is **no classloader isolation** between workflow modules, so you have to avoid classpath conflicts yourself, for classes as well as for resources.

For each workflow module, you must use:
- a unique Java package for all classes, and
- a unique subdirectory for all resources.

By convention, the resource subdirectory is named after the workflow module ID.

Example:

1. Java package: `com.awesomebank.onlinebanking.loanapproval`

Examples of resources belonging to the workflow module and sharing a common directory:

1. Download guidelines: `loan-approval/downloads/guidelines.pdf`
1. Email templates: `loan-approval/templates/confirmation-email.tpl`

---

## Defining a workflow module

A workflow module is defined by a marker text file `META-INF/workflow-module` containing the workflow module ID.

Where that file belongs depends on your project setup:

1. **Single-module project:**<br>
   Create the file in `src/main/resources/META-INF`.

1. **Multi-module project:**
   1. *The multi-module project represents a single use case:*<br>
      Place the file in `src/main/resources/META-INF` of the main Spring Boot application module.
   1. *The multi-module project represents multiple use cases:*<br>
      Place one file per use case in `src/main/resources/META-INF` of each use case module to mark it as a workflow module of its own.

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

### Publishing a workflow module: it brings its own wiring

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

**What the symptoms look like without it.** A workflow service is found because it is a bean [(why)](https://github.com/vanillabp/adapter-platform-integration/blob/main/DECISIONS.md#21-a-workflow-service-is-found-because-it-is-a-bean), so a module nothing scans contributes none. Its BPMN is deployed nevertheless, since the module descriptor and the BPMN files are read from the classpath, and the boot then ends in the wiring validation naming the BPMN tasks no `@WorkflowTask` method serves. That message reads like a forgotten handler while the real cause is a module nobody scanned. An aggregate whose entity is not scanned fails later still, as *Not a managed type*, and a repository which was never created fails as a missing bean of that type.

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

### Where the BPMN files live

Unless configured otherwise, the BPMN files of a workflow module are read from the conventional location `classpath*:<workflow-module-id>/processes/<adapter-id>`. Where the application's own artifact declares the single workflow module, `classpath*:processes/<adapter-id>` is searched as well, whichever of the two holds files. See [the convention and how to deviate from it](Workflow-modules#where-vanillabp-looks-for-bpmn-files).

### Configuration

As described in [Workflow modules](Workflow-modules#configuration), properties specific to a workflow module belong in separate files named after the workflow module ID:

- `loan-approval.properties`
- `loan-approval-prod.properties`
- `loan-approval.yaml`
- `loan-approval-prod.yaml`

Those files behave exactly like standard application property files (see [Spring Boot docs](https://docs.spring.io/spring-boot/reference/features/external-config.html)). Both `.properties` and `.yaml` are supported.

**Limitation:** Multi-document YAML using `spring.config.activate.on-profile` is *not* supported inside workflow module config files. Profile-specific properties must be placed in files using the profile file-name suffix instead (e.g. `loan-approval-prod.yaml`).

#### File locations

Configuration files are searched in several classpath locations. In a single-module project the classpath root (i.e. `src/main/resources/`) is sufficient. In multi-module projects put the file into a subdirectory named after the workflow module ID, the same convention as for all other workflow module resources, which keeps the modules free of classpath conflicts.

The following locations are searched (shown for `loan-approval.yaml`):

1. `loan-approval.yaml` — classpath root
1. `config/loan-approval.yaml` — config directory
1. `loan-approval/loan-approval.yaml` — workflow module subdirectory
1. `loan-approval/config/loan-approval.yaml` — config inside workflow module subdirectory

The same applies to `.properties` files and profile-specific variants.

#### Priority

Within the workflow module those properties are read like any other, and a workflow module ships **defaults**: whatever the application configures wins, whichever file it uses. This is the resulting order (highest priority first):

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

**Note for applications coming from Version 1:** Version 1 answered this the same way; earlier snapshots of Version 2 did not. See [Migrating from Version 1](Migrating-from-version-1#a-workflow-modules-own-files-are-still-defaults).

Level resolution of adapter properties is a different question and unaffected: `vanillabp.workflow-modules.loan-approval.adapters.camunda8.*` beats `vanillabp.adapters.camunda8.*` because it is [the more specific key](Workflow-modules#how-name-clashes-are-avoided), no matter which file either of them stands in. Precedence decides who wins for the *same* key; specificity decides between *different* ones. A module which writes its own `vanillabp.workflow-modules.<its id>.*` therefore still beats an adapter-wide value of the application, and the application takes that back by writing the module-level key itself.
