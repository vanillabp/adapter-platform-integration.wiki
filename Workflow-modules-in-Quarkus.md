## Runtime considerations

### Classloader isolation

In Quarkus there is **NO classloader isolation** of workflow modules available. Therefor, developers have to take care about avoiding classpath conflicts. This is about classes as well as resources. So, for each workflow module you have to use a unique package for classes and a unique sub-directory for resources. As a convention this sub-directory is named using the workflow module ID.

Example:
1. Package `com.myorganisation.hr.vacationapplication`
1. Guidelines for download: `vacation-application/downloads/guidelines.pdf`
1. E-mail templates: `vacation-application/templates/confirmation-email.tpl`

## Define a workflow module

A workflow module is defined by creating a marker text file `META-INF/workflow-module` containing the workflow module ID.

Depending on your project setup the file can be placed at different locations:

1. **Single module project:**<br>
   Simply create the file in `src/main/resources/META-INF`.
1. **Multi module project:**
   1. *The multi module project is about one use case:*<br>
      Place the file in `src/main/resources/META-INF` of the main Quarkus application module.
   1. *The multi module project is about multiple use cases:*<br>
      Place multiple files in `src/main/resources/META-INF` of each use case module to mark it as a separate workflow module.

Examples: *Microservice for human resources processes*
1. Project name `human-resources-processes`
1. Single module project:
   `src/main/resources/META-INF/workflow-module`
1. Multi module project containing all processes in on workflow module:
   