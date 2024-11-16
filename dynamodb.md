**Overview**

DynamoDB is a fully managed NoSQL database developed by Amazon Web Services (AWS). It stores information based on key-value pairs where each column is the key and a row is its value. It is possible to store a JSON document with DynamoDB.

This simple but powerful database consists of only one table, in which it’s possible to store thousands even millions of records with many columns. It’s worth mentioning that columns across records can be different. As AWS is serverless, it guarantees scalability and tolerates any load a company can have. The companies don’t have to worry about adding or removing capacity.

**Structure of storage**

DynamoDB is a powerful database that stores information without creating relationships among entities. Basically, it only involves a table where information is stored. Every table has the following minimum number of components:

1. **Items**: These are the records that are stored.
1. **Attributes**: They represent the columns that each record has.
1. **Partition key**: These act as the identifier of a record and have to be unique across all tables.
1. **Sort key**: This key is optional and, as its name suggests, allows us to sort the information stored in our table. Sort keys organize repeated primary keys


**Supported data types in DynamoDB**

DynamoDB has some built-in data types that can be used when storing information. Those types are divided into three big groups that have their own subtypes. The three big groups of data types are:

1. **Document types**: These types of fields can store JSON documents. It’s important to consider that these fields can store documents up to 400 KB.

1. **Scalar types**: These types of fields only store one value. For example, a string, a number and so on.

1. **Set type**: This type of field is a set of scalar types. Their type can be string, number, or binary. The size of a set can be up to 400 KB.


