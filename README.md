# SQL to NoSQL Data Migration with DLoader

Study notes and a practical migration plan for moving data from a relational (SQL) database to a NoSQL database using DLoader.

---

## 1. Introduction to Data Migration

### What is data migration, and why is it important?

Data migration is the process of moving data from one storage system, format, or database engine to another -- for example, moving from MySQL or Oracle to MongoDB or Cassandra.

It matters because applications outgrow their original setup. Moving data carefully lets a team upgrade infrastructure, cut licensing or hardware costs, support new data formats, or improve read/write performance without losing historical records or breaking production apps.

### Key differences between SQL and NoSQL databases

| Aspect | SQL (Relational) | NoSQL (Non-Relational) |
| :--- | :--- | :--- |
| Data model | Tables with rows and columns | Documents (JSON/BSON), key-value, wide-column, or graph |
| Schema | Fixed schema defined upfront | Flexible / dynamic schema |
| Relationships | Normalized across tables using foreign keys and `JOIN`s | Denormalized using embedded objects/arrays or references |
| Scaling | Mostly vertical (bigger server), harder to shard | Built for horizontal scaling across multiple nodes |
| Transactions | Strong ACID guarantees across rows/tables | Eventual consistency by default (with optional multi-doc transactions in newer engines) |

---

## 2. Overview of DLoader

### What is DLoader, and what role does it play?

DLoader is a data migration framework/utility built to automate moving data from relational databases (RDBMS) to NoSQL databases such as MongoDB or Apache Cassandra. Instead of writing one-off scripts for every table and foreign key manually, DLoader inspects the relational schema, maps it to a NoSQL structure, and handles extracting and loading the records.

### Main features and capabilities

- **Schema extraction:** Reads tables, columns, primary keys, and foreign key relationships from the source SQL database.
- **Schema translation:** Maps normalized SQL tables into NoSQL structures (such as document collections or wide-column tables) while preserving relationships.
- **Data transformation & type mapping:** Converts SQL types (`INT`, `DECIMAL`, `DATE`, `TINYINT`) and joins related child rows into embedded structures or references.
- **Automated extraction and bulk loading:** Pulls data from source tables and inserts it into the target NoSQL store in batches, reducing manual errors and data loss.

---

## 3. Migration Process

### Steps to migrate from SQL to NoSQL with DLoader

1. **Audit the source SQL database:** Review table sizes, data types, constraints, and how the application actually queries the data.
2. **Connect source and target:** Configure DLoader with read access to the SQL database and write access to the target NoSQL instance.
3. **Extract and analyze schema:** Let DLoader inspect tables, primary keys, and foreign keys to see which tables are independent and which are child tables.
4. **Define mapping rules:** Decide where related rows should be embedded (e.g. `order_items` inside `orders`) versus kept as references (e.g. `customer_id` or `product_id`).
5. **Run test migration on a staging copy:** Migrate a subset (or full staging snapshot) and check document structure, types, and query performance.
6. **Execute full load and sync:** Run the production migration in batches, then run a final delta sync if the SQL database stayed online during migration.
7. **Verify and cut over:** Validate counts, checksums, and application reads before switching production traffic to the NoSQL database.

### Common challenges and how to address them

- **Loss of relationships / `JOIN`s:** Relational schemas split data across many tables, while NoSQL lacks traditional `JOIN`s. Address this by deciding upfront which relationships to embed vs. reference based on read patterns.
- **Data type mismatches:** SQL `DECIMAL`, `DATE`, or `BOOLEAN` (`TINYINT(1)`) values may not map 1:1. Define explicit type conversion rules before loading.
- **Downtime during large transfers:** Migrating millions of rows can lock tables or interrupt users. Run bulk loads against a read replica and apply incremental updates before cutover.
- **Duplicate or inconsistent legacy data:** Old SQL databases sometimes contain orphan rows or bad formatting. Clean and validate rows prior to or during extraction.

---

## 4. Data Transformation

### How DLoader handles transformation

DLoader reads the relational metadata (primary/foreign keys) and restructures flat rows into nested or denormalized records suited for the target NoSQL engine. One-to-many relationships are typically collapsed into embedded arrays, while many-to-many or large shared entities can stay linked by ID.

### Examples of SQL-to-NoSQL transformations

1. **One-to-many flattening (Orders + Order Items):**
   - *SQL:* Two tables (`orders` and `order_items` linked by `order_id`).
   - *NoSQL (MongoDB):* One `orders` document with an `items` array embedded inside it.
2. **Lookup / reference tables:**
   - *SQL:* A `categories` table joined to `products` via `category_id`.
   - *NoSQL:* Store the `category` name directly on the `product` document (or keep an embedded summary object) to avoid extra lookups.
3. **Data type normalization:**
   - *SQL:* `in_stock TINYINT(1)` stored as `1` or `0`, `created_at DATETIME`.
   - *NoSQL:* Converted to native `boolean` (`true`/`false`) and ISO `Date` / BSON `ISODate`.

---

## 5. Performance Considerations

### Factors to consider during migration

- **Batch size:** Inserting rows one by one is slow over the network, while huge batches can exhaust memory or timeout.
- **Target indexing:** Having too many secondary indexes enabled on the NoSQL target during bulk import slows down writes significantly.
- **Source database load:** Heavy `SELECT` + `JOIN` queries on a live SQL primary can hurt production users.
- **Network throughput and latency:** Moving large datasets across regions adds round-trip overhead.

