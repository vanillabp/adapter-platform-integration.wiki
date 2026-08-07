# About aggregates

## What is an "Aggregate"?

Typically, a workflow requires data to fulfill its purpose, such as customer IDs, order IDs, items ordered. Additionally, during processing new data appears - e.g. like the shipping status. This data has a 1:1 relationship with a particular workflow instance (i.e. a running BPMN process). The VanillaBP SPI uses one dedicated entity per workflow to store this data. In terms of DDD, this entity is called an *[aggregate](https://martinfowler.com/bliki/DDD_Aggregate.html)*:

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

When using JPA for persistence, the aggregate may be split into multiple sub-entities (e.g. one-to-many or many-to-one relationships), but the workflow aggregate root remains the entity directly associated with the workflow:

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

*Heads up:* In this example, JPA is used to define the entities. This is not a requirement by VanillaBP. Any Java class can be used, and any persistence technology. The section [Aggregate persistence](#aggregate-persistence) provides details about this.

## Why is this concept used in VanillaBP?

BPM systems need data to make decisions while running a workflow. For example, if a BPMN model provides two paths after a customer's payment, the BPMS needs to know which path to take. This information is maintained by the application processing the business events (e.g., payment successfully completed) and must be passed to the BPMS. Different BPMS provide different mechanisms for this — some use a list of attributes, others an object tree per workflow.  

Since the goal of VanillaBP is to follow hexagonal architecture, a generic, consistent way to handle this data is required.  

This is where the concept of the *[aggregate](https://martinfowler.com/bliki/DDD_Aggregate.html)* comes in: it defines exactly the data needed to run a workflow. And there’s already a well-known way to handle such data structures: entities. This is also the way how typical applications (without a BPMS) store data.  

VanillaBP leverages this by using the same entities for persistence. In the spirit of hexagonal architecture, adapters handle the specifics of synchronizing domain data with the BPMS as needed, while the data remains owned by the application as if no BPMS were involved. In BPMN, conditions are defined by BPMS specific expressions. Those expressions refer to the attributes of the aggregate:

1. *JUEL:*
    1. `${orderId}`
    1. `${items[1].itemId}` = the second item's `itemId`
1. *FEEL:*
    1. `orderId`
    1. `items[2].itemId` = the second item's `itemId`

# Aggregate persistence

## Persistence technologies supported

Aggregates may be created when needed, loaded when accessed, and saved when changed by the application. However, there are situations where VanillaBP has to handle this on behalf of the application.  

A typical scenario is when the BPMS reaches a service task and the associated code must be executed. VanillaBP handles this by automatically calling a method marked with `@WorkflowTask` and passing the aggregate as a parameter. To do so, VanillaBP needs to be able to **load** the aggregate.  

Other situations require VanillaBP to **write** the aggregate — for example, when starting a process, it must ensure that the aggregate's data is persisted before upcoming BPMN tasks.  

Depending on the platform and persistence technology used, you may not need to care about this, as it is handled automatically by VanillaBP (e.g., Spring Boot + JPA). **Check your [supported platform](Platform-integrations) for out-of-the-box implementations!**  

If your persistence technology is not currently supported, you must provide a component (Spring bean / CDI bean) implementing the interface `io.vanillabp.integration.spi.AggregatePersistenceAware<A>`, which is specific to the given aggregate:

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

All methods are `default` methods throwing an exception with a guiding message, so your implementation stays source-compatible when methods are added — implement every method VanillaBP actually uses for your aggregates. `getAggregateIdType()` is special: its default detects the ID type by reflection and **does not throw**. The aggregate's ID crosses VanillaBP's transaction outbox serialized as a `String`, so the type has to round-trip losslessly (`String`, boxed numbers, `BigInteger`/`BigDecimal`, `Boolean` or `UUID` — validated at startup). If your persistence layer owns the serialized form itself, override `getAggregateIdType()` to return `null` — the serialized `String` is then passed through unchanged.

This interface is platform-independent: you implement the very same interface regardless of whether your application runs on Spring Boot or Quarkus. It is part of the artifact `io.vanillabp:vanillabp-integration-spi` which is available transitively through the platform support module you already use for workflow modules (`io.vanillabp:vanillabp-spring-boot-support` / `io.vanillabp:vanillabp-quarkus-support`) — no additional dependency is required. If more than one implementation matches an aggregate, the one with the most specific generic aggregate type wins (superclasses and implemented interfaces are taken into account).

## Decoupling BPMN from the data model

As mentioned earlier, BPM systems need data to make decisions while executing a workflow. As shown in the examples in [Why is this concept used in VanillaBP?](#why-is-this-concept-used-in-vanillabp), BPMN expressions can directly reference attributes of an aggregate. While this works, it tightly couples your application’s data model to the BPMN. In effect, you create a contract between your code and the process definition that must be kept in sync. This is usually fine during the initial implementation, but it becomes problematic once requirements change.

Consider a process for packaging items for shipment. For years, your shipping partner only distinguished between *normal* and *big* packages. Your aggregate therefore contains a property `boolean bigItem`, and the BPMN uses expressions like `${bigItem}` and `${not bigItem}` to route the flow. This works well — until the pricing model changes and the shipping partner now differentiates between *normal*, *medium*, and *big* packages.

Since you already know the item sizes, you update your aggregate from `boolean bigItem` to `ItemSize size`, where `ItemSize` is an enum with values `Normal`, `Medium`, and `Big`. Updating the database is straightforward, for example using a changeset in [Liquibase](https://www.liquibase.com/). But what about running workflows?

When you roll out the new version of your software, there will likely be orders already in progress. Their active workflows still expect the old attribute `bigItem`. At this point, you start hoping that your BPMS supports process data migrations. Unfortunately, this is neither standardized nor easy to use. Typically, you must stop BPMN processing, deploy the new software version, migrate existing workflow instances, and then resume execution—assuming your BPMS supports all of this. **This procedure is error-prone and should be avoided.**

The problem can be avoided by rethinking what kind of data a BPMS actually needs to execute a workflow. In practice, it only needs boolean decisions. Every gateway boils down to the question: *“Should this specific path be taken?”*. An exclusive gateway with three outgoing paths represents three such decisions.

Instead of referencing raw aggregate properties, you can express these decisions explicitly by adding getters to your aggregate:

```java
public class Order {
  ...
  private boolean bigItem;
  ...
  public boolean isShippedAsNormalItem() { return !bigItem; }
  public boolean isShippedAsBigItem() { return bigItem; }
}
```

Your BPMN then references these getters, for example `${shippedAsNormalItem}`. When you later switch the data model to use `ItemSize`, the change becomes trivial:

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

As you can see, the existing BPMN expression ${shippedAsNormalItem} continues to work, even though the underlying data model has changed. At the same time, the decision logic in your BPMN becomes more readable and intention-revealing. **We strongly recommend using this simple technique.**

However, there is one exception to this pattern when it comes to BPMN *multi-instance* constructs. Some BPMS are satisfied with a simple number that defines how many times a *multi-instance* task should be executed. To use an expression like `${numberOfItems}` in BPMN, the following getter is sufficient:

```java
public class Order {
  ...
  Set<OrderItem> items;
  ...
  public int getNumberOfItems() { return items == null ? 0 : items.size(); }
}
```

Other BPMS require an actual collection to work with. To use an expression like `${itemIds}` in BPMN, you can expose a getter returning a list:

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

When this approach is used to drive a BPMN *multi-instance embedded subprocess*, you may need to evaluate expressions against individual items, for example `${orderItems[1].shippedAsNormalItem}`. In this case, it is recommended to introduce dedicated data transfer objects (DTOs) and mappers:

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

This keeps the BPMN expressions stable and intention-revealing, while preventing the workflow from depending directly on internal domain model details.

## Fine-grained control over attributes synchronized to the BPMS

**Whether an aggregate is synchronized at all — and what "synchronized" even means — is the [BPMS adapter's](BPMS-adapters) business.** As long as your aggregate carries no sync-specific annotation, the adapter decides: some BPMS read the aggregate directly while evaluating BPMN expressions and need nothing handed over, others can only work with what VanillaBP gives them. Look it up in [your adapter's wiki](BPMS-adapters) — it also documents when the data is handed over and what the BPMS does with it.

**You take control with the first annotation.** As soon as one sync-specific annotation appears anywhere on the aggregate, the adapter's default steps back and your annotations decide.

**If you annotate only attributes, the class' behavior is derived from them** — because naming some attributes only makes sense as a rule about the others:

- attributes marked `@SyncWithBPMS` mean "share exactly these" — the class behaves as if it was annotated `@NoSyncWithBPMS`,
- attributes marked `@NoSyncWithBPMS` mean "share everything but these" — the class behaves as if it was annotated `@SyncWithBPMS`.

Mixing both annotations on the attributes of a class that is not annotated itself has no such reading — is the rest shared or not? VanillaBP does not guess: **the application does not start** and the message names the class, the conflicting attributes and the fix (annotate the class explicitly). The check runs at startup for every workflow aggregate and every nested type reachable from it, so you learn about it on the next boot and not when a workflow reaches a sync point.

One thing is never up to the annotations: a BPMS without a business key of its own receives the workflow aggregate's ID as a technical value, named after the aggregate's ID attribute (see [the workflow aggregate's ID](#the-workflow-aggregates-id)). That is how VanillaBP finds the workflow again — it cannot be excluded.

To minimize the amount of data stored in the BPMS and to decouple your BPMN model from your software as much as possible, you should synchronize only what is actually required. VanillaBP provides the annotations `@SyncWithBPMS` and `@NoSyncWithBPMS` for this purpose:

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

The example explicitly excludes selected values from synchronization. Next example is a good fit if you want to follow the guidelines described in [Decoupling BPMN from the data model](#decoupling-bpmn-from-the-data-model), since it explicitly includes values to synchronization:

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

**Every attribute inherits the behavior of its owner** until you override it: an attribute of the aggregate inherits from the aggregate class (which in turn inherits from the adapter's default), a nested object's attributes inherit from the attribute holding them, and a collection's elements inherit from the collection. A DTO carrying no annotation therefore behaves exactly like the attribute it is used for — it is never "fully shared" on its own account. Annotating the DTO class itself overrides that wherever the DTO is used — and so does the behavior derived from its own attributes, since every type decides its base behavior the same way as the aggregate does. This is how you reduce synchronization to the bare minimum:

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

This results in a data structure similar to the following, which is what the BPMS is given:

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

- **Attributes** are the readable JavaBean properties of your aggregate — including the intention-revealing getters recommended above; a getter's annotation wins over the annotation of a field of the same name.
- **Values** are converted to plain types every BPMS understands: enums become their name, `java.time` values / UUIDs and similar JDK types their string form, collections and arrays become lists, nested objects become maps.
- **Cycles are cut, not followed.** The bidirectional relations ordinary entities have (`order` → `item` → `order`) are the normal case: an object already on the current path is replaced by a harmless reference (its type and identity) instead of being expanded again — which would repeat the entire subtree once per nesting level. Independently of that, nesting is followed at most ten levels deep (a workflow aggregate is not a graph database).
- **Sync points** are the moments VanillaBP talks to the BPMS on behalf of a workflow: starting a workflow (also by message), **the end of a `@WorkflowTask` method** (the task is reported as completed, or as a BPMN error), completing or canceling an asynchronous task, completing or canceling a user task, and correlating a message. Everything shared is handed over at every sync point — a changed-values-only optimization is deliberately not done (it would make the BPMS' copy a second source of truth). The sync point at the end of a `@WorkflowTask` matters most for a gateway placed right behind that task: it evaluates what the method produced.
- **Never the other way round:** the BPMS never writes back into your aggregate. The aggregate is the single source of truth; the only values VanillaBP reads from the BPMS are those a `@TaskParam` explicitly asks for, which the BPMN model provides deliberately.



