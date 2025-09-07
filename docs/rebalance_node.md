# How to rebalance (move the partitions to new node)

[useful links](https://chistadata.com/parts-and-partitions-in-clickhouse-part-ii/)

[link 2](https://chistadata.com/shard-rebalancing-methods-in-clickhouse/)

## Steps 

### 1. Fetch part from another replica

#### Before

##### Cluster

- data query whole cluster

    ```sql
    SELECT *
    FROM uk.uk_price_paid_distributed
    WHERE toYYYYMM(date) = '199501'

    Query id: 7d0ddabc-3194-4f1b-9686-bcdf0a05af93

       ┌─price─┬───────date─┬─postcode1─┬─postcode2─┬─type──────────┬─is_new─┬─duration──┬─addr1─┬─addr2─┬─street────────────┬─locality─────┬─town────────┬─district──────────────┬─county─────────────┐
    1. │ 37781 │ 1995-01-13 │ DN11      │ 9XB       │ semi-detached │      1 │ freehold  │ 40    │       │ HOLLY CROFT GROVE │ TICKHILL     │ DONCASTER   │ DONCASTER             │ SOUTH YORKSHIRE    │
    2. │ 48000 │ 1995-01-27 │ LA1       │ 1SY       │ terraced      │      0 │ freehold  │ 26    │       │ PORTLAND STREET   │ LANCASTER    │ LANCASTER   │ LANCASTER             │ LANCASHIRE         │
    3. │ 80000 │ 1995-01-27 │ N18       │ 1AW       │ terraced      │      0 │ freehold  │ 118   │       │ PASTEUR GARDENS   │ LONDON       │ LONDON      │ ENFIELD               │ GREATER LONDON     │
    4. │ 69000 │ 1995-01-27 │ NW4       │ 1DJ       │ flat          │      0 │ leasehold │ 56C   │       │ FINCHLEY LANE     │ LONDON       │ LONDON      │ BARNET                │ GREATER LONDON     │
    5. │ 75000 │ 1995-01-27 │ RG21      │ 8XR       │ semi-detached │      0 │ freehold  │ 131   │       │ WINCHESTER ROAD   │ BASINGSTOKE  │ BASINGSTOKE │ BASINGSTOKE AND DEANE │ HAMPSHIRE          │
    6. │ 53000 │ 1995-01-06 │ SG8       │ 9BZ       │ semi-detached │      0 │ freehold  │ 4     │       │ BRIARY LANE       │ ROYSTON      │ ROYSTON     │ NORTH HERTFORDSHIRE   │ HERTFORDSHIRE      │
    7. │ 84500 │ 1995-01-12 │ SO31      │ 6US       │ detached      │      0 │ freehold  │ 26    │       │ DINGLE WAY        │ LOCKS HEATH  │ SOUTHAMPTON │ FAREHAM               │ HAMPSHIRE          │
    8. │ 33500 │ 1995-01-13 │ WN2       │ 5YF       │ semi-detached │      0 │ leasehold │ 12    │       │ THORNVALE         │ ABRAM        │ WIGAN       │ WIGAN                 │ GREATER MANCHESTER │
    9. │ 51000 │ 1995-01-12 │ YO8       │ 8JX       │ semi-detached │      0 │ freehold  │ 30    │       │ SANDWAY DRIVE     │ CAMBLESFORTH │ SELBY       │ SELBY                 │ NORTH YORKSHIRE    │
       └───────┴────────────┴───────────┴───────────┴───────────────┴────────┴───────────┴───────┴───────┴───────────────────┴──────────────┴─────────────┴───────────────────────┴────────────────────┘

    9 rows in set. Elapsed: 0.012 sec.
    ```

##### Old node

- shard & replica number
    ```sql
    SELECT getMacro('shard')

    Query id: 6c9d7a16-748e-4704-923c-1ce0342eee6e

       ┌─getMacro('shard')─┐
    1. │ 01                │
       └───────────────────┘

    SELECT getMacro('replica')

    Query id: 9ecfdce2-e96c-4167-98c6-f091eef70d19

       ┌─getMacro('replica')─┐
    1. │ 01                  │
       └─────────────────────┘
    ```

- part query

    ```sql
    SELECT *
    FROM system.parts
    WHERE (partition = '199501') AND (database = 'uk') AND (`table` = 'uk_price_paid_local') AND active

    Query id: 92f5945b-7c81-4328-b58f-49f1fef7ae14

    Row 1:
    ──────
    partition:                                   199501
    name:                                        199501_0_0_0
    uuid:                                        00000000-0000-0000-0000-000000000000
    part_type:                                   Compact
    active:                                      1
    marks:                                       2
    rows:                                        9
    bytes_on_disk:                               1868
    data_compressed_bytes:                       1222
    data_uncompressed_bytes:                     961
    primary_key_size:                            59
    marks_bytes:                                 104
    secondary_indices_compressed_bytes:          0
    secondary_indices_uncompressed_bytes:        0
    secondary_indices_marks_bytes:               0
    modification_time:                           2025-09-07 01:51:36
    remove_time:                                 1970-01-01 00:00:00
    refcount:                                    1
    min_date:                                    1995-01-06
    max_date:                                    1995-01-27
    min_time:                                    1970-01-01 00:00:00
    max_time:                                    1970-01-01 00:00:00
    partition_id:                                199501
    min_block_number:                            0
    max_block_number:                            0
    level:                                       0
    data_version:                                0
    primary_key_bytes_in_memory:                 111
    primary_key_bytes_in_memory_allocated:       5960
    index_granularity_bytes_in_memory:           25
    index_granularity_bytes_in_memory_allocated: 25
    is_frozen:                                   0
    database:                                    uk
    table:                                       uk_price_paid_local
    engine:                                      ReplicatedMergeTree
    disk_name:                                   default
    path:                                        /var/lib/clickhouse/store/1b0/1b0eda11-e251-485c-99a0-a3c9bef80dca/199501_0_0_0/
    hash_of_all_files:                           4ad6f01f77f8a603e0486c908cc7d4db
    hash_of_uncompressed_files:                  9c49a76f4785337d0d71ccc66eac5bf7
    uncompressed_hash_of_compressed_files:       c3f7e4cdf5019c9901ce30c8b5a87064
    delete_ttl_info_min:                         1970-01-01 00:00:00
    delete_ttl_info_max:                         1970-01-01 00:00:00
    move_ttl_info.expression:                    []
    move_ttl_info.min:                           []
    move_ttl_info.max:                           []
    default_compression_codec:                   LZ4
    recompressio⋯.expression:                    []
    recompression_ttl_info.min:                  []
    recompression_ttl_info.max:                  []
    group_by_ttl_info.expression:                []
    group_by_ttl_info.min:                       []
    group_by_ttl_info.max:                       []
    rows_where_t⋯.expression:                    []
    rows_where_ttl_info.min:                     []
    rows_where_ttl_info.max:                     []
    projections:                                 []
    visible:                                     1
    creation_tid:                                (1,1,'00000000-0000-0000-0000-000000000000')
    removal_tid_lock:                            0
    removal_tid:                                 (0,0,'00000000-0000-0000-0000-000000000000')
    creation_csn:                                0
    removal_csn:                                 0
    has_lightweight_delete:                      0
    last_removal_attempt_time:                   1970-01-01 00:00:00
    removal_state:                               Cleanup thread hasn't seen this part yet
    ```

- data query local only

    ```sql
    SELECT *
    FROM uk.uk_price_paid_local
    WHERE toYYYYMM(date) = '199501'

    Query id: c47be5f3-ebcd-4fd5-b39f-9d7eb97c3534

       ┌─price─┬───────date─┬─postcode1─┬─postcode2─┬─type──────────┬─is_new─┬─duration──┬─addr1─┬─addr2─┬─street────────────┬─locality─────┬─town────────┬─district──────────────┬─county─────────────┐
    1. │ 37781 │ 1995-01-13 │ DN11      │ 9XB       │ semi-detached │      1 │ freehold  │ 40    │       │ HOLLY CROFT GROVE │ TICKHILL     │ DONCASTER   │ DONCASTER             │ SOUTH YORKSHIRE    │
    2. │ 48000 │ 1995-01-27 │ LA1       │ 1SY       │ terraced      │      0 │ freehold  │ 26    │       │ PORTLAND STREET   │ LANCASTER    │ LANCASTER   │ LANCASTER             │ LANCASHIRE         │
    3. │ 80000 │ 1995-01-27 │ N18       │ 1AW       │ terraced      │      0 │ freehold  │ 118   │       │ PASTEUR GARDENS   │ LONDON       │ LONDON      │ ENFIELD               │ GREATER LONDON     │
    4. │ 69000 │ 1995-01-27 │ NW4       │ 1DJ       │ flat          │      0 │ leasehold │ 56C   │       │ FINCHLEY LANE     │ LONDON       │ LONDON      │ BARNET                │ GREATER LONDON     │
    5. │ 75000 │ 1995-01-27 │ RG21      │ 8XR       │ semi-detached │      0 │ freehold  │ 131   │       │ WINCHESTER ROAD   │ BASINGSTOKE  │ BASINGSTOKE │ BASINGSTOKE AND DEANE │ HAMPSHIRE          │
    6. │ 53000 │ 1995-01-06 │ SG8       │ 9BZ       │ semi-detached │      0 │ freehold  │ 4     │       │ BRIARY LANE       │ ROYSTON      │ ROYSTON     │ NORTH HERTFORDSHIRE   │ HERTFORDSHIRE      │
    7. │ 84500 │ 1995-01-12 │ SO31      │ 6US       │ detached      │      0 │ freehold  │ 26    │       │ DINGLE WAY        │ LOCKS HEATH  │ SOUTHAMPTON │ FAREHAM               │ HAMPSHIRE          │
    8. │ 33500 │ 1995-01-13 │ WN2       │ 5YF       │ semi-detached │      0 │ leasehold │ 12    │       │ THORNVALE         │ ABRAM        │ WIGAN       │ WIGAN                 │ GREATER MANCHESTER │
    9. │ 51000 │ 1995-01-12 │ YO8       │ 8JX       │ semi-detached │      0 │ freehold  │ 30    │       │ SANDWAY DRIVE     │ CAMBLESFORTH │ SELBY       │ SELBY                 │ NORTH YORKSHIRE    │
       └───────┴────────────┴───────────┴───────────┴───────────────┴────────┴───────────┴───────┴───────┴───────────────────┴──────────────┴─────────────┴───────────────────────┴────────────────────┘
    ```

##### New node

- shard
    ```sql
    SELECT getMacro('shard')

    Query id: 6c9d7a16-748e-4704-923c-1ce0342eee6e

       ┌─getMacro('shard')─┐
    1. │ 02                │
       └───────────────────┘
    SELECT getMacro('replica')

    Query id: 9ecfdce2-e96c-4167-98c6-f091eef70d19

       ┌─getMacro('replica')─┐
    1. │ 02                  │
       └─────────────────────┘
    ```

- part query

    ```sql
    SELECT *
    FROM system.parts
    WHERE (partition = '199501') AND (database = 'uk') AND (`table` = 'uk_price_paid_local') AND active

    Query id: c616e985-3159-479d-8187-c02d2630278e

    Ok.

    0 rows in set. Elapsed: 0.009 sec.
    ```

- data query local only

    ```sql
    SELECT *
    FROM uk.uk_price_paid_local
    WHERE toYYYYMM(date) = '199501'

    Query id: 9106e96c-6322-4c6f-a085-068b2e0904d4

    Ok.

    0 rows in set. Elapsed: 0.004 sec.
    ```

#### Run the query to fetch

```sql
ALTER TABLE uk.uk_price_paid_local 
FETCH PART '199501_0_0_0' 
FROM '/clickhouse/tables/uk/uk_price_paid_local/01';
```

#### Will appear in the detached parts table in NEW node

```sql
SELECT *
FROM system.detached_parts
FORMAT vertical

Query id: b5a11828-59d7-44d9-8e10-1310f25401e4

Row 1:
──────
database:          uk
table:             uk_price_paid_local
partition_id:      199501
name:              199501_0_0_0
bytes_on_disk:     2704
modification_time: 2025-09-07 03:24:15
disk:              default
path:              /var/lib/clickhouse/store/331/331aaffb-bc53-41fc-82f9-3d9819cdc9ac/detached/199501_0_0_0
reason:
min_block_number:  0
max_block_number:  0
level:             0

1 row in set. Elapsed: 0.007 sec.
```

### 2. Attach part in NEW node

```sql
ALTER TABLE uk.uk_price_paid_local ATTACH PART '199501_0_0_0';
```

#### Part will appear in NEW node now

```sql
SELECT *
FROM system.parts
WHERE (partition = '199501') AND (database = 'uk') AND (`table` = 'uk_price_paid_local')

Query id: b5def343-0046-4841-9f65-0bfd5bba0d32

Row 1:
──────
partition:                                   199501
name:                                        199501_0_0_0
uuid:                                        00000000-0000-0000-0000-000000000000
part_type:                                   Compact
active:                                      1
marks:                                       2
rows:                                        9
bytes_on_disk:                               1868
data_compressed_bytes:                       1222
data_uncompressed_bytes:                     961
primary_key_size:                            59
marks_bytes:                                 104
secondary_indices_compressed_bytes:          0
secondary_indices_uncompressed_bytes:        0
secondary_indices_marks_bytes:               0
modification_time:                           2025-09-07 03:24:15
remove_time:                                 1970-01-01 00:00:00
refcount:                                    1
min_date:                                    1995-01-06
max_date:                                    1995-01-27
min_time:                                    1970-01-01 00:00:00
max_time:                                    1970-01-01 00:00:00
partition_id:                                199501
min_block_number:                            0
max_block_number:                            0
level:                                       0
data_version:                                0
primary_key_bytes_in_memory:                 0
primary_key_bytes_in_memory_allocated:       0
index_granularity_bytes_in_memory:           25
index_granularity_bytes_in_memory_allocated: 25
is_frozen:                                   0
database:                                    uk
table:                                       uk_price_paid_local
engine:                                      ReplicatedMergeTree
disk_name:                                   default
path:                                        /var/lib/clickhouse/store/331/331aaffb-bc53-41fc-82f9-3d9819cdc9ac/199501_0_0_0/
hash_of_all_files:                           4ad6f01f77f8a603e0486c908cc7d4db
hash_of_uncompressed_files:                  9c49a76f4785337d0d71ccc66eac5bf7
uncompressed_hash_of_compressed_files:       c3f7e4cdf5019c9901ce30c8b5a87064
delete_ttl_info_min:                         1970-01-01 00:00:00
delete_ttl_info_max:                         1970-01-01 00:00:00
move_ttl_info.expression:                    []
move_ttl_info.min:                           []
move_ttl_info.max:                           []
default_compression_codec:                   LZ4
recompressio⋯.expression:                    []
recompression_ttl_info.min:                  []
recompression_ttl_info.max:                  []
group_by_ttl_info.expression:                []
group_by_ttl_info.min:                       []
group_by_ttl_info.max:                       []
rows_where_t⋯.expression:                    []
rows_where_ttl_info.min:                     []
rows_where_ttl_info.max:                     []
projections:                                 []
visible:                                     1
creation_tid:                                (1,1,'00000000-0000-0000-0000-000000000000')
removal_tid_lock:                            0
removal_tid:                                 (0,0,'00000000-0000-0000-0000-000000000000')
creation_csn:                                0
removal_csn:                                 0
has_lightweight_delete:                      0
last_removal_attempt_time:                   1970-01-01 00:00:00
removal_state:                               Cleanup thread hasn't seen this part yet

1 row in set. Elapsed: 0.005 sec.
```

### 3. Detach part in OLD node

```sql
ALTER TABLE uk.uk_price_paid_local DETACH PART '199501_0_0_0';
```

#### Will become inactive from parts table

`active = 0`

```sql
SELECT *
FROM system.parts
WHERE partition = '199501'

Query id: 10cb75f9-4c8f-4f8a-b8b6-5049837edce7

Row 1:
──────
partition:                                   199501
name:                                        199501_0_0_1
uuid:                                        00000000-0000-0000-0000-000000000000
part_type:                                   Compact
active:                                      0
marks:                                       0
rows:                                        0
bytes_on_disk:                               9
data_compressed_bytes:                       0
data_uncompressed_bytes:                     0
primary_key_size:                            0
marks_bytes:                                 0
secondary_indices_compressed_bytes:          0
secondary_indices_uncompressed_bytes:        0
secondary_indices_marks_bytes:               0
modification_time:                           2025-09-07 03:49:43
remove_time:                                 1970-01-01 00:00:00
refcount:                                    1
min_date:                                    1970-01-01
max_date:                                    1970-01-01
min_time:                                    1970-01-01 00:00:00
max_time:                                    1970-01-01 00:00:00
partition_id:                                199501
min_block_number:                            0
max_block_number:                            0
level:                                       1
data_version:                                0
primary_key_bytes_in_memory:                 0
primary_key_bytes_in_memory_allocated:       0
index_granularity_bytes_in_memory:           0
index_granularity_bytes_in_memory_allocated: 0
is_frozen:                                   0
database:                                    uk
table:                                       uk_price_paid_local
engine:                                      ReplicatedMergeTree
disk_name:                                   default
path:                                        /var/lib/clickhouse/store/1b0/1b0eda11-e251-485c-99a0-a3c9bef80dca/199501_0_0_1/
hash_of_all_files:                           b7a1eafce59d7bec1cdd151ccbe7c88a
hash_of_uncompressed_files:                  b5b0eeeae3bbb45e3479878e967c3fc3
uncompressed_hash_of_compressed_files:       acd1ebd5b8ad44bf3470e54951edd3be
delete_ttl_info_min:                         1970-01-01 00:00:00
delete_ttl_info_max:                         1970-01-01 00:00:00
move_ttl_info.expression:                    []
move_ttl_info.min:                           []
move_ttl_info.max:                           []
default_compression_codec:                   LZ4
recompressio⋯.expression:                    []
recompression_ttl_info.min:                  []
recompression_ttl_info.max:                  []
group_by_ttl_info.expression:                []
group_by_ttl_info.min:                       []
group_by_ttl_info.max:                       []
rows_where_t⋯.expression:                    []
rows_where_ttl_info.min:                     []
rows_where_ttl_info.max:                     []
projections:                                 []
visible:                                     0
creation_tid:                                (1,1,'00000000-0000-0000-0000-000000000000')
removal_tid_lock:                            0
removal_tid:                                 (0,0,'00000000-0000-0000-0000-000000000000')
creation_csn:                                18446744073709551615
removal_csn:                                 0
has_lightweight_delete:                      0
last_removal_attempt_time:                   2025-09-07 03:49:43
removal_state:                               Waiting for covered parts to be removed first
```


#### Will appear in detached parts table 

```sql
SELECT *
FROM system.detached_parts
FORMAT vertical

Query id: 0b601ea0-9ddf-406e-9523-143207355ae6

Row 1:
──────
database:          uk
table:             uk_price_paid_local
partition_id:      199501
name:              199501_0_0_0
bytes_on_disk:     2703
modification_time: 2025-09-07 03:49:43
disk:              default
path:              /var/lib/clickhouse/store/1b0/1b0eda11-e251-485c-99a0-a3c9bef80dca/detached/199501_0_0_0
reason:
min_block_number:  0
max_block_number:  0
level:             0
```

### IN BETWEEN STEP 3 & 4

Data will be duplicated, each row will appear twice in query results.

### 4. Drop detached part in OLD node

Once **CONFIRMED** data integrity, then tell CH to delete the physical files

```sql
SET allow_drop_detached = 1;
ALTER TABLE uk.uk_price_paid_local DROP DETACHED PART '199501_0_0_0';
SET allow_drop_detached = 0;
```

#### Before in file system

```bash
clickhouse@clickhouse-01:~/data/uk/uk_price_paid_local$ ls -l
total 92
drwxr-x--- 2 clickhouse clickhouse 4096 Sep  7 01:51 199502_0_0_0
drwxr-x--- 2 clickhouse clickhouse 4096 Sep  7 01:51 199503_0_0_0
drwxr-x--- 2 clickhouse clickhouse 4096 Sep  7 01:51 199504_0_0_0
drwxr-x--- 2 clickhouse clickhouse 4096 Sep  7 01:51 199505_0_0_0
drwxr-x--- 2 clickhouse clickhouse 4096 Sep  7 01:51 199506_0_0_0
drwxr-x--- 2 clickhouse clickhouse 4096 Sep  7 01:51 199507_0_0_0
drwxr-x--- 2 clickhouse clickhouse 4096 Sep  7 01:51 199508_0_0_0
drwxr-x--- 2 clickhouse clickhouse 4096 Sep  7 01:51 199509_0_0_0
drwxr-x--- 2 clickhouse clickhouse 4096 Sep  7 01:51 199510_0_0_0
drwxr-x--- 2 clickhouse clickhouse 4096 Sep  7 01:51 199511_0_0_0
drwxr-x--- 2 clickhouse clickhouse 4096 Sep  7 01:51 199512_0_0_0
drwxr-x--- 2 clickhouse clickhouse 4096 Sep  7 01:56 199602_0_0_0
drwxr-x--- 2 clickhouse clickhouse 4096 Sep  7 01:56 199603_0_0_0
drwxr-x--- 2 clickhouse clickhouse 4096 Sep  7 01:56 199604_0_0_0
drwxr-x--- 2 clickhouse clickhouse 4096 Sep  7 01:56 199605_0_0_0
drwxr-x--- 2 clickhouse clickhouse 4096 Sep  7 01:56 199606_0_0_0
drwxr-x--- 2 clickhouse clickhouse 4096 Sep  7 01:56 199607_0_0_0
drwxr-x--- 2 clickhouse clickhouse 4096 Sep  7 01:56 199608_0_0_0
drwxr-x--- 2 clickhouse clickhouse 4096 Sep  7 01:56 199609_0_0_0
drwxr-x--- 2 clickhouse clickhouse 4096 Sep  7 01:56 199611_0_0_0
drwxr-x--- 2 clickhouse clickhouse 4096 Sep  7 01:56 199612_0_0_0
drwxr-x--- 3 clickhouse clickhouse 4096 Sep  7 03:49 detached
-rw-r----- 1 clickhouse clickhouse    1 Sep  7 01:49 format_version.txt

clickhouse@clickhouse-01:~/data/uk/uk_price_paid_local/detached$ ls -l
total 4
drwxr-x--- 2 clickhouse clickhouse 4096 Sep  7 03:49 199501_0_0_0
```

#### After in file system

```bash
clickhouse@clickhouse-01:~/data/uk/uk_price_paid_local$ ls -l
total 92
drwxr-x--- 2 clickhouse clickhouse 4096 Sep  7 01:51 199502_0_0_0
drwxr-x--- 2 clickhouse clickhouse 4096 Sep  7 01:51 199503_0_0_0
drwxr-x--- 2 clickhouse clickhouse 4096 Sep  7 01:51 199504_0_0_0
drwxr-x--- 2 clickhouse clickhouse 4096 Sep  7 01:51 199505_0_0_0
drwxr-x--- 2 clickhouse clickhouse 4096 Sep  7 01:51 199506_0_0_0
drwxr-x--- 2 clickhouse clickhouse 4096 Sep  7 01:51 199507_0_0_0
drwxr-x--- 2 clickhouse clickhouse 4096 Sep  7 01:51 199508_0_0_0
drwxr-x--- 2 clickhouse clickhouse 4096 Sep  7 01:51 199509_0_0_0
drwxr-x--- 2 clickhouse clickhouse 4096 Sep  7 01:51 199510_0_0_0
drwxr-x--- 2 clickhouse clickhouse 4096 Sep  7 01:51 199511_0_0_0
drwxr-x--- 2 clickhouse clickhouse 4096 Sep  7 01:51 199512_0_0_0
drwxr-x--- 2 clickhouse clickhouse 4096 Sep  7 01:56 199602_0_0_0
drwxr-x--- 2 clickhouse clickhouse 4096 Sep  7 01:56 199603_0_0_0
drwxr-x--- 2 clickhouse clickhouse 4096 Sep  7 01:56 199604_0_0_0
drwxr-x--- 2 clickhouse clickhouse 4096 Sep  7 01:56 199605_0_0_0
drwxr-x--- 2 clickhouse clickhouse 4096 Sep  7 01:56 199606_0_0_0
drwxr-x--- 2 clickhouse clickhouse 4096 Sep  7 01:56 199607_0_0_0
drwxr-x--- 2 clickhouse clickhouse 4096 Sep  7 01:56 199608_0_0_0
drwxr-x--- 2 clickhouse clickhouse 4096 Sep  7 01:56 199609_0_0_0
drwxr-x--- 2 clickhouse clickhouse 4096 Sep  7 01:56 199611_0_0_0
drwxr-x--- 2 clickhouse clickhouse 4096 Sep  7 01:56 199612_0_0_0
drwxr-x--- 2 clickhouse clickhouse 4096 Sep  7 03:59 detached
-rw-r----- 1 clickhouse clickhouse    1 Sep  7 01:49 format_version.txt

clickhouse@clickhouse-01:~/data/uk/uk_price_paid_local/detached$ ls -l
total 0
```

#### After in detached table

Will disappear, no longer exists

```sql
SELECT *
FROM system.detached_parts
FORMAT vertical

Query id: cd8f78b1-d659-4f94-a452-55eba3b7bd30

Ok.

0 rows in set. Elapsed: 0.009 sec.
```

#### After in parts table

Will disappear, no longer exists

```sql
SELECT *
FROM system.parts
WHERE partition = '199501'

Query id: 164863c0-27a4-4c53-98b1-2cf145146ec9

Ok.

0 rows in set. Elapsed: 0.034 sec.
```


##

