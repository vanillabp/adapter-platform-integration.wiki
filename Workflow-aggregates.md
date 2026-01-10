# About aggregates

## What is an "Aggregate"?

Typically, a workflow requires data to fulfill its purpose, such as customer IDs, order IDs, items ordered. Additionally, during processing processing-data appears like shipping status of each item. This data has a 1:1 relationship with a particular workflow instance (i.e. a running BPMN process). The VanillaBP SPI uses one dedicated entity per workflow to store this data. In terms of DDD, this entity is called an *[aggregate](https://martinfowler.com/bliki/DDD_Aggregate.html)*:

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
@IdClass(OrderItemId.class)
@Getter
@Setter
public class OrderItem {
  @Id
  @ManyToOne
  private Order orderId;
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
  Set<OrderItem> items;
}
```

*Heads up:* In this example, JPA is used to define the entities. This is not a requirement in VanillaBP. Any Java class can be used, and any persistence technology. The section [Aggregate persistence](#aggregate-persistence) provides details about this.

## Why is this concept used in VanillaBP?

BPM systems need data to make decisions while running a workflow. For example, if a BPMN model provides two paths after a customer's payment, the BPMS needs to know which path to take. This information is maintained by the application processing the business events (e.g., payment successfully completed) and must be passed to the BPMS. Different BPMS provide different mechanisms for this — some use a list of attributes, others an object tree per workflow.  

Since the goal of VanillaBP is to follow hexagonal architecture, a generic, consistent way to handle this data is required.  

This is where the concept of the *[aggregate](https://martinfowler.com/bliki/DDD_Aggregate.html)* comes in: it defines exactly the data needed to run a workflow. And there’s already a well-known way to handle such data structures: entities. This is how typical applications store data without a BPMS.  

VanillaBP leverages this by using the same entities for persistence. In the spirit of hexagonal architecture, adapters handle the specifics of synchronizing domain data with the BPMS as needed, while the data remains owned by the application as if no BPMS were involved. In BPMN conditions are defined by BPMS specific expressions. Those expressions refer to the attributes of the aggregate:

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

Other situations require VanillaBP to **write** the aggregate — for example, when starting a process, it must ensure that the aggregate's data is persisted for upcoming BPMN tasks.  

Depending on the platform and persistence technology used, you may not need to care about this, as it is handled automatically by VanillaBP (e.g., Spring Boot + JPA). **Check your [supported platform](Platform-integrations) for out-of-the-box implementations!**  

If your persistence technology is not currently supported, you must provide a component implementing the interface `AggregatePersistenceAware`, which is specific to the given aggregate.

## Fine control of attributes synchronized to the BPMS



## Decoupling BPMN from the data model

As mentioned earlier, BPM systems need data to make decisions while executing a workflow. As shown in the examples in [Why is this concept used in VanillaBP?](#why-is-this-concept-used-in-vanillabp), BPMN expressions can directly reference attributes of an aggregate. While this works, it tightly couples your application’s data model to the BPMN. In effect, you create a contract between your code and the process definition that must be kept in sync. This is usually fine during the initial implementation, but it becomes problematic once requirements change.

Consider a process for packaging items for shipment. For years, your shipping partner only distinguished between *normal* and *big* packages. Your aggregate therefore contains a property `boolean bigItem`, and the BPMN uses expressions like `${bigItem}` and `${not bigItem}` to route the flow. This works well — until the pricing model changes and the shipping partner now differentiates between *normal*, *medium*, and *big* packages.

Since you already know the item sizes, you update your aggregate from `boolean bigItem` to `ItemSize size`, where `ItemSize` is an enum with values `Normal`, `Medium`, and `Big`. Updating the database is straightforward, for example using a changeset in [Liquibase](https://www.liquibase.com/). But what about running workflows?

When you roll out the new version of your software, there will likely be orders already in progress. Their active workflows still expect the old attribute `bigItem`. At this point, you start hoping that your BPMS supports process data migrations. Unfortunately, this is neither standardized nor easy to use. Typically, you must stop BPMN processing, deploy the new software version, migrate existing workflow instances, and then resume execution—assuming your BPMS supports all of this. **This procedure is error-prone and should be avoided.**

The problem can be avoided by rethinking what kind of data a BPMS actually needs to execute a workflow. In practice, it only needs boolean decisions. Every gateway boils down to the question: *“Should this specific path be taken?”* An exclusive gateway with three outgoing paths represents three such decisions.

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
