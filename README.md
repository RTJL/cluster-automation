# Cluster Automations

- Node failure
- Node run out of disk space

## Setup

Keeper
- 1 node

Data
- 2 node, 2 replicas, 1 shard

### Keeper

check if alive

`echo ruok | nc localhost 9181`

### Data

cluster topology

```sql
SELECT
    cluster,
    shard_num,
    replica_num,
    host_name,
    port
FROM system.clusters;
```

keeper cluster status

```sql
SELECT *
FROM system.zookeeper
WHERE path IN ('/', '/clickhouse');
```

#### Init

1. Create the DB

```sql
CREATE DATABASE IF NOT EXISTS uk;
```

2. Create the data table

```sql
CREATE TABLE IF NOT EXISTS uk.uk_price_paid_local
-- ON CLUSTER cluster_abc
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

3. Create the distributed table

```sql
CREATE TABLE IF NOT EXISTS uk.uk_price_paid_distributed
-- ON CLUSTER cluster_abc
ENGINE = Distributed('cluster_abc', 'uk', 'uk_price_paid_local', rand());
```

4. Insert data into data table via the distributed table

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
FROM url(
    'http://prod1.publicdata.landregistry.gov.uk.s3-website-eu-west-1.amazonaws.com/pp-complete.csv',
    'CSV',
    'uuid_string String,
    price_string String,
    time String,
    postcode String,
    a String,
    b String,
    c String,
    addr1 String,
    addr2 String,
    street String,
    locality String,
    town String,
    district String,
    county String,
    d String,
    e String'
)
LIMIT 100
SETTINGS max_http_get_redirects=10;
```

## Node reach high disk usage

Only 1 node(1 shard) currently, 80% disk usage.

1. add new node to cluster

2. Update the write endpoint, include the new node.

    Just distribute evenly first.

    If use distributed table, then no need to do this manually.

3. Move 50% of partitions from original node --> new node

### How to add new node to a cluster

[Reference link](https://clickhouse.com/docs/engines/table-engines/special/distributed#distributed-clusters)

1 replica, only 1 copy of the data.

### How to rebalance (move the partitions to new node)

[ref](https://clickhouse.com/docs/sql-reference/statements/alter/partition#move-partition-to-table)



##

