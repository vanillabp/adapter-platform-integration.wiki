A workflow needs data, and in VanillaBP that data lives in one entity per workflow: the workflow
aggregate. If you want the short version, write an ordinary entity for your process, let your BPMN
expressions read its getters, and persist it the way your application persists everything else.
Everything below explains why it is built that way and what you can control about it.

1. [What is an "Aggregate"?](#what-is-an-aggregate)<br>
   The entity itself, with and without JPA, what the aggregate root is, and a second workflow on it.
1. [Why is this concept used in VanillaBP?](#why-is-this-concept-used-in-vanillabp)<br>
   What a BPMS needs data for, and why one entity answers it for every BPMS.
1. [Aggregate persistence](#aggregate-persistence)<br>
   What is served out of the box, how to serve a storage of your own, and whose transaction the work runs in.
1. [Decoupling BPMN from the data model](#decoupling-bpmn-from-the-data-model)<br>
   Intention-revealing getters, the change of a data model they survive, and what the start says
   about an expression which does more than name one.
1. [The data objects the aggregate replaced](#the-data-objects-the-aggregate-replaced)<br>
   What becomes of a BPMN data object here, and where the data store of the specification is.
1. [Fine-grained control over attributes synchronized to the BPMS](#fine-grained-control-over-attributes-synchronized-to-the-bpms)<br>
   What the BPMS gets to see, what the annotations decide, and when the values are handed over.
1. [Two writers on one aggregate](#two-writers-on-one-aggregate)<br>
   Which pairs of writers meet on one aggregate, and which way out reaches each of them.

## What is an "Aggregate"?

A workflow needs data to fulfill its purpose: customer IDs, order IDs, the items ordered. More data appears while it runs, the shipping status for example. All of it has a 1:1 relationship to one workflow (i.e. a running BPMN process), and the VanillaBP SPI stores it in one dedicated entity per workflow. In terms of DDD, that entity is an *[aggregate](https://martinfowler.com/bliki/DDD_Aggregate.html)*:

```java
@Entity
@Table(name = "ORDER")
@Getter
@Setter
public class Order {
  @Id
  private long orderId;
  private long customerId;
  private float totalPrice;
  @Enumerated(EnumType.ORDINAL)
  private ShippingStatus shippingStatus;
}
```

When you use JPA for persistence, the aggregate may be split across several sub-entities (e.g. one-to-many or many-to-one relationships), but the aggregate root stays the entity directly associated with the workflow:

```java
@Entity
@Table(name = "ORDER_ITEM")
@Getter
@Setter
public class OrderItem {
  @Id
  @ManyToOne
  private Order order;
  @Id
  private long itemId;
  private int amount;
  private float itemPrice;
  @Enumerated(EnumType.ORDINAL)
  private ShippingStatus shippingStatus;
}

@Entity
@Table(name = "ORDER")
@Getter
@Setter
public class Order {
  @Id
  private long orderId;
  private long customerId;
  private float totalPrice;
  @OneToMany(mappedBy="orderId")
  private Set<OrderItem> items;
}
```

The example defines its entities with JPA, but VanillaBP does not require it. Any Java class and any persistence technology will do; [aggregate persistence](#aggregate-persistence) says how.

### A second workflow on the same aggregate

An aggregate may outlive its workflow. Once that workflow has ended, you can call `startWorkflow` for
the same aggregate again, and a second workflow runs on it. VanillaBP supports this, but we do not
recommend it.

If the same business id is processed twice, for example an order which is placed a second time, two
aggregates are usually the better model. Each workflow then has its own data, its own history and its
own tasks, and nothing the first workflow left behind can be read as part of the second one.

## Why is this concept used in VanillaBP?

BPM systems need data to make decisions while running a workflow. If a BPMN model provides two paths after a customer's payment, for example, the BPMS has to know which one to take. The application processing the business events (e.g. payment completed) owns that information and has to pass it to the BPMS. Each BPMS offers its own mechanism for this: a list of attributes here, an object tree per workflow there. [(why)](https://github.com/vanillabp/spi-for-java/blob/main/DECISIONS.md#1-the-workflow-aggregate-is-the-state-of-a-workflow-and-the-only-state-there-is)

VanillaBP follows hexagonal architecture and therefore needs one generic, consistent way of handling this data.

This is where the *[aggregate](https://martinfowler.com/bliki/DDD_Aggregate.html)* comes in: it defines exactly the data a workflow needs. Handling such data structures is a solved problem, namely entities, the very same way applications without a BPMS store their data.

VanillaBP uses those entities for persistence. In the spirit of hexagonal architecture the adapters deal with synchronizing the data to the BPMS wherever that is needed, while the data stays owned by the application as if no BPMS were involved. Conditions in BPMN are BPMS-specific expressions, and they refer to the aggregate's attributes:

1. *JUEL:*
    1. `${orderId}`
    1. `${items[1].itemId}` = the second item's `itemId`
1. *FEEL:*
    1. `orderId`
    1. `items[2].itemId` = the second item's `itemId`

## Aggregate persistence

### Persistence technologies supported

Your application creates aggregates when needed, loads them when accessed and saves them when changed. In some situations, though, VanillaBP has to do this on its behalf.

The typical case: the BPMS reaches a service task and the code behind it has to run. VanillaBP calls the method annotated with `@WorkflowTask` and passes the aggregate as a parameter, which means it must be able to load the aggregate.

Other situations require VanillaBP to save the aggregate. When starting a workflow, for example, its data has to be persisted before the first BPMN task runs.

Both of which mean that the aggregate has to be there for as long as its workflow runs. A task delivered for a workflow whose aggregate is not in your database leaves VanillaBP with nothing to pass your method, so the delivery is refused. The transaction is rolled back and the BPMS sees a failed delivery, which becomes an incident once its retries are used up, and the workflow stays where it is until somebody puts the data back. The refusal names the aggregate class, the ID it looked for, the adapter, the task, the BPMN process, the workflow module and the workflow, and it names the two situations it can be, because nothing in the code can tell them apart: your application deleted the aggregate while the workflow was running, or the workflow belongs to another application which shares this BPMS and the task was handed to you by mistake, see [somebody else's work arriving here](Observability#somebody-elses-work-arriving-here). Where an aggregate may go is the end of its workflow: a [`@WorkflowEnded` method](Starting-workflows#when-a-workflow-ends) is free to delete it, and a notification arriving for an aggregate which is gone already is logged and skipped rather than treated as an error.

Depending on platform and persistence technology you may not have to care at all, because VanillaBP does it for you: Spring Boot applications using Spring Data (JPA or MongoDB) and Quarkus applications using Panache (JPA or MongoDB, repository or active record) or Spring Data repositories are served out of the box, and your [platform integration](Platform-integrations) carries the details.

If your persistence technology is not supported yet, provide a component (Spring bean / CDI bean) implementing the interface `io.vanillabp.integration.spi.AggregatePersistenceAware<A>` for the aggregate in question:

```java
public interface AggregatePersistenceAware<A> {
  Class<A> getAggregateClass();
  A save(A aggregate);
  Object getAggregateId(A aggregate);
  A loadById(Object aggregateId);
  String getAggregateIdName();   // needed only by adapters storing the ID in the BPMS (e.g. Camunda 8)
  Class<?> getAggregateIdType(); // default: detected by reflection (@Id-annotated or 'id'-named member)
}
```

All methods are `default` methods throwing an exception with a guiding message, so your implementation stays source-compatible when methods are added. Implement every method VanillaBP actually uses for your aggregates. `getAggregateIdType()` is special: its default detects the ID type by reflection and does not throw. The aggregate's ID crosses VanillaBP's transaction outbox serialized as a `String`, so the type has to round-trip losslessly (`String`, boxed numbers, `BigInteger`/`BigDecimal`, `Boolean` or `UUID`, validated at startup). If your persistence layer owns the serialized form itself, override `getAggregateIdType()` to return `null`, and the serialized `String` is passed through unchanged.

**One implementation can serve a whole workflow module.** The class named by `getAggregateClass()` does not have to be an aggregate: it may be a superclass or an interface that every aggregate of the module implements, and where several implementations cover the same aggregate, the most specific one wins. An empty marker interface is enough for that, so a module gets its own persistence without a class per aggregate:

```java
public interface LedgerAggregate { }          // no methods, implemented by the module's aggregates

@ApplicationScoped   // or @Bean on Spring Boot
public class LedgerPersistence implements AggregatePersistenceAware<LedgerAggregate> {

  public Class<LedgerAggregate> getAggregateClass() { return LedgerAggregate.class; }

  // ...

}
```

An implementation naming a single aggregate class still wins over that one, because it sits closer to the aggregate. Two implementations at the same distance end the startup naming both, since which persistence VanillaBP would use must not depend on the order beans are found.

**When VanillaBP calls you, it owns a transaction.** Your implementation is called from three kinds of threads: the one your API call runs on, the adapter thread delivering a BPMN task, and the transaction outbox's dispatcher thread completing the second phase of a workflow start. On the latter two the thread belongs to VanillaBP, so VanillaBP opens the transaction (on Quarkus additionally the CDI request context, without which an entity manager cannot be touched) before calling you. You never have to annotate your persistence with `@Transactional` for VanillaBP's sake.

**Whose transaction it is, is yours to decide.** By default it is the platform's: JTA on Quarkus, the transaction manager of your application on Spring Boot. Where your aggregates live in a system the platform does not manage, you provide the unit of work yourself by implementing `TransactionRunner` and contributing it as a bean, which then serves every aggregate of the application:

```java
@ApplicationScoped   // or @Bean on Spring Boot
public class LedgerTransactions implements TransactionRunner {

  public <T> T requireNew(Supplier<T> work) { /* open, run, commit, roll back on exception */ }

  public <T> T inCurrent(Supplier<T> work) { /* join what is already open */ }

  public boolean isRollbackOnly() { return false; }

  public boolean isTransactionActive() { /* is one of mine open on this thread? */ }

}
```

An application with more than one kind of persistence attributes them per aggregate instead, with a `TransactionRunnerAware` bean. The aggregate class it names may be a superclass or an interface all aggregates of a workflow module implement, and the most specific bean wins - so one bean can serve a whole module while another one names a single aggregate:

```java
@ApplicationScoped
public class OrderTransactions implements TransactionRunnerAware<HasWorkflowState> {

  public Class<HasWorkflowState> getAggregateClass() { return HasWorkflowState.class; }

  public TransactionRunner getTransactionRunner() { return ledgerTransactions; }

}
```

Two beans covering the same aggregate at the same distance end the startup naming both of them: a transaction boundary must not depend on the order beans are found in.

**VanillaBP may ask your unit of work to run something right before it commits.** An adapter is asked in phase one whether an operation still makes sense - is the task still there, does the model know this message - and that answer can go stale between the question and the moment VanillaBP acts on it. The later the check runs, the smaller that window, so the adapter hands it to the runner of the aggregate and a check which throws aborts the commit. Such a check asks once and never waits: your transaction is open while it runs. Implement `beforeCommit(Runnable)` if your unit of work can offer that:

```java
@Override
public void beforeCommit(Runnable check) {
  unitOfWork.registerBeforeCommit(check);   // your own hook
}
```

The method has a default which runs the check immediately, so a runner that does not implement it stays correct - the window is just as wide as it was before. Both platform runners implement it (Spring Boot with a `TransactionSynchronization`, Quarkus with an interposed JTA `Synchronization`).

**What the platforms bring, and what they need.** The table names the condition of each way and what VanillaBP tells you at startup:

| Persistence | Transaction | Condition |
|---|---|---|
| JPA, JDBC (Spring Boot), Hibernate/Panache (Quarkus) | the platform's, nothing to do | a transaction manager exists, which comes with the starter respectively the extension |
| MongoDB on Quarkus (Panache) | MongoDB Panache starts a MongoDB transaction inside the JTA one, and VanillaBP's outbox and delivery log write in that same session | the deployment is a replica set (a single-node replica set is enough); on a standalone server every write inside a transaction fails, and VanillaBP warns about it at startup |
| MongoDB on Spring Boot | the `MongoTransactionManager`, which `MongoTemplate` and the MongoDB repositories take part in | you define that bean - Spring Boot auto-configures none - and the deployment is a replica set. Without the bean the startup ends with a message naming it, and a MongoDB aggregate in an application whose only manager is a JPA one ends it as well |
| a storage of your own (event store, ledger, message producer, an API) | yours, through `TransactionRunner` | nothing else: no data source and no MongoDB are needed anywhere in the application |
| several of the above in one application | one runner per aggregate | attribute them with `TransactionRunnerAware` beans - with two managers around, neither of them can be picked automatically |

Where VanillaBP can see that a store is not covered, it says so at startup: a WARN where the guarantees are merely weaker, and a refusal to start where the combination cannot work and the fix has a name. An application which wants the weaker behaviour states that by setting `vanillabp.transactions.unguarded-aggregate-writes` to `accepted`, globally or for a single workflow module (`vanillabp.workflow-modules.<id>.transactions.unguarded-aggregate-writes`) - the message stays as a warning then. What VanillaBP cannot judge, an `AggregatePersistenceAware` implementation writing wherever it wants, it does not comment on.

**Without a transaction covering the store**, the guarantees shrink to this, per store:

| Store | What a crash between the writes leaves behind | Recovered by | What stays true |
|---|---|---|---|
| the workflow aggregate | the aggregate written although the surrounding work failed; a rollback does not undo it | nothing - the next delivery reads the written state | a version conflict is still detected, and a repeated delivery still finds a consistent aggregate |
| the phase-two outbox | an entry whose aggregate was never committed | the dispatcher: repeated failure, then BLOCKED with a monitorable ERROR | at-least-once for the phase-two call, and no lost start as long as the entry survives |
| the log of processed deliveries | a record for work which was rolled back, so its redelivery is skipped | the compensating delete of both MongoDB defaults, unless the process dies in between | deduplication stays best-effort - the standing rule to base decisions on the aggregate's state carries the case |

One combination cannot be fixed at all: an embedded Camunda 7 needs a relational database, so the transaction of its engine can never cover an aggregate stored somewhere else. An application combining the two accepts that the engine and the aggregate commit separately.

This interface is platform-independent: you implement the very same interface regardless of whether your application runs on Spring Boot or Quarkus. It is part of the [integration SPI](Integration-SPI) `io.vanillabp:vanillabp-integration-spi` which is available transitively through the platform support module you already use for workflow modules (`io.vanillabp:vanillabp-spring-boot-support` / `io.vanillabp:vanillabp-quarkus-support`), so no additional dependency is required. If more than one implementation matches an aggregate, the one with the most specific generic aggregate type wins (superclasses and implemented interfaces are taken into account).

## Decoupling BPMN from the data model

As shown in [Why is this concept used in VanillaBP?](#why-is-this-concept-used-in-vanillabp), BPMN expressions can reference the attributes of an aggregate directly. That works, but it couples your application's data model tightly to the BPMN: you create a contract between your code and the process definition which has to be kept in sync. During the initial implementation this is fine. It becomes a problem once requirements change.

Consider a process packaging items for shipment. For years your shipping partner distinguished *normal* from *big* packages only. Your aggregate therefore has a property `boolean bigItem`, and the BPMN routes the flow by expressions like `${bigItem}` and `${not bigItem}`. This works well until the pricing model changes and the shipping partner starts to differentiate between *normal*, *medium* and *big* packages.

Since you know the item sizes anyway, you change your aggregate from `boolean bigItem` to `ItemSize size`, where `ItemSize` is an enum with the values `Normal`, `Medium` and `Big`. Updating the database is straightforward, e.g. by a changeset in [Liquibase](https://www.liquibase.com/). But what about the workflows already running?

When you roll out the new version of your software, orders will be in progress and their workflows still expect the old attribute `bigItem`. At this point you start hoping that your BPMS supports migrating workflow data. Unfortunately that is neither standardized nor easy to use: typically you have to stop BPMN processing, deploy the new version, migrate the existing workflows and resume execution afterwards, assuming your BPMS supports all of this. The procedure is error-prone, and it is worth avoiding.

You avoid the problem by rethinking what kind of data a BPMS needs to execute a workflow. In practice it needs boolean decisions only: every gateway boils down to the question *"should this path be taken?"*. An exclusive gateway with three outgoing paths represents three such decisions.

Instead of referencing raw aggregate properties, express those decisions explicitly by adding getters to your aggregate:

```java
public class Order {
  ...
  private boolean bigItem;
  ...
  public boolean isShippedAsNormalItem() { return !bigItem; }
  public boolean isShippedAsBigItem() { return bigItem; }
}
```

Your BPMN then references those getters, e.g. `${shippedAsNormalItem}`. Switching the data model to `ItemSize` later becomes trivial:

```java
public class Order {
  ...
  private ItemSize size;
  ...
  public boolean isShippedAsNormalItem() { return size == ItemSize.NORMAL; }
  public boolean isShippedAsMediumItem() { return size == ItemSize.MEDIUM; }
  public boolean isShippedAsBigItem() { return size == ItemSize.BIG; }
}
```

The existing BPMN expression `${shippedAsNormalItem}` keeps working although the underlying data model changed. On top of that, the decision logic in your BPMN becomes readable and intention-revealing. It is a small technique, and it is the one we recommend.

There is one exception to the pattern: BPMN *multi-instance* constructs. Some BPMS are satisfied with a plain number defining how often a *multi-instance* task is executed. For an expression like `${numberOfItems}` this getter is sufficient:

```java
public class Order {
  ...
  Set<OrderItem> items;
  ...
  public int getNumberOfItems() { return items == null ? 0 : items.size(); }
}
```

Other BPMS require an actual collection to work with. For an expression like `${itemIds}` expose a getter returning a list:

```java
public class Order {
  ...
  Set<OrderItem> items;
  ...
  public List<Long> getItemIds() {
    return items == null
        ? List.of()
        : items.stream().map(OrderItem::getItemId).toList(); }
}
```

If this drives a BPMN *multi-instance embedded subprocess*, expressions may have to be evaluated against individual items, e.g. `${orderItems[1].shippedAsNormalItem}`. Introduce dedicated data transfer objects (DTOs) and mappers for that:

```java
public class Order {
  ...
  Set<OrderItem> items;
  ...
  @Getter
  @Setter
  public static class Item {
    private ItemSize size;
    public boolean isShippedAsNormalItem() { return size == ItemSize.NORMAL; }
    public boolean isShippedAsMediumItem() { return size == ItemSize.MEDIUM; }
    public boolean isShippedAsBigItem() { return size == ItemSize.BIG; }
  }
  public List<Item> getOrderItems() {
    return items == null
        ? List.of()
        // e.g. see https://mapstruct.org/documentation/stable/reference/html/#mapping-collections
        // and https://mapstruct.org/documentation/stable/reference/html/#mappers-factory
        : OrderItemMapper.INSTANCE.toItems(items);
  }
}
```

`${orderItems[1].shippedAsNormalItem}` walks a path, and [the start names it](#what-the-start-says-about-your-expressions) like any other path. The message also says that a path into one item of a multi-instance subprocess is the one exception this page names. Where your BPMS needs such a path, keep it. The item behind it is still a DTO with intention-revealing getters, so your domain model can change below it.

This keeps the BPMN expressions stable and intention-revealing, and it keeps the workflow from depending on the details of your domain model.

Sections of a larger process need the same care. A section drawn as an embedded subprocess or as a call activity usually keeps its findings in an object of its own on the aggregate, and that object is `null` until the section runs, for good in a workflow which skips the section. **Never let an expression read a path into such an object.** `${creditCheck.acceptable}` cannot be resolved for a workflow which never did a credit check, and VanillaBP stops that workflow naming the path and the part of it which is empty, rather than handing your model a `false` nobody computed. Ask the aggregate instead:

```java
public class Order {
  ...
  private CreditCheck creditCheck;   // null until that section has run
  ...
  public boolean isCreditChecked() { return creditCheck != null; }
  public boolean isCreditAcceptable() {
    return creditCheck != null && creditCheck.isAcceptable(); }
}
```

Whether a section ran is a fact about the workflow, so the model may ask about it, and `isCreditChecked()` is where it gets its answer. Inside the section its own model may read the section's findings, because there the object exists. If a value really has to be there before its section ran, declare a substitute for that path in the configuration of the workflow, so it is stated rather than guessed. The blueprint `bpmn-process-sections` ([Spring Boot](https://github.com/vanillabp-blueprints/bpmn-process-sections-springboot), [Quarkus](https://github.com/vanillabp-blueprints/bpmn-process-sections-quarkus)) runs a process with two sections and shows both the getters and the case that goes wrong.

One thing measured while that blueprint was built, because a reader will hit it: an existence getter cannot be read by a gateway sitting directly behind a **call activity**. What a called process shares stays in the child instance, so the calling process still sees the old value when the call activity returns. Put a task of the calling process in between, or draw the optional section as an embedded subprocess, which writes the variables of the instance around it.

### What the start says about your expressions

Since VanillaBP 2.0 the start reads the expressions of your BPMN models. It names every expression
which does more than name one variable, and the message points back to this page. Each expression is
sorted by what it does:

| The expression     | Example                                                             | What the start says      |
|--------------------|---------------------------------------------------------------------|--------------------------|
| names one variable | `${shippedAsNormalItem}`                                            | nothing                  |
| walks a path       | `${order.shipping.express}`, `${orderItems[1].shippedAsNormalItem}` | a warning                |
| calls something    | `${count(items) > 3}`, `${order.getShipping().isExpress()}`         | a warning                |
| computes           | `${not bigItem}`, `${amount > 1000}`                                | a notice, logged at INFO |

A path or a call is a warning, because it binds the model to the shape of your Java objects. Rename an
attribute and a model nobody touched stops working. A computation is only a notice. It leaves your
data model alone, but it binds the expression language of the BPMS, and the word for "not" differs
from one BPMS to the next. The way out is the same in both cases: a getter on the aggregate, and one
name in the model.

The `${not bigItem}` of the shipping story above is such a computation. That is why the example
has two getters. With only `isShippedAsNormalItem()` the other path of
the gateway would read `${not shippedAsNormalItem}`, and that is a computation again.
`isShippedAsBigItem()` answers the second question in Java, where a test reaches it.

The start writes one message per BPMN process and level. It lists each expression with its element
and the place in that element. It also counts how many expressions of the process already name just
a variable, so you see how far the model is. A process which does everything right gets no message
at all. The messages stand under `BPMN MODELS` in
[what a start says about itself](Observability#what-a-start-says-about-itself).

Neither message stops a start or a deployment. An existing model deploys as it did, and no model has
to be rewritten. A check which reads expressions can also misread one, and a wrong refusal of a
working model would be worse than a wrong warning.

Some things are not named at all:

- An expression which the BPMS resolves for itself, such as a wired task, a delegate class or a form
  key. Those are not reads of your data, and no getter can replace them.
- A BPMN process which no `@WorkflowService` class claims. It only shares a file with a process this
  application serves, and nobody here can change it.
- The models of an adapter which does not read its expressions yet. The Camunda 7 and the Camunda 8
  adapter read them, the Process-Engine-API adapter does not yet.

This is not the check of [a path which does not resolve](#a-path-which-does-not-resolve). That check
stops the start, because a declared path leads nowhere. This one only tells you what a path will cost
you later. Both may speak about the same expression.

Where the expressions of a process are meant as they are, say so once and the messages are gone. The
message hands you the line for its workflow:

```yaml
vanillabp:
  workflow-modules:
    loan-approval:
      workflows:
        LoanApproval:
          accept-expressions-in-the-model: true
```

The same key is read at the workflow module and at the application as well, and the most specific
level wins. [The levels of this setting](Workflow-modules#the-levels-a-setting-is-written-at) shows
all three.

## The data objects the aggregate replaced

BPMN has a place for the data of a process. A data object lives and dies with the process or subprocess
it is drawn in, only the elements around it may read it, and what has to outlive the process is a data
store, which the specification describes as the way to keep information beyond the scope of the
process.

VanillaBP answers that differently, and the answer is this page. The workflow aggregate is the data of
the workflow, it lives in your database, and it is there before the workflow starts and after it ended.
What the BPMS gets to see is the part you share, and the BPMS never writes back into it. So the data
store of the specification is not something you have to build: it is your aggregate, and the process is
the thing without data of its own.

A data object you draw is therefore not part of the picture. No adapter reads one, no check reports one,
and nothing in it reaches your aggregate. Both Camunda engines ignore it as well. What they carry are
process variables with a scope, and the values in there are the ones VanillaBP writes for them, so a
gateway which reads a data object reads nothing.

Draw one where it helps a reader of the model understand what the process is about. Do not expect it to
hold anything.

## Fine-grained control over attributes synchronized to the BPMS

**As long as your aggregate carries no sync-specific annotation, everything it exposes through a getter is shared** - with every BPMS, embedded ones included. Every engine evaluates the expressions of its models against its own variables, so a model which reads something else would work on one BPMS and take the default flow on the next; sharing everything by default is what keeps a model portable. What "synchronized" means in detail is still the [BPMS adapter's](BPMS-adapters) business - when the values are handed over, how a nested value is stored, what the BPMS does with new values - and each adapter's wiki says it.

Readable means a getter: `getX()` with any return type, or `isX()` returning `boolean`. A field without a getter is never shared, and neither is an `isX()` returning something else - if a model has to read such a value, give it a getter.

**You take control with the first annotation.** As soon as one sync-specific annotation appears anywhere on the aggregate, the adapter's default steps back and your annotations decide.

**If you annotate only attributes, the class' behavior is derived from them,** because naming some attributes only makes sense as a rule about the others:

- attributes marked `@SyncWithBPMS` mean "share exactly these", so the class behaves as if it was annotated `@NoSyncWithBPMS`,
- attributes marked `@NoSyncWithBPMS` mean "share everything but these", so the class behaves as if it was annotated `@SyncWithBPMS`.

Mixing both annotations on the attributes of a class that is not annotated itself has no such reading: is the rest shared or not? VanillaBP does not guess. The application does not start, and the message names the class, the conflicting attributes and the fix (annotate the class explicitly). The check runs at startup for every workflow aggregate and every nested type reachable from it, so you learn about it on the next boot and not when a workflow reaches a sync point.

One thing is never up to the annotations: a BPMS without a business key of its own receives the workflow aggregate's ID as a technical value, named after the aggregate's ID attribute, the one your persistence reports as the identifier. That is how VanillaBP finds the workflow again, so it cannot be excluded. [(why)](https://github.com/vanillabp/adapter-platform-integration/blob/main/DECISIONS.md#10-the-sync-model-decides-what-leaves-for-the-bpms-and-only-that)

**Why the default shares everything, although that is not the recommendation.** Two reasons, and neither of them
says that sharing everything is right. A model has to be portable: an expression which reads a value the BPMS was
never given works on the engine which could read your aggregate live and takes the default flow on the next one, so
the safe default is the one where every model finds what it reads. And an application upgrading from VanillaBP 1
has to keep running without touching its code, which is what version 1 did: it grew up with the embedded Camunda 7
engine, which read the whole aggregate whenever it wanted. That is a migration fallback rather than a target state. [(why)](https://github.com/vanillabp/spi-for-java/blob/main/DECISIONS.md#3-what-the-bpms-gets-to-see-is-declared-not-guessed)

**What to aim for instead: share as little as possible and as much as needed.** Put `@NoSyncWithBPMS` on the
aggregate class and `@SyncWithBPMS` on the attributes which earn it, which are two kinds. What the process needs to
make its decisions: gateway conditions, multi-instance collections, the values a correlation is matched by. And
what somebody looking at Operate, Cockpit or the engine's history needs to see where a workflow went wrong, because
that is the moment an operator cannot ask your database. Everything else stays in your application, where it
already is.

Nobody is asked to push the whole aggregate into the BPMS. Its database is yours and open to your operators anyway,
and what it costs to ignore this is measurable, in the coin each BPMS charges in: a remote one carries the payload
with every command, so a large aggregate is paid for on every task, and an embedded Camunda 7 needs a
[serialization format](https://github.com/camunda-community-hub/vanillabp-camunda7-adapter/wiki/What-becomes-of-a-shared-value) configured before a nested value can be written at all.

**An aggregate which shares everything has to say so.** VanillaBP does not start a workflow whose aggregate
holds nothing back. The message names the workflow, the aggregate and the attributes which travel, and it leaves
you the two ways above: annotate what the models need, or allow the full sync for that workflow.

```yaml
vanillabp:
  workflow-modules:
    my-module:
      workflows:
        MyProcess:
          allow-full-sync-with-bpms: true
```

The permission belongs to the workflow and is not inherited. The same line at a workflow module, at the
application or in an adapter section is refused with a message saying where it goes, because a permission from
above would silently cover the next workflow somebody adds. An aggregate holding nothing but its ID needs no
permission: that value reaches the BPMS in any case. A secondary BPMN process is covered by the permission of the
process it belongs to. [(why)](https://github.com/vanillabp/adapter-platform-integration/blob/main/DECISIONS.md#66-sharing-a-whole-workflow-aggregate-is-allowed-at-the-workflow-and-nowhere-else)

To minimize the data stored in the BPMS and to decouple your BPMN model from your software as far as possible, synchronize only what is actually required. VanillaBP provides the annotations `@SyncWithBPMS` and `@NoSyncWithBPMS` for that:

```java
@SyncWithBPMS // share everything of this aggregate ...
public class Order {
  ...
  @NoSyncWithBPMS
  private ItemSize size;
  ...
  public boolean isShippedAsNormalItem() { return size == ItemSize.NORMAL; }
  public boolean isShippedAsMediumItem() { return size == ItemSize.MEDIUM; }
  public boolean isShippedAsBigItem() { return size == ItemSize.BIG; }
}
```

The example above excludes selected values from synchronization explicitly. The next one fits better if you follow [Decoupling BPMN from the data model](#decoupling-bpmn-from-the-data-model), because it includes the values to be synchronized explicitly:

```java
@NoSyncWithBPMS
public class Order {
  ...
  private ItemSize size;
  ...
  @SyncWithBPMS public boolean isShippedAsNormalItem() { return size == ItemSize.NORMAL; }
  @SyncWithBPMS public boolean isShippedAsMediumItem() { return size == ItemSize.MEDIUM; }
  @SyncWithBPMS public boolean isShippedAsBigItem() { return size == ItemSize.BIG; }
}
```

**Every attribute inherits the behavior of its owner** until you override it: an attribute of the aggregate inherits from the aggregate class (which in turn inherits from the adapter's default), a nested object's attributes inherit from the attribute holding them, and a collection's elements inherit from the collection. A DTO carrying no annotation therefore behaves exactly like the attribute it is used for, never "fully shared" on its own account. Annotating the DTO class itself overrides that wherever the DTO is used, and so does the behavior derived from its own attributes, since every type decides its base behavior the same way as the aggregate does. This is how you reduce synchronization to the bare minimum:

```java
@NoSyncWithBPMS
public class Order {
  ...
  Set<OrderItem> items;
  ...
  @NoSyncWithBPMS
  @Getter
  @Setter
  public static class Item {
    @SyncWithBPMS
    private long itemId;
    private ItemSize size;
    @SyncWithBPMS public boolean isShippedAsNormalItem() { return size == ItemSize.NORMAL; }
    @SyncWithBPMS public boolean isShippedAsMediumItem() { return size == ItemSize.MEDIUM; }
    @SyncWithBPMS public boolean isShippedAsBigItem() { return size == ItemSize.BIG; }
  }
  @SyncWithBPMS
  public List<Item> getOrderItems() {
    return items == null
        ? List.of()
        // e.g. see https://mapstruct.org/documentation/stable/reference/html/#mapping-collections
        // and https://mapstruct.org/documentation/stable/reference/html/#mappers-factory
        : OrderItemMapper.INSTANCE.toItems(items);
  }
}
```

The BPMS is then given a data structure along these lines:

```javascript
{
  items: [
    {
      id: 4711,
      shippedAsNormalItem: true,
      shippedAsMediumItem: false,
      shippedAsBigItem: false,
    },
    {
      id: 0815,
      shippedAsNormalItem: false,
      shippedAsMediumItem: false,
      shippedAsBigItem: true,
    }
  ]
}
```

### What is shared, and when

- **Attributes** are the readable JavaBean properties of your aggregate, including the intention-revealing getters recommended above. A getter's annotation wins over the annotation of a field of the same name.
- **Values** are converted to plain types every BPMS understands: enums become their name, a `UUID` and a `java.time` value become the text they write themselves, a `java.util.Date` becomes the instant it holds (`2026-09-16T19:55:30.123Z`) and a `java.util.TimeZone` the id of its zone (`Europe/Berlin`), collections and arrays become lists, and nested objects become maps. Every other type of the JDK becomes its own text, one way: a handler can read those back only as a `String`, and VanillaBP says so while your application boots. A `java.util.Calendar` is the one type VanillaBP refuses to share at all, because its text is the debug form of the implementation and carries no value: an aggregate sharing such an attribute does not start, and the message says to share an `Instant` instead. Which types travel both ways is [What a `@TaskParam` may be declared as](Workflow-tasks#what-a-taskparam-may-be-declared-as). What each BPMS then makes of the values it is handed - which of them it stores as itself, what the rest needs, and what a value loses on the way - is answered in the same four questions by every adapter wiki: [Camunda 7](https://github.com/camunda-community-hub/vanillabp-camunda7-adapter/wiki/What-becomes-of-a-shared-value), [Camunda 8](https://github.com/camunda-community-hub/vanillabp-camunda8-adapter/wiki/What-becomes-of-a-shared-value), [Process-Engine-API](https://github.com/vanillabp/process-engine-api-adapter/wiki/What-becomes-of-a-shared-value).
- **Cycles are cut, not followed.** The bidirectional relations ordinary entities have (`order` → `item` → `order`) are the normal case: an object already on the current path is replaced by a harmless reference (its type and identity) instead of being expanded again, which would repeat the entire subtree once per nesting level. Independently of that, nesting is followed at most ten levels deep (a workflow aggregate is not a graph database).
- **Sync points** are the moments VanillaBP talks to the BPMS on behalf of a workflow: starting a workflow (also by message), **the end of a `@WorkflowTask` method** (the task is reported as completed, or as a BPMN error), completing or canceling an asynchronous task, completing or canceling a user task, and correlating a message. Everything shared is handed over at every sync point. A changed-values-only optimization is not done on purpose, because it would make the BPMS' copy a second source of truth. The sync point at the end of a `@WorkflowTask` matters most for a gateway placed right behind that task: it evaluates what the method produced.
- **When the values arrive differs per BPMS**, and it is the difference an operator needs when a gateway right
  behind a service task took the wrong branch. Camunda 7 writes them inside the engine's own transaction, before
  the activity is left, so the values and the step the workflow took commit together. Camunda 8 and the
  Process-Engine-API write them after your local commit, with the command completing the task, so a failure
  between the commit and that command leaves your aggregate ahead of what the BPMS knows until the outbox repeats
  the command. That window does not exist on Camunda 7, and it is the reason the [comparison](Choosing-a-BPMS)
  carries the row.
- **An attribute a gateway reads means what it means at the sync point**, not at the moment your code wrote it. An attribute your application writes when it decides something says the same thing an hour later, and a gateway reading it takes the branch you meant. An attribute computed from data somebody else keeps changing says whatever it says at the next sync point, and the branch follows that. Both are legitimate; which one an attribute is belongs in the aggregate, not in the model.
- **Never the other way round:** the BPMS never writes back into your aggregate. The aggregate is the single source of truth; the only values VanillaBP reads from the BPMS are those a `@TaskParam` explicitly asks for, which the BPMN model provides deliberately.

### Which types may travel

Saying what is shared is the first half. The second half is the TYPE of each shared value, and VanillaBP looks at it while your application starts.

A value of the aggregate travels so that a model can decide on it, and the thing reading it is the expression language of the BPMS. Two types mean the same in every expression language: the plain `boolean` and a text. Those two travel. Everything else is declared first, and a workflow sharing an undeclared decimal, date, number, enum, collection or map does not start.

What stops the start is the missing declaration, not the type. Every type can be declared, and once it is, the value travels. That includes a collection and a map: such a value travels as one value, and every expression language reads what is inside it in its own way, which is why a model looking inside it depends on its BPMS.

The wrapper `Boolean` is not the plain `boolean`, and that is deliberate rather than pedantry. A `null` in a gateway condition means something different on every BPMS, and a value nobody computed must not carry a decision. The message says so where it hits you.

The way out you usually want is the getter from [Decoupling BPMN from the data model](#decoupling-bpmn-from-the-data-model). `boolean isLargeAmount()` carries the expression in Java, the model reads nothing but its name, and your data model stays yours. Where you really want the value itself in the BPMS, declare it:

```yaml
vanillabp:
  workflow-modules:
    my-module:
      workflows:
        MyProcess:
          declared-aggregate-values:
            - amount
            - shipping.*
```

An entry names a path in the aggregate. A plain name is the attribute itself, `shipping.*` covers every value below `shipping`, and `shipping.express` is one value below it. A lone `*` covers every value of the aggregate; that is the one line a workflow which already allows the full sync needs, and it is the blunt end of the scale. A declaration says that you looked at the value and know what your BPMS makes of it.

A business rule task is the ordinary reason to declare. A decision table decides about numbers and dates, that is what it is for, and its inputs are variables. Declaring them is the intended way there, not a breach of the rule.

#### A path which does not resolve

Sections of a larger process are usually held as one sub-object per section, and until the section has run that object is `null`. Then `shipping.express` resolves to nothing, and a gateway reading it would decide on a value nobody computed.

VanillaBP stops the workflow there, with a message naming the path and the link which is `null`. A stopped workflow is better than a wrong branch. Two ways lead out, and both are in the message:

1. Make the existence of the section a `boolean` getter on the top level, and share the values of the section only while the section runs. An embedded subprocess has its own scope, and a call activity gives the child process its own variables.
2. Say what is shared while the path does not resolve: `shipping.express=false` in the same list. Declared instead of guessed.

Writing `false` on its own would be the worst answer of all, because nobody can tell it from a `false` somebody computed.

#### The other direction

A `@TaskParam` is read by your handler and by nobody else, so no expression language is involved and only the serialization decides. The rules of this direction differ from the ones above on purpose: a `BigDecimal` is fine as long as an adapter says what its BPMS does with it.

Such a parameter is named at startup in two cases. One is an adapter saying that its BPMS hands the type back as something else. The other is a declaration which names no type at all: `@TaskParam Object` gets a `BigDecimal` from Camunda 7 and a `Double` from Camunda 8, so it has to be declared and covered with tests. A collection and a `Map` are the same case one level down, because the serialization decides what their items become. So in this direction a collection is named although a `BigDecimal` is not, while on the way to the BPMS both need a declaration. In both directions the declaration is the way through.

```yaml
vanillabp:
  workflow-modules:
    my-module:
      workflows:
        MyProcess:
          tasks:
            myTask:
              declared-task-params:
                - amount
```

The key may also stand at the workflow, at the workflow module or at `vanillabp` itself, and the most specific level wins.

An adapter is allowed to answer that it cannot say. That costs a warning and never a failed start: Camunda 8 drops the scale of a decimal inside the broker, which no adapter sees without a running cluster, and an application whose BPMS is unreachable while it boots still has to boot. What each BPMS really does with a type is the four questions every adapter wiki answers, linked above.

### Telling the BPMS that the aggregate changed

The sync points above are the moments VanillaBP talks to the BPMS anyway. Between them the BPMS holds the state of the last push, and now and then that is one state too old: a conditional event waits for exactly the change your code just made, or a gateway would be evaluated before the next task of yours runs. Say so:

```java
@Transactional
public void driverArrived(final String rideId) {
    final var ride = rides.findById(rideId).orElseThrow();
    ride.setDriverArrived(true);
    bpms.aggregateChanged(ride);
}
```

Nothing about WHAT is pushed changes here - it is the same shared part of the aggregate, decided by `@SyncWithBPMS`. The call only says "look again".

The second overload picks the scope:

```java
bpms.aggregateChanged(ride, taskId);      // the scope THAT task runs in
```

The scope a task runs in is the process, an embedded subprocess, or the one iteration of a multi-instance embedded subprocess it belongs to. That is what multi-instance work needs, where every iteration has a scope of its own and a workflow-wide write would be a lost update between them. It is also what an event subprocess with a conditional start event listens on. The task id is the one reported to your `@TaskId` parameter.

Not the task's own context, by the way: where a model gives a task a scope of its own - a boundary event attached to it, one instance of a multi-instance activity - values written there would serve that activity alone and vanish with it. VanillaBP writes around it.

**A task-scoped push does not additionally write the global scope.** A value written in an inner scope shadows the global one there, and writing both would change what the OTHER iterations see - the one thing multi-instance code must not do by accident. So the workflow's global values stay as they were, and a gateway AFTER the multi-instance evaluates the older state unless you push globally as well.

The rest follows the rules of every operation reaching a BPMS. Call it within a transaction: the push is planned there as an outbox entry and written once that transaction committed, on an embedded BPMS as well as on a remote one, because re-evaluating what waits for the change is progress and progress waits for your commit. The BPMS holding the workflow is found by probing. A workflow which already ended makes the push a warned no-op, one no BPMS knows raises a guiding `WorkflowNotFoundException`, and in both cases your aggregate is saved. Repeating a push does no harm either, since the values are read when the push actually happens.

The order between two operations is not guaranteed. Everything scheduled in one transaction is dispatched after the commit, and the outbox picks entries by their due time without ordering them against each other - so a push and a task completion of the same workflow may reach the BPMS in the other order. That holds for an embedded BPMS too, since it is dispatched the same way. Where the order matters, do not schedule both in one transaction. Give the first operation a transaction of its own and open the transaction of the second one only after that one committed: an entry alone in the store is the only one the dispatcher can pick, so a push which has to reach the BPMS before the completion behind it gets there first. That is a sequence your code arranges rather than one the store promises, because the dispatch after a commit runs on a thread of its own.

What a BPMS DOES with new values is its own business: Camunda 7 re-evaluates the conditions of waiting conditional events (which is what makes conditional events usable there at all), Camunda 8 has no conditional events and simply holds the values until something reads them. Each [adapter's](BPMS-adapters) wiki says which.

## Two writers on one aggregate

### Where the second writer comes from

A workflow aggregate belongs to one workflow, so it looks like a single writer. It is not, and a second token in the model is only the second writer you can see in the drawing. An extension reporting about the workflow writes too. A task delivered to two nodes runs twice. So does your own code, from wherever you call it. [The pairs you can run into](#the-pairs-you-can-run-into) lists them.

The token is where it usually starts. One token at a time means one writer at a time, and that stops at the first construct putting a second token into the workflow: a non-interrupting boundary event, a parallel or inclusive gateway, a parallel multi-instance activity, a non-interrupting event subprocess, an ad-hoc subprocess.

The classic case is the reminder:

```
      ┌──────────────────────┐
      │  Wait for approval   │─────────► approved
      └──────────┬───────────┘
            ╭────┴────╮  non-interrupting timer, every 2 days
            │  timer  │───────────────► send reminder, count it
            ╰─────────╯
```

While the approval task is open, the reminder branch runs. Both branches change the same aggregate: the reminder branch in the transaction VanillaBP opens for its `@WorkflowTask` method, the approval in the transaction your application opens around the API call answering the task. Each of them loads the aggregate, changes what it is about and saves it.

A persistence layer writes the whole record. So the transaction committing second writes back the values it read when it started, and what the other branch committed in between is gone. Nothing reports it: no exception, no log line, and the process runs exactly as modelled. That is why this is usually found late, and on the BPMS where the branches overlap longest.

The ad-hoc subprocess is on that list for a reason of its own. It holds activities without sequence flows between them and runs the ones something outside the model picked, so how many tokens it produces is not in the drawing: the same model runs one activity for one workflow and three for the next. VanillaBP therefore names it even where the list it reads is one entry long today, because that list is data and data changes. Which attribute of a model carries the list, and which BPMS has the element at all, is on [the adapter's](BPMS-adapters) page.

### The pairs you can run into

Every pair below loses a write the same way. What differs is who the second writer is, how long the two overlap and which way out reaches them. The time window is the part worth reading first: a pair which overlaps for milliseconds is a bug you will meet once a year, and a pair which overlaps for the length of a remote call is one you will meet this week.

#### An extension's handler against your own code

An extension asks VanillaBP to run a method of your workflow service, and that method writes something into the aggregate while it answers. The Business Cockpit does it when it reports a task or a workflow: the provider may note down what it reported. VanillaBP loads the aggregate, runs the method and saves it afterwards.

You recognise it by a method carrying an annotation of an extension which sets something on the aggregate. A method which only reads is not a writer here, and an extension is able to say that the aggregate must not be saved at all. It says it either for a single call or for a whole annotation of its own, and the Business Cockpit says it when it builds the details of a task somebody opened.

The window starts when VanillaBP loads the aggregate for the handler and ends when that transaction commits. Where the extension calls in from a transaction of yours, the handler joins that transaction, so the second writer is gone and what remains is your own code against itself. Where it calls in after a commit, which is what a report sent through the outbox does, the window is as long as the handler plus the save, and that includes whatever the handler asks the outside world.

A version attribute plus a retry in your own code reaches this pair. So does an attribute only the handler ever writes, because then the two sides do not meet. `@DynamicUpdate` on its own does not reach it where both sides write the same attribute.

#### Two extensions against each other

Two extensions are installed, both have a handler for the same event and both let the aggregate be saved. Each extension plans its own outbox entry, so the two dispatches run on threads of their own and can overlap completely.

You recognise it by two extensions in your dependencies whose annotations sit on the same workflow service class. One extension alone cannot tell you about it, which is why this pair is the one to check by hand when you add the second one.

The window is the overlap of two dispatches, and nothing bounds it: the entries are picked independently and each handler takes as long as it takes.

One entity per extension is the way out which always works, because then nothing is shared. A version attribute turns the loss into an exception instead, and the dispatch which lost is repeated by the outbox. There is no way out inside one extension, so neither `@DynamicUpdate` nor a retry in your own code helps here.

#### Two branches of one model

The reminder above. Two tokens, two `@WorkflowTask` methods, one aggregate, and the branch committing second wins.

You recognise it in the model, and VanillaBP reports it while the application starts (see [what VanillaBP does](#what-vanillabp-does)). The window is the overlap of the two branches, which is usually the longest of all the pairs here: a reminder branch next to an approval task overlaps for as long as the approval is open.

One entity per phase fits this pair best, because the branches do different things and a data model saying so is an improvement anyway. `@DynamicUpdate` fits where the branches write different attributes. Neither fits two branches writing the same attribute, and there a version attribute with a retry is what is left.

#### One task delivered to two nodes

A BPMS delivers a task at least once, so the same task can reach two nodes of your application at the same time. Both load the aggregate, both run your `@WorkflowTask` method, both save.

VanillaBP remembers a processed delivery and answers a repeated one from the record rather than running your method again, so the pair needs the two deliveries to genuinely overlap: the record of the first one is not visible to the second before it commits. You recognise the situation by running more than one node, which every production deployment does, and you see the harmless half of it in the counter `vanillabp.task.redeliveries.deduplicated`.

The window is the length of your method, once, and it is the same window on every BPMS.

A version attribute is the way out. The delivery which lost fails on the conflict, the BPMS redelivers it, and by then the record of the other one is there to answer it. `@DynamicUpdate` does not reach this pair, because both runs write the same attributes, and one entity per phase does not either, because both runs are the same phase.

#### Your application against itself

Two requests change the same aggregate, or a request meets a background job of yours. A form which saves a draft on its own while somebody presses submit is the shape this usually has. VanillaBP is not involved at all, and that is the point of naming it here: the aggregate is an entity of yours and everything which holds for your other entities holds for it.

You recognise it by more than one place in your own code writing the same attribute of the aggregate.

The window is the length of your own transaction.

A version attribute plus a retry is the way out, and it is the only one which is yours to write. One entity per phase does not fit, because both writers are in the same phase.

### What looks like a second writer and is not

Two things look like this and are a different problem, so looking for a version attribute there costs time and finds nothing.

A repeated dispatch which runs the same handler twice is one writer, twice. The second run reads what the first one wrote, so nothing is lost and no version attribute notices anything. What it needs is a handler which survives being run again, which is what [at-least-once delivery](Workflow-tasks) is about. On Spring Boot with JPA the first run is rolled back with the failed dispatch anyway, so the second one starts from where the first one did.

A report which arrives late, or two reports which arrive in the other order, is also not this. The aggregate is intact there and the receiver saw an older state of it. That is a question of which state a report carries, not of which write survived.

### Five ways to deal with it

Which one fits depends on what the writers do, not on preference. The pairs above name the one that reaches them.

1. One entity per phase, so the writers do not share a record at all: the reminder branch counts in its own entity related to the aggregate. The collision cannot happen, at the price of a data model which says what the workflow does.
2. `@DynamicUpdate` (JPA/Hibernate), which writes only the columns a transaction actually changed. Writers touching DIFFERENT attributes then no longer overwrite each other. Two writers touching the SAME attribute still do.
3. A version attribute plus a retry of your own: `@Version` (JPA as well as Spring Data) turns the silent overwrite into an optimistic locking exception, and the transaction which lost has to run again - in your code, where the retry belongs (see below).
4. An additive relation instead of a mutated attribute: the reminder branch adds a row ("reminder sent at ...") rather than incrementing a counter, and whoever needs the number counts the rows. Two writers never touch one value.
5. A call to the outside sent after the commit rather than during the transaction. This one does not prevent the collision, it makes the retry for number 3 safe: the reason a retry is delicate is the remote call a method may already have made, and a call which leaves through a transaction outbox has not happened yet when the transaction rolls back. VanillaBP carries its own work that way, and an [extension](Extensions#if-you-are-building-an-extension-work-for-after-the-commit) may plan work of its own in the same store.

### A retry you can write down

"The retry belongs in your code" is true and helps nobody write it. This is what it looks like, with Spring's `@Retryable`:

```java
@Service
public class ApprovalService {

  @Retryable(retryFor = OptimisticLockingFailureException.class, maxAttempts = 5)
  @Transactional
  public void approve(final String aggregateId, final String approver) {

    // read INSIDE the retry: the instance of the attempt which lost is stale, and
    // saving it again would overwrite the writer which won
    final var aggregate = aggregates
        .findById(aggregateId)
        .orElseThrow();
    aggregate.setApprover(approver);
    bpms.completeTask(aggregate, "approval");

  }

}
```

Three things decide whether this works.

The retried method is the transaction boundary, not something inside it. `@Retryable` on a method which runs inside a transaction someone else opened repeats the body while the failed transaction stays failed, and every attempt after the first one fails on the same rollback-only mark.

The aggregate is read inside the method, never passed in. An instance from before the retry carries the version the conflict was about.

Everything the method does outside your database has to be safe to repeat, and that is the part no annotation fixes. Where the method calls a remote API, move the call out of the transaction: plan it through an outbox, or do it after the commit. Until that is done a retry is worse than a failure, because it repeats the call with nobody watching.

VanillaBP does not apply this recipe to itself, and it says so where the conflict is reported. A `@WorkflowTask` method may have called a remote API before the commit failed, and a silent retry inside the framework would repeat that call and hide the conflict at the same time. [(why)](https://github.com/vanillabp/adapter-platform-integration/blob/main/DECISIONS.md#14-two-writers-on-one-aggregate-are-made-visible-not-resolved)

### What VanillaBP does

It tells you while the application starts, about two of the pairs above.

The first is the model. An adapter reports the elements of a BPMN process which can put a second token into a running workflow, and if the workflow aggregate of that process has no version attribute, you get one WARN per process naming those elements. [Compensation](Compensation#the-order-is-the-engines-answer) is one of them and is named with its shape, because what you need to read there is which throw event starts which handlers. An aggregate carrying a version attribute stays quiet, because then the collision is an exception rather than a silent overwrite. [(why)](https://github.com/vanillabp/adapter-platform-integration/blob/main/DECISIONS.md#14-two-writers-on-one-aggregate-are-made-visible-not-resolved)

The versions your BPMS still holds are read too, where workflows still run on them. A parallel gateway your newest model dropped keeps forking every workflow which was started before it, and those are the workflows which run longest, so a finding drawn from an older model names the version it was read from. It stays one warning per BPMN process either way: the message is about an aggregate which cannot survive two writers, and the model you can still change is the one which speaks first. A BPMS which cannot read a model it holds says nothing, and a version nobody runs on is not read at all.

The second is the extension. Where an extension has a handler for one of your BPMN processes and that handler is allowed to save the aggregate, you get one WARN per process for that as well, naming the extension and the annotation. It is the same condition: the warning is about an aggregate which cannot notice a second writer, so an aggregate carrying a version attribute stays quiet. Whether a single call really saves is decided per call and not at startup, which is why the message says that the handler may save rather than that it does.

An extension whose handlers never write can say that when it is wired, and then you read nothing about it. So a warning you do read is about an extension which may really write, and there is something for you to decide.

The other pairs are yours to find. Two extensions against each other, a task delivered twice and your own code against itself leave no trace a boot can read, and a check which guesses would be worse than this sentence.

It reports the conflict where it owns the transaction, which is a `@WorkflowTask` method, a workflow the BPMS started by itself and the `@WorkflowEnded` notification. When the commit of one of those fails on a version conflict, one ERROR names the workflow module, the BPMN process, the aggregate and the task, and says that whatever the run changed is gone.

It never retries. The exception is passed on unchanged, so the BPMS applies its retry semantics: the job is retried as configured and ends in an incident once the attempts are used up. The reason not to retry inside the framework is the handler itself. It may have called a remote API before the commit failed, and a quiet retry would repeat that call while hiding that anything went wrong. What each BPMS does with such a job is described in [its wiki](BPMS-adapters).

A retried delivery runs your handler again. The record of a processed delivery ([a repeated delivery does not run your handler again](Workflow-tasks)) is written in the same transaction as the aggregate change, so a run which failed on a conflict leaves none behind. That is not a hole in that feature: a handler with side effects has to survive repetition anyway, and a version conflict is one of the ways it happens.

Where the BPMS owns the transaction, VanillaBP sees nothing of it. An embedded engine (Camunda 7) delivers tasks inside its own transaction, so the conflict fails that transaction and the engine decides what happens next - the same story, seen from the engine's side.

It keeps the number of transactions down where it can. A handler VanillaBP runs for an extension uses the transaction it finds open and opens one only where none runs, so a call arriving from a transaction of yours does not produce a second writer in the first place.

### Your side of it

The transaction your application opens around an API call is yours, and so is the retry in it. VanillaBP has no say in that code: it neither knows that the call belongs to a workflow nor when repeating it is safe. Read the aggregate again inside the retry rather than reusing the instance that lost - the whole point of the version attribute is that the instance is stale.
