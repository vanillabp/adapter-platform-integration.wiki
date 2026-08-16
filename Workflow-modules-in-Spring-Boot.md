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

Within the workflow module those properties are used as if they were defined in the global `application.yaml` or `application.properties`. A property defined in a workflow module file overrides the one of the same name in any application property file. This is the resulting order (highest priority first):

1. `loan-approval-prod.yaml`
1. `loan-approval-prod.properties`
1. `loan-approval.yaml`
1. `loan-approval.properties`
1. `application-prod.properties`
1. `application-prod.yaml`
1. `application.properties`
1. `application.yaml`
