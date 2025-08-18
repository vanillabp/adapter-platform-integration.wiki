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