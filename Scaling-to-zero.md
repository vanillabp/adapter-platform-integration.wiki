An idle VanillaBP application can be scaled to zero pods. While no pod runs, nothing in the
application can say when it has work again. But the database knows. Every call VanillaBP still owes
a BPMS is an entry of the phase-two outbox, and each entry has the moment it is due. A tool outside
the application can read that moment while no pod runs, for example a KEDA SQL or MongoDB trigger.
If you only want the query, take the count of your store below, and read the section about the time
zone if you use JDBC.

VanillaBP ships the queries on this page and tests which run them. It does not ship a scaler, a
manifest or a Helm chart.

1. [The queries](#the-queries)<br>
   Two per store: the earliest due moment, and the number of entries due now.
1. [The time zone of the JDBC columns](#the-time-zone-of-the-jdbc-columns)<br>
   The one mistake which looks like a working setup.
1. [What VanillaBP does not promise](#what-vanillabp-does-not-promise)<br>
   Wake-up latency, Knative, a shared Camunda 7 engine and more.

## The queries

Each store has two forms:

- the **earliest due moment**. Use it to see when the application has work again.
- the **count of what is due now**. A KEDA SQL trigger accepts only a number, so this is the form a
  scaler uses.

Neither form looks at when a dispatched entry may be deleted. Housekeeping is no reason to start a
pod. The application deletes those entries in its own housekeeping window once it runs again.

The queries use the default names and the default number of attempts. Replace them where your
application changes them:

- `50` is `vanillabp.outbox.block-after-attempts`. An entry which used up its attempts waits for a
  person, not for a clock.
- `VANILLABP_PHASE_TWO_OUTBOX` is `vanillabp.outbox.jdbc.table`.
- `vanillabp-phase-two-outbox` is `vanillabp.outbox.mongo.collection`.

### JDBC store (Spring Boot and Quarkus)

Both platforms use the same JDBC store and the same table.

```sql
-- the earliest due moment, a UTC time of day without a zone
SELECT MIN(NEXT_ATTEMPT_AT) FROM VANILLABP_PHASE_TWO_OUTBOX
 WHERE STATUS = 'OPEN' AND ATTEMPTS < 50;

-- what is due now (PostgreSQL)
SELECT COUNT(*) FROM VANILLABP_PHASE_TWO_OUTBOX
 WHERE STATUS = 'OPEN' AND ATTEMPTS < 50
   AND NEXT_ATTEMPT_AT <= (now() AT TIME ZONE 'UTC');
```

**Read the next section before you use the count.**

Other databases write "now in UTC" in their own way. These forms are not tested here: MySQL and
MariaDB `UTC_TIMESTAMP(6)`, SQL Server `SYSUTCDATETIME()`, Oracle `SYS_EXTRACT_UTC(SYSTIMESTAMP)`.

### MongoDB store of Spring Boot and of Quarkus

Both platforms write the same layout into the same collection.

```js
// the earliest due moment
db.getCollection("vanillabp-phase-two-outbox")
  .find({status: "OPEN", attempts: {$lt: 50}}, {nextAttemptAt: 1})
  .sort({nextAttemptAt: 1}).limit(1)

// what is due now
db.getCollection("vanillabp-phase-two-outbox")
  .countDocuments({status: "OPEN", attempts: {$lt: 50}, $expr: {$lte: ["$nextAttemptAt", "$$NOW"]}})
```

The filter of the count is what the KEDA MongoDB trigger takes as its `query`:

```json
{"status": "OPEN", "attempts": {"$lt": 50}, "$expr": {"$lte": ["$nextAttemptAt", "$$NOW"]}}
```

`nextAttemptAt` is a BSON date, which is a moment in UTC, and `$$NOW` is the clock of the server. So
the MongoDB queries have no time zone trap.

### gruelbox store (Spring Boot)

The gruelbox store keeps its entries in the table of the gruelbox library, and it writes the time of
day of the application's JVM there. Its queries are described in the README of
[gruelbox-phase-two-outbox](https://github.com/vanillabp/gruelbox-phase-two-outbox).

### What the tests prove

For each store of the platform, a test runs the queries above word for word against the schema the
store creates: `TheScalerQueryOfTheJdbcStoreTest` (on PostgreSQL), and
`TheScalerQueryOfTheMongoStoreTest` of the Spring Boot and of the Quarkus integration. Each test

- compares the earliest due moment with the moment the store itself sleeps until,
- runs the queries after the application stopped,
- checks the count at its edges: an entry due a second ago counts, one due in an hour does not, a
  blocked one never, one without attempts left never, a dispatched one never,
- asks the database whether an index of the store answers both queries,
- covers the time zone case.

An entry which is being dispatched right now is not due. Its due moment moves with the claim on it.
So the count does not include work which a running pod is already doing.

## The time zone of the JDBC columns

**The JDBC columns hold UTC without a time zone. A query which compares them with plain `now()` or
`CURRENT_TIMESTAMP` is off by the zone of the database session, and nothing tells you.**

VanillaBP writes these moments with the clock of the application, converted to UTC. The database
never fills them in. When a PostgreSQL session compares a column without a zone with `now()`, it
reads the column in the session's own zone. In a session which runs in UTC, the plain form gives the
right number, and that is why the mistake hides. Deploy the scaler or the database in another zone,
and the count is wrong by hours. Ahead of UTC, it counts entries which are not due yet, so pods start
too early. Behind UTC, it misses entries which are due, so work waits. Always compare with
`now() AT TIME ZONE 'UTC'`.

## What VanillaBP does not promise

- **A due moment wakes nobody by itself.** The database only holds the moment. Something outside has
  to ask, and has to start a pod.
- **No wake-up latency.** How soon a pod runs after an entry became due depends on the scaler and on
  the start of the pod. KEDA checks its triggers every 30 seconds by default.
- **Knative only for work which comes in as requests.** A due outbox entry is not a request. Knative
  scales on requests, so it does not see this work.
- **The jobs of an embedded Camunda 7 engine are not in the outbox.** An embedded engine runs inside
  the pods, and its own jobs are due as well. Ask its job table too:
  [Scaling to zero on Camunda 7](https://github.com/vanillabp/camunda7-adapter/wiki/Scaling-to-zero).
- **Idleness is not health.** A count of zero says that nothing is due. It does not say that the
  application works.
- **No scaler of its own.** VanillaBP ships these queries and the tests behind them, nothing more.
