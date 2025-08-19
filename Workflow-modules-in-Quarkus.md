## Runtime considerations

### Workflow module ID

Choose a workflow module ID which names the use case to be implemented. This ID will be used in situations in which a certain group of users (e.g. DevOps) will see this ID. Therefor, it should not only identify the workflow module but also give a hint to persons what the workflow module is about without the need for additional context information. Often it is necessary to use shortcuts. In this case you should add a well known prefix which gives the context of this shortcut. This should help people, not aware of this shortcut, to find the right place in your organizations documentation explaining the shortcut.

Examples:
1. *vacation-application*
1. *human-resources-va*
1. *hr-va* (only valid if prefix is a well known shortcut)

The workflow module ID must not contain characters not accepted by any system involved. Therefor it is recommended to use only alphanumeric characters next to hyphen and underscore. Examples of systems are:

1. *file system*: The ID may be used a directory name
1. *BPMS tenant ID*: The ID may be used as a tenant ID in your BPMS.
1. *BPMN element IDs*: In case your BPMS does not support multi-tenancy the ID is used as a prefix for some BPMN elements (BPMN process ID, message ID, etc.) to avoid name clashes.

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
   