### How DLoader optimizes performance

- Uses **batched / bulk writes** instead of single-row inserts.
- **Extracts from read replicas** or snapshots where possible so live traffic isn't blocked.
- **Parallelizes reads/writes** across independent tables or ID ranges.
- Encourages creating secondary indexes on the target **after** the initial bulk load finishes.

---

## 6. Consistency and Integrity

### How DLoader maintains consistency and integrity

- Preserves entity semantics when converting primary/foreign keys into embedded documents or typed references.
- Uses repeatable mapping rules and atomic batch writes with logging so failed batches can be retried without corrupting or duplicating partial records.
- Tracks primary keys / IDs during load so interrupted jobs can resume cleanly.

### Strategies to verify migrated data

- **Record count checks:** Compare row counts in SQL (`COUNT(*)`) against document/item counts in NoSQL (accounting for embedded child rows).
- **Checksum / aggregate comparison:** Compare numeric totals such as `SUM(total_amount)` on `orders` between SQL and NoSQL.
- **Spot-checking relationships:** Sample random records by ID and verify nested arrays, dates, booleans, and null fields match the source.
- **Shadow / dual-read testing:** Run read queries from the application against both databases in staging and compare outputs before cutover.

---

## 7. Practical Application: Hypothetical Migration Plan

Suppose we have a small e-commerce SQL database (`shop_db`) with 4 tables (`customers`, `products`, `orders`, `order_items`), seen in `examples/source_schema.sql`, and want to migrate it to MongoDB using DLoader.

### Migration plan & target design

- `customers` -> `customers` collection (1-to-1 document per customer, keeping `customer_id` as reference or mapped `_id`).
- `products` -> `products` collection (converting `in_stock` to boolean and `price` to numeric).
- `orders` + `order_items` -> `orders` collection, where each order document embeds its `items` array (with `product_id`, `product_name`, `quantity`, `unit_price`) since order items are always viewed together with their order. See `examples/target_order_doc.json`.

### Implementation steps

1. **Snapshot / replica setup:** Point DLoader to a read replica of `shop_db` so live shoppers aren't slowed down.
2. **Schema extraction:** Run DLoader's schema analyzer to detect the foreign keys (`orders.customer_id -> customers.id`, `order_items.order_id -> orders.id`, `order_items.product_id -> products.id`).
3. **Configure mapping rules:** Set `customers` and `products` to direct 1-to-1 collection mappings, and configure `order_items` to embed inside `orders.items`.
4. **Dry run on staging:** Run the migration on a 1,000-order sample, inspect the generated JSON documents, and test the app's read queries.
5. **Bulk load without extra indexes:** Load `customers`, `products`, and `orders` in batches (e.g. 1,000 docs per batch), then build indexes on `orders.customerId` and `products.sku`.
6. **Verify:** Check `COUNT(*)` for `customers`, `products`, and `orders`, check `SUM(total)` on `orders`, and verify total embedded item count equals `COUNT(*)` in `order_items`.
7. **Cut over:** Freeze writes briefly (or apply delta changes since snapshot), verify final sync, and point the backend to MongoDB.

---

## 8. Case Studies and Examples

### Real-world examples

- **Netflix (Oracle -> Apache Cassandra):** Early on, Netflix relied on Oracle in a single data center, which hit scaling limits and required downtime for schema changes. Migrating viewing history and session workloads to Cassandra on AWS gave them horizontal scaling across regions without single points of failure.
- **Forbes (Relational CMS -> MongoDB Atlas):** Traffic spikes and rigid relational schemas slowed down feature releases. Moving core CMS and transactional workloads to MongoDB Atlas helped Forbes speed up release cycles (reportedly 4x faster) and cut infrastructure overhead while handling traffic surges.
- **eBay (Relational -> MongoDB alongside SQL):** With hundreds of millions of listings and varied product attributes, rigid tables and heavy `JOIN`s became bottlenecks. eBay adopted MongoDB for high-volume, flexible product/user metadata workloads across thousands of nodes.

### Lessons learned

- Don't migrate everything blindly: companies like eBay kept relational stores where strict multi-table transactions still made sense and moved high-scale or flexible workloads to NoSQL.
- Design the NoSQL schema around **how the app reads data**, not by copying SQL tables 1-to-1.
- Plan for zero-downtime testing and verification before cutting over production traffic.

---

## 9. Conclusion

### Advantages and disadvantages of migrating SQL -> NoSQL

**Advantages:**
- Easier horizontal scaling across distributed servers.
- Flexible schemas that adapt faster when product fields change.
- Faster reads for nested entities (e.g. fetching an order and its items in one query instead of multi-table `JOIN`s).

**Disadvantages:**
- Higher storage usage when data is denormalized/duplicated across documents.
- Harder to enforce strict cross-collection integrity and complex ad-hoc `JOIN` reporting.
- Learning curve for teams used to normalized relational modeling.

### When to recommend DLoader

I would recommend using DLoader when moving a medium-to-large relational database with clear foreign key relationships into a NoSQL store like MongoDB or Cassandra -- especially when manual ETL scripts would take too long or risk dropping relationship mappings. If a project only has a single small flat table, a quick CSV/JSON export is enough; when there are multiple linked tables that need consistent schema transformation, batching, and verification, DLoader is a good fit.