<h3><strong>Local Secondary Index (LSI) and Global Secondary Index (GSI) in DynamoDB</strong></h3><p>In Amazon DynamoDB, <strong>indexes</strong> provide a way to query your data using attributes other than the table's primary key (partition key and optional sort key). Two common types of indexes are <strong>Local Secondary Indexes (LSI)</strong> and <strong>Global Secondary Indexes (GSI)</strong>. Both allow you to query data efficiently, but they have different features and trade-offs.</p><h3><strong>1. Local Secondary Index (LSI)</strong></h3><p>A <strong>Local Secondary Index</strong> allows you to create an index on a non-primary key attribute, but it must use the same <strong>partition key</strong> as the base table, and it allows different <strong>sort keys</strong> for the indexed data.</p><ul><li><strong>Partition Key</strong>: The same as the table's partition key.</li><li><strong>Sort Key</strong>: Can be different from the table's sort key (optional).</li><li><strong>Attributes Indexed</strong>: The index allows querying based on the partition key and the alternate sort key, but you can only define the sort key as an alternate key.</li></ul><h4>Example:</h4><p>Consider a table with the following schema:</p><ul><li><strong>Partition Key</strong>: <code>userId</code> (String)</li><li><strong>Sort Key</strong>: <code>timestamp</code> (Number)</li></ul><p>You could create an LSI that indexes the <code>userId</code> with a <strong>different sort key</strong>, such as <code>postType</code> (String).</p><h4><strong>Pros of LSI:</strong></h4><ul><li><strong>Efficient for Queries with the Same Partition Key</strong>: Since it uses the same partition key, queries on LSI are fast and don't require scanning the entire table.</li><li><strong>Supports Multiple Sort Keys</strong>: You can use a different sort key for queries, which can provide a lot of flexibility (e.g., querying by <code>postType</code> or <code>timestamp</code>).</li><li><strong>Consistency</strong>: LSIs support <strong>strongly consistent reads</strong>, just like the main table. This can be important when you need to ensure consistency across queries.</li></ul><h4><strong>Cons of LSI:</strong></h4><ul><li><strong>Max 5 Per Table</strong>: You can only have <strong>up to 5 LSIs</strong> per table. If you need more indexes, you'll need to reconsider your design.</li><li><strong>Requires Defining at Table Creation</strong>: LSIs must be defined at the time the table is created. You cannot add or remove them after the table is created without deleting and recreating the table.</li><li><strong>Storage Overhead</strong>: Since the LSI stores copies of indexed data, it increases storage costs.</li><li><strong>Limited to 10GB per Partition</strong>: The size of the data in an LSI is limited by the <strong>10 GB</strong> maximum size per partition.</li></ul><hr><h3><strong>2. Global Secondary Index (GSI)</strong></h3><p>A <strong>Global Secondary Index</strong> allows you to create an index on <strong>any attribute</strong> (not necessarily part of the primary key) and provides the flexibility to use a different partition key <strong>and sort key</strong> from the base table. GSIs are more flexible in terms of querying data in various ways.</p><ul><li><strong>Partition Key</strong>: Can be different from the table's partition key.</li><li><strong>Sort Key</strong>: Can be different from the table's sort key (optional).</li><li><strong>Attributes Indexed</strong>: You can define any combination of attributes for the partition key and sort key in the GSI.</li></ul><h4>Example:</h4><p>Consider a table with the following schema:</p><ul><li><strong>Partition Key</strong>: <code>userId</code> (String)</li><li><strong>Sort Key</strong>: <code>timestamp</code> (Number)</li></ul><p>You could create a GSI that indexes the table with <code>postType</code> as the partition key and <code>timestamp</code> as the sort key. This would allow you to query data based on <code>postType</code> and <code>timestamp</code>, independent of the table's primary key.</p><h4><strong>Pros of GSI:</strong></h4><ul><li><strong>Flexible Partition and Sort Keys</strong>: Unlike LSIs, GSIs allow you to choose any attribute for the partition key and sort key. This allows you to query the data in many different ways.</li><li><strong>No Size Limit per Partition</strong>: GSIs do not have the 10GB partition limit that applies to LSIs, making them more scalable.</li><li><strong>Can be Added After Table Creation</strong>: GSIs can be created <strong>at any time</strong>, even after the table has been created.</li><li><strong>Can Have Multiple GSIs</strong>: You can create <strong>up to 20 GSIs</strong> per table (depending on your DynamoDB limits), offering more flexibility than LSIs.</li></ul><h4><strong>Cons of GSI:</strong></h4><ul><li><strong>Eventual Consistency</strong>: GSIs only support <strong>eventually consistent reads</strong> by default. If you need strong consistency, you would need to explicitly specify it, and it will come at the cost of higher latency.</li><li><strong>Write Overhead</strong>: Every write to the base table also needs to be propagated to the associated GSIs, which can add overhead to write operations.</li><li><strong>Storage Overhead</strong>: Like LSIs, GSIs store copies of the indexed data, so they also increase storage costs.</li><li><strong>Can Increase Latency</strong>: If you have a large number of GSIs or large amounts of data being written to the table, there can be a slight increase in write latency due to the need to update the GSIs.</li></ul>

<hr><h3><strong>Comparison: LSI vs GSI</strong></h3>

| Feature | Local Secondary Index (LSI) | Global Secondary Index (GSI)
| ---- | ---- | ---- |
Partition Key | Must be the same as the base table's partition key | Can be different from the base table's partition key |
Sort Key | Can be different from the base table's sort key | Can be different from the base table's sort key |
Number of Indexes | Max 5 per table | Max 20 per table (depends on limits) |
Consistency | Strongly consistent reads supported | Eventual consistency by default, can request strongly consistent reads
Size Limit Per Partition | 10 GB per partition (same as table partition size) | No partition size limit (but still constrained by overall table size)
Index Flexibility | Limited to indexes with the same partition key as the table | Highly flexible – can define any partition and sort keys
Creation Time | Must be created at the time of table creation | Can be created or added after table creation
Write Overhead | Similar to the base table (but writes are replicated to the LSI) | Writes require updating the base table and all associated GSIs
Storage Overhead | Additional storage required for each indexed attribute | Additional storage required for each indexed attribute
Use Case | Best for when you need multiple sort keys but the same partition key | Best for when you need to query using different partition keys or flexible sorting
Cost | Generally lower cost than GSI because it uses the same partition key | Higher cost, especially with multiple GSIs, due to flexibility and storage requirements

