## Runtime considerations

### Classloader isolation

In Spring Boot, there is **no classloader isolation** between workflow modules. Therefore, developers must take care to avoid classpath conflicts. This applies to both classes and resources.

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
