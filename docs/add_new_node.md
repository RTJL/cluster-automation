# How to add new node to a cluster

[Reference link](https://clickhouse.com/docs/engines/table-engines/special/distributed#distributed-clusters)

1 replica, only 1 copy of the data.


## Steps

### 1. Create the DB, table on the NEW node

1. Create the DB

```sql
CREATE DATABASE IF NOT EXISTS uk;
```

2. Create the data table

```sql
CREATE TABLE IF NOT EXISTS uk.uk_price_paid_local
(
    price UInt32,
    date Date,
    postcode1 LowCardinality(String),
    postcode2 LowCardinality(String),
    type Enum8('terraced' = 1, 'semi-detached' = 2, 'detached' = 3, 'flat' = 4, 'other' = 0),
    is_new UInt8,
    duration Enum8('freehold' = 1, 'leasehold' = 2, 'unknown' = 0),
    addr1 String,
    addr2 String,
    street LowCardinality(String),
    locality LowCardinality(String),
    town LowCardinality(String),
    district LowCardinality(String),
    county LowCardinality(String)
)
ENGINE = ReplicatedMergeTree('/clickhouse/tables/{database}/{table}/{shard}', '{replica}')
ORDER BY (postcode1, postcode2, addr1, addr2)
PARTITION BY toYYYYMM(date);
```

### 2. Update config file, add new node into cluster

Need to update the config file.

#### Before

Only 1 shard (1 node).

##### Check cluster topology

```sql
SELECT
    cluster,
    shard_num,
    replica_num,
    host_name,
    port
FROM system.clusters

Query id: 0038483e-33be-408a-abc4-815e75be1cf1

   ┌─cluster─────┬─shard_num─┬─replica_num─┬─host_name─────┬─port─┐
1. │ cluster_abc │         1 │           1 │ clickhouse-01 │ 9000 │
2. │ default     │         1 │           1 │ localhost     │ 9000 │
   └─────────────┴───────────┴─────────────┴───────────────┴──────┘
```

Only 1 host(node), `clickhouse-01`

##### Config File

```xml
 <remote_servers>
    <cluster_abc>
        <shard>
            <weight>1</weight>
            <name>shard_01</name>
            <replica>
                <host>node-1</host>
                <port>9000</port>
            </replica>
        </shard>
    </cluster_abc>
</remote_servers>
```

#### After

Add in 1 more shard.

The writes will be distributed evenly across both shards, because of the same `weight`.

##### Config File

Add the new shard into the config for ALL nodes

```xml
 <remote_servers>
    <cluster_abc>
        <shard>
            <weight>1</weight>
            <name>shard_01</name>
            <replica>
                <host>node-1</host>
                <port>9000</port>
            </replica>
        </shard>

        <!-- NEW NODE START -->
        <shard>
            <weight>1</weight>
            <name>shard_02</name>
            <replica>
                <host>node-2</host>
                <port>9000</port>
            </replica>
        </shard>
        <!-- NEW NODE END -->
    </cluster_abc>
</remote_servers>
```

##### Check cluster topology

```sql
SELECT
    cluster,
    shard_num,
    replica_num,
    host_name,
    port
FROM system.clusters

Query id: ab07825b-fb19-4453-a919-30743a77c3f1

   ┌─cluster─────┬─shard_num─┬─replica_num─┬─host_name─────┬─port─┐
1. │ cluster_abc │         1 │           1 │ clickhouse-01 │ 9000 │
2. │ cluster_abc │         2 │           1 │ clickhouse-02 │ 9000 │
3. │ default     │         1 │           1 │ localhost     │ 9000 │
   └─────────────┴───────────┴─────────────┴───────────────┴──────┘
```

Got 2 host now,

`clickhouse-01`

`clickhouse-02` (NEW one)

## Writes

Writes should be distributed evenly now.

### Before

```sql
SELECT
    _shard_num AS shard,
    partition,
    count() AS parts,
    sum(rows) AS rows
FROM clusterAllReplicas('cluster_abc', system.parts)
WHERE (database = 'uk') AND (`table` = 'uk_price_paid_local') AND active
GROUP BY shard, partition
ORDER BY shard, partition ASC

Query id: 05a7988d-accd-41f0-90a0-dec898bd4884

    ┌─shard─┬─partition─┬─parts─┬─rows─┐
 1. │     1 │ 199501    │     1 │    9 │
 2. │     1 │ 199502    │     1 │    4 │
 3. │     1 │ 199503    │     1 │    6 │
 4. │     1 │ 199504    │     1 │    7 │
 5. │     1 │ 199505    │     1 │    5 │
 6. │     1 │ 199506    │     1 │    9 │
 7. │     1 │ 199507    │     1 │   12 │
 8. │     1 │ 199508    │     1 │    8 │
 9. │     1 │ 199509    │     1 │    7 │
10. │     1 │ 199510    │     1 │    8 │
11. │     1 │ 199511    │     1 │   15 │
12. │     1 │ 199512    │     1 │   10 │
13. │     1 │ 199602    │     1 │    6 │
14. │     1 │ 199603    │     1 │    2 │
15. │     1 │ 199604    │     1 │    3 │
16. │     1 │ 199605    │     1 │    6 │
17. │     1 │ 199606    │     1 │    4 │
18. │     1 │ 199607    │     1 │    5 │
19. │     1 │ 199608    │     1 │    5 │
20. │     1 │ 199609    │     1 │    6 │
21. │     1 │ 199611    │     1 │    5 │
22. │     1 │ 199612    │     1 │    4 │
    └───────┴───────────┴───────┴──────┘
```

### After

Try inserting in new data into the distributed table

expected output should be both nodes should have the same number of rows for partition >= `199601`

#### Insert 

```sql
INSERT INTO uk.uk_price_paid_distributed
SELECT
    toUInt32(price_string) AS price,
    parseDateTimeBestEffortUS(time) AS date,
    splitByChar(' ', postcode)[1] AS postcode1,
    splitByChar(' ', postcode)[2] AS postcode2,
    transform(a, ['T', 'S', 'D', 'F', 'O'], ['terraced', 'semi-detached', 'detached', 'flat', 'other']) AS type,
    b = 'Y' AS is_new,
    transform(c, ['F', 'L', 'U'], ['freehold', 'leasehold', 'unknown']) AS duration,
    addr1,
    addr2,
    street,
    locality,
    town,
    district,
    county
FROM url('http://prod1.publicdata.landregistry.gov.uk.s3-website-eu-west-1.amazonaws.com/pp-complete.csv', 'CSV', 'uuid_string String,\n    price_string String,\n    time String,\n    postcode String,\n    a String,\n    b String,\n    c String,\n    addr1 String,\n    addr2 String,\n    street String,\n    locality String,\n    town String,\n    district String,\n    county String,\n    d String,\n    e String')
WHERE toYYYYMM(date) >= '199601'
LIMIT 100
SETTINGS max_http_get_redirects = 10
```

#### check after insert

```sql
SELECT
    _shard_num AS shard,
    partition,
    count() AS parts,
    sum(rows) AS rows
FROM clusterAllReplicas('cluster_abc', system.parts)
WHERE (database = 'uk') AND (`table` = 'uk_price_paid_local') AND active
GROUP BY
    shard,
    partition
ORDER BY
    partition ASC,
    shard ASC

    ┌─shard─┬─partition─┬─parts─┬─rows─┐
... │                .......           │
13. │     2 │ 199601    │     1 │    3 │

14. │     1 │ 199602    │     1 │    6 │
15. │     2 │ 199602    │     1 │    5 │

16. │     1 │ 199603    │     1 │    2 │
17. │     2 │ 199603    │     1 │    4 │

18. │     1 │ 199604    │     1 │    3 │
19. │     2 │ 199604    │     1 │    7 │

20. │     1 │ 199605    │     1 │    6 │
21. │     2 │ 199605    │     1 │    4 │

22. │     1 │ 199606    │     1 │    4 │
23. │     2 │ 199606    │     1 │    2 │

24. │     1 │ 199607    │     1 │    5 │
25. │     2 │ 199607    │     1 │    3 │

26. │     1 │ 199608    │     1 │    5 │
27. │     2 │ 199608    │     1 │    5 │

28. │     1 │ 199609    │     1 │    6 │
29. │     2 │ 199609    │     1 │    5 │

30. │     2 │ 199610    │     1 │    7 │

31. │     1 │ 199611    │     1 │    5 │
32. │     2 │ 199611    │     1 │    6 │

33. │     1 │ 199612    │     1 │    4 │
34. │     2 │ 199612    │     1 │    3 │
    └───────┴───────────┴───────┴──────┘
```

Writes are spread into both shards now
