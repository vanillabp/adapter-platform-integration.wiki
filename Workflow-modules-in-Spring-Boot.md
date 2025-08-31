## Runtime considerations

### Classloader isolation

In Spring Boot there is **NO classloader isolation** of workflow modules available. Therefor, developers have to take care about avoiding classpath conflicts. This is necessary for classes as well as resources. So, for each workflow module you have to use a unique package for classes and a unique sub-directory for resources. As a convention this sub-directory is named using the workflow module ID.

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