<h3><strong>When to Use LSI vs GSI</strong></h3><ul><li><p><strong>Use LSI when</strong>:</p><ul><li>You need to query on different sort keys but want to keep the same partition key.</li><li>You require <strong>strongly consistent reads</strong> for your queries.</li><li>Your data is relatively small per partition (because of the 10 GB limit per partition).</li><li>You need only a small number of indexes (since only 5 LSIs are allowed).</li></ul></li><li><p><strong>Use GSI when</strong>:</p><ul><li>You need <strong>flexibility</strong> to query on different partition and sort keys.</li><li>You want to <strong>scale beyond the 10 GB partition limit</strong> per index.</li><li>You need more than 5 indexes (since you can have up to 20 GSIs).</li><li>You can accept <strong>eventual consistency</strong> (or are okay with using strongly consistent reads when required).</li><li>You need to define indexes after the table has been created.</li></ul></li></ul><h3><strong>Summary</strong></h3><ul><li><p><strong>LSI</strong>: Best for scenarios where you need multiple ways to query the same data using different sort keys, while keeping the same partition key. Limited in the number of indexes and must be defined at table creation.</p></li><li><p><strong>GSI</strong>: Best for scenarios requiring more flexibility in querying data, with different partition keys and sort keys. Allows for more indexes, can be added after table creation, but comes with higher write overhead and eventual consistency.</p></li></ul><p>Choosing between LSI and GSI depends on your specific use case, the types of queries you need to support, and the size of your data.</p>



# RCU and WCU

In Amazon DynamoDB, **RCU (Read Capacity Units)** and **WCU (Write Capacity Units)** are terms used to describe the **throughput capacity** of a DynamoDB table. They define how much read and write traffic the table can handle per second, and how much it will cost in terms of provisioned throughput.

Here's a detailed explanation of both RCU and WCU, with examples:

---

### **1. Read Capacity Units (RCU)**

**RCU** determines the amount of read throughput your table can handle. It is used when you read data from a DynamoDB table.

#### **Basic Rule:**
- **1 RCU = 1 strongly consistent read per second** for an item up to **4 KB** in size.
- **1 RCU = 2 eventually consistent reads per second** for an item up to **4 KB** in size.

This means that if you read items from DynamoDB, you'll be consuming read capacity based on:
- Whether the read is **strongly consistent** or **eventually consistent**.
- The **size** of the item being read.

#### **Strongly Consistent Reads**:
When you perform a strongly consistent read, DynamoDB ensures that the data returned is the most up-to-date version. This consumes more read capacity than an eventually consistent read.

#### **Eventually Consistent Reads**:
With eventually consistent reads, DynamoDB may return data that is slightly stale (i.e., it may not reflect the most recent changes), but this is typically faster and consumes less capacity.

---

### **Example of RCU Usage:**

Assume you have a table with the following setup:

- Each item is 4 KB in size.
- You are performing **strongly consistent** reads.

#### **Case 1: Strongly Consistent Read**
1. **Item Size**: 4 KB
2. **Read Type**: Strongly consistent
3. **RCU Consumed**: 1 RCU per read

If you perform **10 strongly consistent reads** of 4 KB items per second, the total RCU consumption per second would be:
- **10 reads * 1 RCPU per read = 10 RCPU (Read Capacity Units)**.

#### **Case 2: Eventually Consistent Read**
1. **Item Size**: 4 KB
2. **Read Type**: Eventually consistent
3. **RCU Consumed**: 0.5 RCPU per read (since 2 eventually consistent reads consume 1 RCPU)

If you perform **10 eventually consistent reads** of 4 KB items per second, the total RCPU consumption per second would be:
- **10 reads * 0.5 RCPU per read = 5 RCPU**.

---

