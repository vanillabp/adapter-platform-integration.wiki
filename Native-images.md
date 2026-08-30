# Running a VanillaBP application as a native image

The Quarkus integration of VanillaBP builds into a native image, and an application using it needs nothing beyond the usual Quarkus command. What is worth reading is what an image carries on your behalf and what a profile still decides once the binary exists. A resource which is not in the image does not announce itself: it is simply not there, and your application runs on its defaults.

1. [Building the image](#building-the-image)<br>
   One command, and nothing of VanillaBP to configure for it.
2. [What the extension puts into the image](#what-the-extension-puts-into-the-image)<br>
   The BPMN files of your workflow modules and the configuration files they ship, wherever those files live.
3. [What a profile decides once the image is built](#what-a-profile-decides-once-the-image-is-built)<br>
   Almost everything is read when the binary runs. The two exceptions are worth knowing before you package.
4. [Your application's own profile files](#your-applications-own-profile-files)<br>
   `application-tenant.yaml` is the file a binary does not read by itself, and three ways lead to the values in it.
5. [What your BPMS adapter adds](#what-your-bpms-adapter-adds)<br>
   Each adapter registers what its own client needs, and one of them does not support native images at all.

## Building the image

```shell
mvn package -Dquarkus.native.enabled=true -Dquarkus.native.container-build=true
```

There is nothing to configure for VanillaBP. The container build needs no GraalVM on your machine, the builder image brings one.

## What the extension puts into the image

A native image carries only the resources it was told about while it was built. Two lists of them come from VanillaBP.

The first holds the BPMN files of every workflow module. They are indexed while the application is built anyway, because `resources-location` is read when it runs and a packaged application cannot be searched for `**/*.bpmn` at that point.

The second holds the configuration files of every workflow module: the file named after the [workflow module ID](Workflow-modules#workflow-module-id) and every profile-specific variant of it, at the classpath root as well as in a directory named after the ID, as `.yaml`, `.yml` and `.properties`, in your application's own archive as much as in the JAR of a workflow module packaged as its own Maven module. It is the same list dev mode watches for hot reload, handed to the image builder unchanged. A file watched in dev mode and missing from the binary would be a workflow module whose settings apply while you develop and are quietly the defaults in production, so there is one list and not two.

MongoDB is optional here, and in a native image "optional" is stricter than on the JVM: GraalVM resolves every method a linked class refers to while it builds. A single call into the MongoDB driver, made from code every application runs, would end the build of an application which keeps its workflow aggregates in a relational database. VanillaBP reaches everything MongoDB-specific through beans the extension registers only where `quarkus-mongodb-client` is on the classpath, so an application without MongoDB never links the driver. An application with it keeps the startup checks it had before, the warning about a deployment which is no replica set among them.

## What a profile decides once the image is built

Configuration is read when the binary runs, not when it is built, with the exceptions in the last two rows:

| Where a value lives | In a running binary |
|---|---|
| a system property or an environment variable | read, as on the JVM |
| `application.yaml` and the `%profile:` sections in it | read; `-Dquarkus.profile=<name>` at the binary picks the section |
| a workflow module's `<id>.yaml` or `<id>.properties` and their `<id>-<profile>` variants | read; `-Dquarkus.profile=<name>` at the binary picks among them, and a variant beats the plain file exactly as on the JVM |
| `application-<profile>.yaml` or `application-<profile>.properties` | not read, see below |
| what Quarkus itself decides while building, the kind of a datasource or which extensions are in | fixed in the image; a profile changing one of those needs an image of its own |

Quarkus warns when the profile a binary is started with differs from the profile its image was built with. That warning is about the last row, and it is worth reading rather than silencing. Everything above the row does follow the profile of the run.

## Your application's own profile files

Quarkus resolves the list of its own configuration files while the image is built, so `application-tenant.yaml` is part of a binary only if `tenant` was active during that build. Choosing a profile when the binary starts switches values and sections, it adds no further file. On the JVM the same application reads that file, which is what makes the difference easy to miss, so a native build of a VanillaBP application reports which of those files it is leaving out and names three ways to the values in them:

1. Move the values into a `%tenant:` section of `application.yaml`. That file is part of every image, and `-Dquarkus.profile=tenant` at the binary picks the section. One image then serves every profile, which is the smallest change wherever a profile carries values only.
2. Build one image per profile, `-Dquarkus.profile=tenant`. The binary needs no argument at all when it starts. This is the way when the profile also changes something Quarkus decides while building.
3. Keep the file, put it into the image with `quarkus.native.resources.includes=application-*.yaml` and name it when the binary starts, `-Dsmallrye.config.locations=application-tenant.yaml`.

VanillaBP deliberately does not load those files itself. They are Quarkus' own, a second loading mechanism next to it would bring its own precedence and its own surprises, and each of the three ways above is a one-line change in your application.

Measured on 2026-08-30 with Quarkus 3.39, on the binary of the platform's own native-image test: an `application-tenant.yaml` which is inside the image is still not read when the binary is started with `-Dquarkus.profile=tenant` alone, and it is read as soon as `-Dsmallrye.config.locations` names it. Embedding the file is therefore not enough by itself, which is what makes the third way two settings rather than one. The configuration files of workflow modules behave differently, and they do so because the extension puts them into the image and VanillaBP loads them itself.

## What your BPMS adapter adds

An adapter registers what its own client needs, and its wiki says what that is and what it costs:

- Camunda 8 registers the BPMN parser's message bundles and schemas, the gRPC providers behind the service loader and the types Jackson builds the cluster's answers from: [native images](https://github.com/camunda-community-hub/vanillabp-camunda8-adapter/wiki/Configuration#native-images).
- Camunda 7 has no native images at all, and that will not change: [Quarkus: JVM mode only](https://github.com/camunda-community-hub/vanillabp-camunda7-adapter/wiki/Deviations#quarkus-jvm-mode-only).
