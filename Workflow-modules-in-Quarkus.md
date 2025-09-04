## Runtime considerations

### Classloader isolation

In Quarkus there is **NO classloader isolation** of workflow modules available. Therefor, developers have to take care about avoiding classpath conflicts. This is necessary for classes as well as resources. So, for each workflow module you have to use a unique package for classes and a unique sub-directory for resources. As a convention this sub-directory is named using the workflow module ID.

Example:
1. Java-Package `com.awesomebank.onlinebanking.loanapproval`

Examples of resources of the workflow module having a common directory:
1. Guidelines for download: `loan-approval/downloads/guidelines.pdf`
1. E-mail templates: `loan-approval/templates/confirmation-email.tpl`

## Define a workflow module

A workflow module is defined by creating a marker text file `META-INF/workflow-module` containing the workflow module ID.

Depending on your project setup the file can be placed at different locations:

1. **Single module project:**<br>
   Simply create the file in `src/main/resources/META-INF`.
1. **Multi module project:**
   1. *The multi module project is about one use case:*<br>
      Place the file in `src/main/resources/META-INF` of the main Spring Boot application module.
   1. *The multi module project is about multiple use cases:*<br>
      Place multiple files in `src/main/resources/META-INF` of each use case module to mark it as a separate workflow module.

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

In a Maven/Gradle multi-module setup, a workflow module is typically a separate sub-module and therefor not processed by `quarkus-maven-plugin`. One has to build a *Jandex index* to make `quarkus-maven-plugin` (run by the main module) aware of all the classes and resources provided by the sub-module. Add this to your sub-module:

```xml
  <build>
    <plugins>
      <plugin>
        <groupId>io.smallrye</groupId>
        <artifactId>jandex-maven-plugin</artifactId>
        <version>3.3.0</version>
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
      <version>0.0.1-SNAPSHOT</version>
    </dependency>
  </dependencies>
```

This dependency brings this into your project:
1. The [VanillaBP SPI](https://github.com/vanillabp/spi-for-java)
1. The Jakarta enterprise CDI-API
1. Helper classes only used during development for the best user expirience

### Configuration

As mentioned in [Workflow modules](Workflow-modules#configuration) the properties specific to a workflow module should be placed in separate files named using the workflow module ID:

- `loan-approval.properties`
- `loan-approval-prod.properties`
- `loan-approval.yaml`
- `loan-approval-prod.yaml`

Everything about those files is the same as standard application property files (see [Quarkus docs](https://quarkus.io/guides/config-reference)). Supported formats are `.properties` and, if Quarkus extension `quarkus-config-yaml` is added, `.yaml` files.

Within the workflow module those properties can be used as if the were defined in the global `application.yaml` or `application.properties` files. Properties defined in those workflow module specific files override equally named properties defined in any application properties file. This order of evaluation is:

1. `application.properties`
1. `application-prod.properties`
1. `loan-approval.properties`
1. `loan-approval-prod.properties`
1. `application.yaml`
1. `application-prod.yaml`
1. `loan-approval.yaml`
1. `loan-approval-prod.yaml`
