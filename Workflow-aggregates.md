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

As mentioned above BPM systems need data to take decisions while processing a workflow. As shown in the examples of [Why is this concept used in VanillaBP?](#why-is-this-concept-used-in-vanillabp) BPMN expression may refer to attributes of the aggregate. But doing so, closely couples your application's data model to the BPMN. You define a contract between your software and the BPMN which has to be fulfilled. This is not a problem when initially implementing a workflow but may be when changing your software due to new requirements.

Imagine a process about packaging items to be shipped. Since years your shipping partner asks you to declare normal or big packages. So, your aggregate may have a property `boolean bigItem` and expressions in the BPMN for two paths are `${bigItem}` and `${not bigItem}`. This is fine, but your shipping partner evolves its pricing and now distinguishes normal, medium and big packages. Since you known your items sizes you simple change your aggregate's attribute `bigItem` to `ItemSize size`, where `ItemSize` is an enum having `Normal`, `Medium` and `Big`. Your database is changed with ease e.g. using a Changeset of [Liquibase](https://www.liquibase.com/) but what about the workflows? Yes, when installing the new version of your software supporting `ItemSize`, there likely will be orders in progress and workflows active expecting the old attribute `bigItem`. In this situation you pray for a BPMS supporting process data migrations. This feature is not a standard and not easy to use: One has to stop the BPMS processing your BPMN, then your new software has to be installed, existing workflows have to be migrated and in the end processing of your BPMN has to be resumed. Hoping your BPMS supports this. **This procedure is error prune and should be avoided!**

It can be easily avoided by rethinking what kind of data a BPMS need to workflow properly: actually only boolean values! It is always about the decision *"Take this specific path?"*. If an exclusive gateway has three outgoing paths, it is three decisions of that kind. So, instead of refering to aggregate properties, you can implement getters in your aggregate describing those decisions

```java
public class Order {
  ...
  private boolean bigItem;
  ...
  public boolean isShippedAsNormalItem() { return !bigItem; }
  public boolean isShippedAsBigItem() { return bigItem; }
}
```

and your BPMNs expression refer to those getters: `${shippedAsNormalItem}`. Changing your aggregate to support `ItemSize` instead can now be done with ease:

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

As you can see, the old BPMNs expression `${shippedAsNormalItem}` is still available although we changed the data model under the hood. Additionally, your BPMN decisions are sentence-like named which makes them better to maintain. **We strongly recommend, to use this simple technique!**