### **2. Write Capacity Units (WCU)**

**WCU** determines the amount of write throughput your table can handle. It is used when you write data to a DynamoDB table.

#### **Basic Rule:**
- **1 WCU = 1 write per second** for an item up to **1 KB** in size.

If the item is larger than 1 KB, the number of WCUs consumed will increase. Specifically:
- For an item that is 2 KB in size, it will consume **2 WCUs** per write.
- For an item that is 3 KB in size, it will consume **3 WCUs** per write, and so on.

#### **Example of WCU Usage:**

Assume the following setup:

- Each item is 2 KB in size.
- You are writing data (using a **PutItem** operation).

#### **Case 1: Write Item of 2 KB**
1. **Item Size**: 2 KB
2. **Write Type**: Standard write
3. **WCU Consumed**: 2 WCUs per write (since each item is 2 KB)

If you perform **5 writes per second** of 2 KB items, the total WCU consumption per second would be:
- **5 writes * 2 WCUs per write = 10 WCUs**.

#### **Case 2: Write Item of 3 KB**
1. **Item Size**: 3 KB
2. **Write Type**: Standard write
3. **WCU Consumed**: 3 WCUs per write (since each item is 3 KB)

If you perform **5 writes per second** of 3 KB items, the total WCU consumption per second would be:
- **5 writes * 3 WCUs per write = 15 WCUs**.

---

### **Provisioned vs. On-Demand Capacity Mode:**

In DynamoDB, you can choose between two modes for capacity:

1. **Provisioned Mode**:
   - You specify the number of RCUs and WCUs your table will use. DynamoDB will ensure that these capacity units are available.
   - If your table exceeds the provisioned capacity (either due to high read or write traffic), the requests may be throttled.
   - Example: If you provision 20 RCU and 30 WCU for your table, it will handle up to 20 strongly consistent reads or 40 eventually consistent reads, and up to 30 writes per second.

2. **On-Demand Mode**:
   - DynamoDB automatically adjusts capacity to handle your workload. You don't need to manually specify RCU or WCU.
   - This mode is ideal for workloads where traffic is unpredictable or variable.
   - DynamoDB automatically scales based on actual usage and charges you per request rather than for provisioned capacity.

---

### **How to Calculate Your Capacity Needs:**

Here’s how you can calculate how much RCU and WCU you need based on your expected workload:

1. **For Read Capacity Units (RCU)**:
   - If each item is 4 KB and you plan to perform **100 strongly consistent reads per second**, you need **100 RCUs**.
   - If each item is 4 KB and you plan to perform **100 eventually consistent reads per second**, you need **50 RCUs** (because two eventually consistent reads consume one RCPU).

2. **For Write Capacity Units (WCU)**:
   - If each item is 2 KB and you plan to perform **50 writes per second**, you need **100 WCUs** (because each 2 KB item consumes 2 WCUs per write).

---

### **Example Scenario**:

Suppose you have an online shopping application where:
- Users place orders (which are 2 KB items).
- You expect to handle **500 writes per second** for orders.
- You also expect **1000 reads per second** of order details, where each read is a **strongly consistent** read.

**Provisioned Capacity Estimate**:
- For **writes**: 500 writes per second * 2 WCUs per write (for 2 KB items) = **1000 WCUs**.
- For **reads**: 1000 reads per second * 1 RCPU per read (for strongly consistent reads of 4 KB items) = **1000 RCUs**.

So, you'd provision **1000 WCUs** and **1000 RCUs** to handle the estimated load.

---

### **Conclusion**:

- **RCU** is for the read throughput, and you get different capacity units based on whether you use strongly consistent or eventually consistent reads and the size of your items.
- **WCU** is for the write throughput, and it depends on the size of the item being written.

If your workload is variable, consider using **On-Demand mode**, where DynamoDB automatically adjusts capacity. However, if you want more predictable cost control, **Provisioned mode** with carefully calculated RCU and WCU values is the way to go.


