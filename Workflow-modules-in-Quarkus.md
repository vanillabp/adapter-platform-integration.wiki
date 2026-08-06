## Runtime considerations

### Classloader isolation

In Quarkus, there is **no classloader isolation** between workflow modules. Therefore, developers must take care to avoid classpath conflicts. This applies to both classes and resources.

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

A workflow module is defined by creating a marker text file named `META-INF/workflow-module` containing the workflow module ID.

Depending on your project setup, the file must be placed in different locations:

1. **Single-module project:**<br>
   Create the file in `src/main/resources/META-INF`.

1. **Multi-module project:**
   1. *The multi-module project represents a single use case:*<br>
      Place the file in `src/main/resources/META-INF` of the main Spring Boot application module.
   1. *The multi-module project represents multiple use cases:*<br>
      Place one file per use case in `src/main/resources/META-INF` of each use case module to mark it as a separate workflow module.

Examples: *Microservice for online banking processes*
1. Project name `online-banking`
1. Single module project:
   ```
   pom.xml
   src/
     main/
       resources/
         META-INF/
           workflow-module    -> with the text 'online-banking' in it
   ...
   ```
1. Multi module project containing all processes in on workflow module:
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
1. Multi module project having a workflow module for each use case:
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

### Provide index for workflow modules

In a Maven/Gradle multi-module setup, a workflow module is typically a separate sub-module and therefor not processed by `quarkus-maven-plugin`. One has to build a *Jandex index* to make `quarkus-maven-plugin` (run by the main module) aware of all the classes provided by the sub-module.

*Note:* The Jandex index is only necessary for the discovery of `@WorkflowService` annotated classes (and other classes, like `AggregatePersistenceAware` implementations) inside sub-modules. It is *not* necessary for the detection of the workflow module itself: the `META-INF/workflow-module` file is registered as an application-archive marker, so sub-modules containing only the descriptor and resources (e.g. BPMN files and configuration) are detected even without an index. This also means Gradle users, who cannot use the `jandex-maven-plugin`, only need to provide an index (e.g. using the [Jandex Gradle plugin](https://github.com/kordamp/jandex-gradle-plugin)) if the sub-module contains classes to be discovered.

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

With this plugin in place, the sub-module needs only those dependencies to make the compiler happy. For *VanillaBP* this is, next to your workflow module's dependencies:

```xml
  <dependencies>
    <dependency>
      <groupId>io.vanillabp</groupId>
      <artifactId>vanillabp-quarkus-support</artifactId>
      <version>2.0.0-SNAPSHOT</version>
    </dependency>
  </dependencies>
```

This dependency brings this into your project:
1. The [VanillaBP SPI](https://github.com/vanillabp/spi-for-java)
1. The Jakarta enterprise CDI-API
1. Helper classes only used during development for the best user expirience

### Where the BPMN files live

Unless configured otherwise, the BPMN files of a workflow module are read from the conventional location — `classpath*:<workflow-module-id>/processes/<adapter-id>`, respectively `classpath*:processes/<adapter-id>` if the application's own artifact declares the single workflow module. See [the convention and how to deviate from it](Workflow-modules#where-vanillabp-looks-for-bpmn-files).

### Configuration

As mentioned in [Workflow modules](Workflow-modules#configuration) the properties specific to a workflow module should be placed in separate files named using the workflow module ID:

- `loan-approval.properties`
- `loan-approval-prod.properties`
- `loan-approval.yaml`
- `loan-approval-prod.yaml`

Everything about those files is the same as standard application property files (see [Quarkus docs](https://quarkus.io/guides/config-reference)). Supported formats are `.properties` and, if Quarkus extension `quarkus-config-yaml` is added, `.yaml` files.

#### File locations

Configuration files are searched in multiple classpath locations. In a single-module project, placing the file at the classpath root (i.e. `src/main/resources/`) is sufficient. In multi-module projects, the file should be placed in a subdirectory named after the workflow module ID, following the same convention used for all other workflow module resources. This avoids classpath conflicts between modules.

The following locations are searched (shown for `loan-approval.yaml`):

1. `loan-approval.yaml` — classpath root
1. `loan-approval/loan-approval.yaml` — workflow module subdirectory

The same applies to `.properties` files and profile-specific variants.

#### Priority

Within the workflow module those properties can be used as if they were defined in the global `application.yaml` or `application.properties` files. Properties defined in those workflow module specific files override equally named properties defined in any application properties file. This order of evaluation is:

1. `application.properties`
1. `application-prod.properties`
1. `loan-approval.properties`
1. `loan-approval-prod.properties`
1. `application.yaml`
1. `application-prod.yaml`
1. `loan-approval.yaml`
1. `loan-approval-prod.yaml`
