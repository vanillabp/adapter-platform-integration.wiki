# Extensions

A **BPMS adapter** connects VanillaBP to one BPMS. An **extension** is everything else that wants to take part in
your workflow modules' deployment: it sees the same BPMN models the adapter sees, may wire its own annotations
against them, and starts and stops alongside the adapter. The
[VanillaBP Business Cockpit](https://github.com/vanillabp/business-cockpit) is the reference case — it needs to know
which workflows and user tasks exist in order to show them, which is exactly what the deployment of a workflow
module reveals.

You need this page if you build such an integration. As an application developer you only add its dependency and
configure it as its own documentation describes.

## What an extension plugs into

Deploying a workflow module runs a pipeline per BPMN file, driven by the adapter of each configured BPMS:

```
readBpmn → prepareBpmn → wireBpmn → deployResources → startWorkflowProcessing
```

An extension participates in two of those steps, through the interface
`io.vanillabp.integration.extension.spi.ExtensionWiringService<BPMN, PC>`:

| Method | Called | Purpose |
|---|---|---|
| `getModelType()` | at wiring time | the BPMN model type this extension understands, e.g. Camunda 7's `BpmnModelInstance` |
| `getProcessContextType()` | at wiring time | the adapter's processing context type this extension expects |
| `getOrder()` | once, at startup | ordering among all wiring services of the same model type (default `0`) |
| `wireBpmn(module, filename, bpmnProcessId, model, context)` | per executable BPMN process | inspect the model and wire your own SPI against it |
| `startWorkflowProcessing(module, context)` | after the module was deployed | start whatever consumes your wiring (listeners, workers, ...) |
| `stopWorkflowProcessing(module, context)` | on graceful shutdown (default: nothing) | stop it again |

A **BPMS adapter is "a wiring service with deployment"**: `AdapterDeploymentService<BPMN, PC>` extends
`ExtensionWiringService<BPMN, PC>` and adds reading, preparing and deploying the models. Everything below therefore
applies to adapters as well — an adapter is simply the wiring service that owns the model.

## Matching: an extension is either asked, or it is not

VanillaBP never guesses. An extension takes part in a module's deployment only if **both** of its declared types are
assignable from the adapter's types — the model type AND the processing-context type. A Camunda 7 extension
therefore stays untouched while a Camunda 8 module is deployed, and an extension written against
`Object`/`Object` sees every BPMS.

This is why the context type matters: an extension that wants to contribute to the adapter's context (e.g. adding
information the adapter carries into `deployResources`) has to declare that adapter's context type and thereby
becomes BPMS-specific. An extension that only reads the model can stay generic.

## Ordering

All wiring services of a module — adapters and extensions — are sorted by `getOrder()` (ascending) once at startup.
Order matters whenever two of them touch the same model: VanillaBP's own wiring should run first (it decides which
BPMN elements are served by `@WorkflowTask` methods), and an extension that reacts to the result comes afterwards.
The Business Cockpit's listeners are consistently ordered LAST for this reason.

The reverse holds for shutdown: `stopWorkflowProcessing` is invoked on the extensions first (in reverse wiring
order) and on the adapters afterwards, so nothing is stopped while something else still feeds it.

## An extension may define its own SPI

`wireBpmn` is where an extension's own annotations become alive. The Business Cockpit, for example, defines
`@UserTaskDetailsProvider` and finds the annotated methods while wiring the model — exactly as VanillaBP finds
`@WorkflowTask` methods. **Such an SPI belongs to the extension, never to VanillaBP's core**: VanillaBP knows
nothing about user-task details, and an application that does not use the Business Cockpit must not see its
annotations.

## Registering an extension

### Spring Boot

Contribute a bean of type `ExtensionWiringService` — an auto-configuration ordered after VanillaBP's own is the
usual shape:

```java
@AutoConfiguration(after = SpringBootMigrationAdapterAutoConfiguration.class)
public class MyExtensionWiringConfiguration {

  @Bean
  public ExtensionWiringService<Object, Object> myExtensionWiringService(
      final MigrationAdapterProperties properties) {

    return new MyWiringService(properties);

  }

}
```

VanillaBP collects **all** beans of that type. Since the adapters' deployment services are wiring services, too,
they appear in the same collection — the platform filters them out where only extensions are meant.

### Quarkus

An extension is a Quarkus extension: its runtime module produces the bean, its deployment module registers the
producer. Unlike adapters, extensions announce no build item.

```java
@ApplicationScoped
public class MyExtensionProducer {

  // @Singleton, not @ApplicationScoped: wiring services usually have no no-arg
  // constructor and are therefore not client-proxyable
  @Produces
  @Singleton
  public ExtensionWiringService<Object, Object> myExtensionWiringService() {

    return new MyWiringService();

  }

}
```

```java
class MyExtensionProcessor {

  @BuildStep
  AdditionalBeanBuildItem registerWiringServiceProducer(
      final BuildProducer<FeatureBuildItem> featureProducer) {

    featureProducer.produce(new FeatureBuildItem("my-vanillabp-extension"));

    return AdditionalBeanBuildItem
        .builder()
        .addBeanClass(MyExtensionProducer.class)
        .setUnremovable()   // the platform looks the beans up via Instance
        .build();

  }

}
```

The platform keeps beans of that type from ArC's unused-bean removal, because they are only ever looked up
dynamically.

## Configuration

An extension owns its configuration keys and reads them the platform's way — on Quarkus as an **overlay**
`@ConfigMapping(prefix = "vanillabp")` if it wants to live under the `vanillabp.*` tree, on Spring Boot as a second
`@ConfigurationProperties("vanillabp")` class. VanillaBP's own properties are available as the injectable core
object `MigrationAdapterProperties` (adapter ids, workflow modules, prioritized adapters), which is usually all an
extension needs to know about the setup.

## See also

- [Platform integrations](Platform-integrations) — how VanillaBP itself is brought to life per platform
- [BPMS adapters](BPMS-adapters) — the adapters an extension may be combined with
- [Workflow modules](Workflow-modules) — the unit an extension is wired for
