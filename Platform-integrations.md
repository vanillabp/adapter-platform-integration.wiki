The VanillaBP SPI (service provider interface) is the API your code uses. Platform integrations add
the parts which depend on the platform your application runs on. These platforms are supported
today:

1. *Spring Boot*: [Learn more...](Spring-Boot-integration)
1. *Quarkus*: [Learn more...](Quarkus-integration)

A platform integration is not a BPMS adapter. The platform integration connects VanillaBP to the
runtime platform of your application. That means dependency injection, configuration and
transactions. A [BPMS adapter](BPMS-adapters) connects VanillaBP to one workflow engine (BPMS =
business process management system). Every adapter runs on every platform listed above.

On both platforms your application takes its versions in the same way: import the BOM (bill of
materials) of your platform first, then the BOMs of VanillaBP. The sections below show the order
and explain why it is the right one.

1. [Taking versions: the platform BOM first](#taking-versions-the-platform-bom-first)<br>
   The BOMs your build imports, and their order, on Spring Boot and on Quarkus.
1. [Why your platform BOM decides](#why-your-platform-bom-decides)<br>
   Which versions the POMs of VanillaBP name, and why they do not overrule your platform.
1. [Which entry Maven takes](#which-entry-maven-takes)<br>
   What Maven does when two places name a version for the same library.
1. [The exception: the Camunda 8 client](#the-exception-the-camunda-8-client)<br>
   The one library VanillaBP chooses for you, on purpose.

## Taking versions: the platform BOM first

A BOM is a POM which only names versions. You import it in `dependencyManagement` and then leave
out the `<version>` of every dependency it names. An application with VanillaBP imports up to three
of them, in this order:

1. The BOM of your platform: `org.springframework.boot:spring-boot-dependencies` or
   `io.quarkus.platform:quarkus-bom`. On Spring Boot you can use `spring-boot-starter-parent` as the
   parent of your project instead. It brings the same versions.
1. `io.vanillabp:vanillabp-bom`, for VanillaBP itself.
1. `io.vanillabp.businesscockpit:business-cockpit-bom`, if your application reports to the
   [Business Cockpit](https://github.com/vanillabp/business-cockpit/wiki). This BOM imports
   `vanillabp-bom` as well. Since your own import of `vanillabp-bom` comes first, the version you
   write there is the one which counts.

The VanillaBP BOMs keep the VanillaBP modules of your application consistent with each other. BPMS
adapters are not part of them. Each adapter has a version of its own, see
[Available BPMS adapters](BPMS-adapters).

On Spring Boot:

```xml
<dependencyManagement>
  <dependencies>
    <!-- 1. the platform; leave this entry out if spring-boot-starter-parent is your parent -->
    <dependency>
      <groupId>org.springframework.boot</groupId>
      <artifactId>spring-boot-dependencies</artifactId>
      <version>${spring-boot.version}</version>
      <type>pom</type>
      <scope>import</scope>
    </dependency>
    <!-- 2. VanillaBP -->
    <dependency>
      <groupId>io.vanillabp</groupId>
      <artifactId>vanillabp-bom</artifactId>
      <version>2.0.0</version>
      <type>pom</type>
      <scope>import</scope>
    </dependency>
    <!-- 3. the Business Cockpit, only if you use it -->
    <dependency>
      <groupId>io.vanillabp.businesscockpit</groupId>
      <artifactId>business-cockpit-bom</artifactId>
      <version>1.0.0</version>
      <type>pom</type>
      <scope>import</scope>
    </dependency>
  </dependencies>
</dependencyManagement>
```

On Quarkus:

```xml
<dependencyManagement>
  <dependencies>
    <!-- 1. the platform -->
    <dependency>
      <groupId>io.quarkus.platform</groupId>
      <artifactId>quarkus-bom</artifactId>
      <version>${quarkus.platform.version}</version>
      <type>pom</type>
      <scope>import</scope>
    </dependency>
    <!-- 2. VanillaBP -->
    <dependency>
      <groupId>io.vanillabp</groupId>
      <artifactId>vanillabp-bom</artifactId>
      <version>2.0.0</version>
      <type>pom</type>
      <scope>import</scope>
    </dependency>
    <!-- 3. the Business Cockpit, only if you use it -->
    <dependency>
      <groupId>io.vanillabp.businesscockpit</groupId>
      <artifactId>business-cockpit-bom</artifactId>
      <version>1.0.0</version>
      <type>pom</type>
      <scope>import</scope>
    </dependency>
  </dependencies>
</dependencyManagement>
```

For Gradle, add each BOM with `implementation platform(...)`. Gradle does not decide by order: by
default the highest version asked for wins. The rules in the next sections are those of Maven.

## Why your platform BOM decides

Each VanillaBP module is built and tested against certain versions of the libraries it uses. Its
published POM names these versions. Your platform BOM still keeps its own versions, because in Maven
an imported BOM beats every version which a dependency brings along. So VanillaBP forces no version
on a library which your platform BOM manages. Spring Boot or Quarkus decide, just as they do for
every other library of your application.

Without the platform BOM, your application gets the versions VanillaBP was tested against. This
works, but it can leave you with a mix. An example: the Quarkus extension of the Camunda 8 adapter
names `httpcore5` in the version of the Quarkus BOM, and next to it the `httpclient5` which the
Camunda client asks for. An application without the Quarkus BOM gets exactly this pair, each version
chosen by a different source. With the Quarkus BOM imported, Quarkus decides for every library it
manages.

## Which entry Maven takes

When more than one place names a version for the same library, Maven decides like this:

1. An entry in your application's own `dependencyManagement` always wins. This is the place to pin
   a single library.
1. Next comes an entry which your project inherits from its parent, for example from
   `spring-boot-starter-parent`. It wins over every BOM your project imports.
1. Between two imported BOMs, the one declared first wins.
1. Only if none of these names the library does Maven take a version which a dependency brings
   along.

Today the VanillaBP BOMs manage only VanillaBP artifacts, and no platform BOM manages those. So the
order between your platform BOM and the VanillaBP BOMs changes nothing today. It would matter only if
a VanillaBP BOM ever managed a library which your platform manages as well. With the platform BOM
first, your platform wins in that case too.

## The exception: the Camunda 8 client

The Camunda 8 adapter is released once per Camunda 8 minor version. Each of these release lines
names its Camunda client in its published POM, on purpose: the client decides which clusters the
line can talk to, so the line and its client belong together. You choose the client by choosing the
line, see
[Which release line to use](https://github.com/vanillabp/camunda8-adapter/wiki#which-release-line-to-use).
