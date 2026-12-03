# 0. Unit at glance
The whole unit answers one question: **where and how should we store clean data so that answering question about it is cheap?** Cheap means less time, less money and fewer bytes moved.

---
# 1. The storage hierarchy
**In one line:** the closer storage sits to the CPU, the faster, smaller and more expensive per GB it is. the further away, the slower, bigger and cheaper.

![[Pasted image 20261128215142.png]]
Everything above the dashed line is lost when the power goes off; everything below survives.

| Term                   | Meaning                                                  | Analogy                                     |
| ---------------------- | -------------------------------------------------------- | ------------------------------------------- |
| Latency                | Time until the **first** byte arrives                    | How long one car takes to drive from A to B |
| Bandwidth (Throughput) | Bytes per second **once data is flowing**                | How many cars per hour the motorway carries |
| Volatile               | Data is lost when power goes off (registers, cache, RAM) | Writing on a whiteboard                     |
| Persisitent            | Data survives power off (SSD, HDD, tape, object storage) | Writing in a notebook                       |

|   |   |   |   |
|---|---|---|---|
|Level|Latency per access|Bandwidth|Price per GB, 2026 (approx.)|
|CPU registers and L1 cache|~1 ns|fastest|not sold separately|
|L2 / L3 cache|~4–40 ns|very high|not sold separately|
|RAM (DRAM)|~100 ns|~50–100 GB/s|~$15–20 (retail DDR5)|
|NVMe SSD|~10–100 µs|~7 GB/s (PCIe 4)|~$0.06–0.20|
|HDD (spinning disk)|~5–10 ms per random read|~200 MB/s sequential|~$0.02|
|Object storage (Amazon S3)|~10–100 ms to first byte|grows with parallel requests|$0.023 per GB **per month**|
|Tape (LTO-9)|seconds to minutes (load and wind)|~400 MB/s once streaming|~$0.0055 (media only)|

## Random vs sequential access
An HDD has a physical arm that must move to the right track and wait for the platter to spin. So it manages only ~$100-200$ random reads per second, but strams ~$200$MB/s when reading one long run of data. **HDDs hate random access; SSDs mind much less**. This is why big-data formats write large sequential files.

## Real-world example: the reality check from the unit overview
A web shop wants product pages answered in under $10\text{ms}$. The catalog is on HDDs only.
1. One random HDD read already costs ~$5-10\text{ms}$.
2. A page needs ~$5$ lookups (product, price,stock,reviews,images), so ~$25-50\text{ms}$.
3. Verdict: impossible with HDDs alone.
4. Fix: keep the hot products in a RAM cache (for example Redis). A RAM lookup plus a network hop inside the data centre is well under $1\text{ms}$.

---
# 2. RAID (Redundant Array of Independent Disks)
**In one line:** RAID joins several disks into one logical disk to get more speed, more safety, or both. If one disk dies, the data can be rebuilt from the others.

Why bother? Every disk fails eventually, and one disk alone is limited in speed. RAID fixes both with only three building blocks.

## The three building blocks
| Technique | What it does                                                                              | Gives you                        | Costs you                                 |
| --------- | ----------------------------------------------------------------------------------------- | -------------------------------- | ----------------------------------------- |
| Striping  | Cuts data into blocks and spreads them across disks, so all disks work in parallel        | Speed                            | No safety on its own                      |
| Mirroring | Writes an identical copy of every block to a second disk                                  | Safety, faster reads             | half the capacity                         |
| Parity    | Stores one extra XOR block per stripe, from which any one missing block can be recomputed | Safety for the price of one disk | Slower writes (parity must be recomputed) |

A **stripe** is one row of blocks across the disks (for example blocks 0,1,2,3).

![[Pasted image 20261128221434.png]]

## Parity is just XOR: worked example
XOR rule: same bits give 0, different bits give 1 ($0\oplus 0=0, 1\oplus 1=0,0\oplus 1=1,1\oplus 0=1$). An even number of 1s gives parity 0, an odd number gives 1.

| Disk                                     | Bits                              |
| ---------------------------------------- | --------------------------------- |
| Disk 1                                   | 1010                              |
| Disk 2                                   | 0110                              |
| Disk 3                                   | 0011                              |
| Parity $= D_{1}\oplus D_{2}\oplus D_{3}$ | $1010\oplus 0110\oplus 0011=1111$ |

Now Disk 2 dies. Rebuild it by XOR-ing everything that survived: $D_{1}\oplus D_{3}\oplus P=1010\oplus 0011\oplus 1111=1001\oplus 1111=0110$. That is exactly the lost data. One parity block can rebuild **one** missing block per stripe, which is why RAID 5 survives one failure and RAID 6 (two parity blocks) survives two.

## Four questions to judge any RAID setup
1. **Reliability:** how many disk failures does it survive?
2. **Availability:** does it keep serving data while a disk dead or rebuilding? (RAID 1 does; RAID 5/6 serve data but slow down during rebuild.)
3. **Performance:** throughput and response time; parity slows writes.
4. **Capacity:** how much space is left after redundancy?

## Real-world examples
- A home NAS with 4 disks usually runs RAID 5: three disks of space, survives one failure.
- A database server usually runs RAID 10, because it has many small random writes.
- An archive with twelve 20TB disks should run RAID 6. Rebuilding one 20TB disk at ~$200\text{MB/s}$ takes ~$28\text{hours}$, and a second disk can fail in that window.

**RAID is not a backup.** Deleting a file, ransomware or a fire hits every disk at once RAID only protects against a disk dying, so you still need separate backups.

**Remember:** $\text{striping} = \text{speed}$, $\text{mirroring} = \text{copy}$, $\text{parity} = \text{XOR}$ rebuild. Capacity $N\times B$,$N\times B/2$,$(N-1)\times B$,$(N-2)\times B$.

---
# 3. Row-oriented vs column-oriented storage
**In one line:** a row store keeps each record's values together; a column store keeps each column's values together. Rows win at "fetch or change one whole record"; columns win at "scan a few columns over millions of records".

A disk (or a file) is one long line of bytes, so a table must be flattened into some order. Take this small customer table:

| id  | name | country | age | spend_eur |
| --- | ---- | ------- | --- | --------- |
| 1   | Anna | DE      | 34  | 120       |
| 2   | Ben  | FR      | 27  | 80        |
| 3   | Chen | DE      | 45  | 200       |
| 4   | Dana | US      | 31  | 50        |
- **Row layout:** `1,Anna,DE,34,120 | 2,Ben,FR,27,80 | 3,Chen,DE,45,200 | 4,Dana,US,31,50`
- **Column layout:** `1,2,3,4 | Anna,Ben,Chen,Dana | DE,FR,DE,US | 34,27,45,31 | 120,80,200,50`

![[Pasted image 20261128230654.png]]
Same 20 values, two orders: the blue age values are scattered in the row layout but sit together in the column layout.

## Three queries, two layouts
| Task                                   | Row store                                           | Column store                                                             | Winner |
| -------------------------------------- | --------------------------------------------------- | ------------------------------------------------------------------------ | ------ |
| `SELECT AVG(age) FROM customers`       | Must read every column of every row to pick out age | Reads only the age column: 1/5 of the bytes here, 1/100 with 100 columns | Column |
| `SELECT * FROM customers WHERE id = 3` | Jumps to one place and reads one contiguous record  | Visits 5 separate places and stitches the row back together              | Row    |
| Insert one new customer                | Appends one record at the end                       | Appends to 5 separate column runs                                        | Row    |
## Counting block reads: the movie example
**The rule:** count **block reads**, not values. A disk, SSD or S3 never hands you single value. It hands you a whole **block** (also called a page): typically 4-8 KB on disk, much bigger in Parquet.

**Why you cannot read just part of a block ("The data is protected in each block"):**
- The hardware and the operating system only read whole blocks.
- Each block carries a header and a checksum to detect corruption, so it is checked as a whole.
- In a column store each block is also **compressed and encoded** (section 7). To get value number 3 you must decompress the whole block first.

So one value costs as much as a whole block, and a block reads is very expensive compared with the work done inside it.

That is why database measure the cost of query in block reads: they dominate everything else.

![[Pasted image 20261128230540.png]]
Same table, same two queries: the lookup reads 3 blocks in the row store but 5 in the column store, and the sum reads 5 blocks in the row store but only 1 in the column store.

---
# 4. Apache Parquet
**In one line:** Parquet is an open, binary, column-oriented file format. It cuts a table into row groups, stores each column separately inside each group, and ends with a footer of metadata that lets a reader skip everything it does not need.

## Why not just CSV?
|                             | CSV                                      | Parquet                                             |
| --------------------------- | ---------------------------------------- | --------------------------------------------------- |
| Encoding                    | Text                                     | Binary                                              |
| Types                       | None: "34" is text until someone guesses | Stored in the file: int32, string, date, decimal... |
| Layout                      | Row by Row                               | Column by Column inside row groups                  |
| Read one column             | Must parse every line                    | Reads only that column's bytes                      |
| Compression                 | Whole-file gzip at best                  | Per column: smart encoding, then a codec            |
| Skip irrelevant rows        | Impossible                               | Min/Max statistics per row group                    |
| Nested data (list, structs) | No                                       | Yes                                                 |
![[Pasted image 20261128235240.png]]

Read the steps 1 to 4 from the bottom up: a reader starts at the end of the file, and the footer tells it which row groups and column chunks it can ignore.

## The parts, from big to small
1. **File:** starts and ends with the 4 "magic" bytes `PAR1`, so a reader can recognise it.
2. **Row group:** a horizontal slice of the table, for example rows 1 to 1,000,000. The Parquet docs recommend large row groups of 512MB to 1GB.
3. **Column chunk:** inside a row group, all values of one column, stored together.
4. **Page:** a column chunk is split into pages, the unit that gets encoded and compressed. A dictionary page (if used) comes first, then data pages.
5. **Footer:** the file's metadata: the schema, row counts, where every column chunk starts, which encoding and codec it uses, and **statistics (min, max, null counts)**.

## How a reader uses the footer
1. Read the last 8 bytes: footer length + `PAR1`.
2. Read the footer.
3. **Projection pushdown:** keep only the columns the query names.
4. **Predicate pushdown:** skip row groups whose min/max cannot match. Query `WHERE age > 60` and a row group says `age max = 55`? 
5. Read the remaining column chunks, then decompress and decode their pages.

## Encoding, then compression
Parquet first applies a **data-aware encoding** per column (dictionary, run-length, delta, bit-packing), then a **general-purpose codec** on each page (Snappy, Gzip, Zstd, LZ4, Brotli). Section 7 explains both.

## Try it in Python
```python
import pandas as pd
import pyarrow.parquet as pq

df = pd.read_csv("cusomers.csv")
df.to_parquet("customers.parquet", compression="zstd")    # CSV -> Parquet

ages = pd.read_parquet("customers.parquet", columns=["age"]) # one column only
old = pd.read_parquet("cusomers.parquet", filters=[("age", ">", 60)]) # uses min/max

print(pq.ParquetFile("customers.parquet").metadata)  # rows, row groups, schema
```

## What Parquet does not solve
Parquet describes **one file**. It cannot say which of 10,000 files form the current table, stop two writers from clashing, or record how the schema changed over time. Table formats such as Delta Lake and Apache Iceberg add that layer (section 8).

## Real-world example
Spark, DuckDB, pandas, Snowflake, BiqQuery and Amazon Athena all read Parquet. Athena bills by bytes scanned, so converting CSV logs to Parquet and selecting only needed columns cuts both the query time and the bill.

---
# 5. Partition pruning
**In one line:** the fastest way of processing data is not processing data. Store data in folders named after a column you often filter on, so a query can skip whole folders without opening them.

## The problem from the slides
A table holds every person on Earth, about 8 billion rows. We only want young people:
```SQL
SELECT * FROM data WHERE birght_year >= 2010;
```
Reading all 8 billion rows to keep a minority of them is wasteful. How can we avoid touching the rest?

## The fix: one folder per birth year (Hive-style partitioning)
```
people/
  birth_year=1925/part-0.parquet    skipped
  ...
  birth_year=2009/part-0.parquet    skipped
  birth_year=2010/part-0.parquet    READ
  ...
  birth_year=2026/part-0.parquet    READ
```

The query engine lists the folders, compares each folder's value with the filter, and opens only `birth_year=2010` to `birth_year=2026`. Every other folder is **pruned:** never opened, never downloaded.

![[Pasted image 20261129005202.png]]

Folders are not all the same size: few people born in 1915 are alive today, so the 17 recent folders hold a bigger share of the rows than 17 out of 117 suggests.

## Four ways to skip data (they stack)
| Technique                                 | What gets skipped                             | Decide from       | Example                                            |
| ----------------------------------------- | --------------------------------------------- | ----------------- | -------------------------------------------------- |
| Partition pruning                         | Whole folders and files                       | The folder name   | `birth_year = 1985/` is never opened               |
| Row-group skipping (min/max, "zone maps") | Row groups inside a Parquet file              | Footer statistics | Row group has `max(birth_year) = 2004`, so skip it |
| Column pruning (projection)               | Columns                                       | The `SELECT` list | Read only `name` and `birth_year`                  |
| Bloom filter (section 10)                 | Files or row groups for an exact-match lookup | A small bit array | `WHERE user_id = 'u-123'`                          |

## Choosing a good partition column
- **Good:** a column that most queries filter on, with a modest number of values and roughly even sizes: data, month, year, country, region.
- **Bad:** a column with millions of distinct values, such as `user_id` or a timestamp to the second. You get millions of tiny folders and files (an anti-pattern, section 9)
- **Bad:** a skewed column, where one value holds $90\%$ of the rows; that one folder does all the work.
- Pruning helps only when the query filters on the partition column. `WHERE name = 'Anna'` still reads everything.

## Real world example:
Web-server logs are stored as `logs/date=2026-11-28/...`. A query for "yesterday's errors" read 1 folder out of about 1,095 for three years of logs. In Spark, Athena or BigQuery this is the single biggest speed and cost win, before any other tuning.

**Remember:** Partition by what you filter on; keep partitions few and large; then min/max statistics and column pruning skip even more.

---
# 6. Compression: more than just saving space
**In one line:** compressed data means fewer bytes cross the slow link, so more real information arrives per second. But only while the CPU can decompress fast enough; after that, the CPU is the new bottleneck.

## The story from the slides
1. The data sits in Amazon S3. A compute node reads it over a network link limited to about **100Gb/s (=12.5GB/s)**.
2. Compress the data to 50% of its size: every byte on the wire now carries two bytes of information, so **2x information throughput**.
3. Catch: that assumes compression is **free**.
4. Decompression runs on the receiving CPU, and the CPU may now be the limit.

![[Pasted image 20261129113147.png]]

Data moves left to right, and the slowest box sets the speed of the whole pipeline.

## The formula
let r = compressed size ÷ original size (r = 0.5 means half size).
$$
\text{effective throughput}=\text{min}
\begin{pmatrix}
\dfrac{\text{network bandwidth}}{r},\text{decompression speed}
\end{pmatrix}
$$
whichever side is smaller wins, just like a pipe is only as wide as its narrowest point.

**Why min, not max:** every byte passes through both steps in a chain (network $\to$ CPU decompresses $\to$ you), so the pipeline can only go as fast as its slower step. Example: the network can deliver $25\text{GB/s}$ of information, but the CPU decompresses only $10\text{GB/s}$, so you get $min(25,10) = 10\text{GB/s}$. the extra $15\text{GB/s}$ just waits in a queue.

## Real-world examples
- Spark writes Parquet with Snappy by default: fast to decompress on big clusters.
- Websites send text with gzip or Brotil, because a home internet connection is far slower than the phone's CPU.
- Kafka producers often compress message batches with LZ4 or Zstd to save network bandwidth between data centres.

---
# 7. Instance-optimized compression: general-purpose vs data-aware
**In one line:** general-purpose codecs work on any bytes but know nothing about the data. Data-aware encoding exploit the structure of one column or dataset and beat them by a lot.

|                 | General-purpose                                                                  | Data-aware                                                                           |
| --------------- | -------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------ |
| Examples        | gzip, LZ4, Snappy, Brotli, Zstd                                                  | Run-length (RLE), dictionary, delta, bit-packing; Also JPEG (images) and MP3 (audio) |
| Knows the data? | No: sees only a stream of bytes                                                  | Yes: types, order, repeats, value ranges                                             |
| Core trick      | Replace a repeated byte sequence with a pointer back to where it appeared before | Use one property of the data (runs, few distinct values, small steps)                |
| Works on        | Anything                                                                         | Only data with that property                                                         |
| Lossless        | Yes                                                                              | RLE, dictionary, delta: yes. JPEG, MP3: no (lossy)                                   |
## Run-length encoding (RLE)
Store each value once, plus how many times it repeats in a row.
- Sorted `country` column: `DE DE DE DE FR FR US US US US US`
- RLE: `(DE,4) (FR,2) (US,5)` : 11 values becomes 3 pairs.
- **Works when** there are long runs: sorted columns, status flags, booleans.
- **Fails when** values change every row: `A B A B` becomes `(A,1) (B,1) (A,1) (B,1)`, which is bigger than before.

## Dictionary encoding
Replace each distinct value with a small number, and store the lookup table (dictionary) once.
- A `city` column has 1,000,000 rows but only 3 distinct cities.
- Dictionary: `0 = Berlin, 1 = Nuremberg, 2 = Munich`. Column: `0, 2, 0, 1, , 0, ...`
- Three codes fit in 2 bits. About 8 bytes of text per row (~8 MB) shrinks to 2 bits per row (~250 KB): **about 32x smaller**.
- **Works when** there are few distinct values (low cardinality). **Fails** on unique values such as IDs or e-mail addresses.
- Parquet tries dictionary encoding first and falls back to plain values if the dictionary grows too big. Dictionary codes can then be RLE-encoded too.

## Delta encoding
Store the first value then only the difference to the previous one.
- Timestamps in second: `1764331200, 1764331201, 1764331203, 1764331204`.
- Delta: `1764331200, +1, +2, +1`. Each difference fits in 2 bits instead of 32 or 64.
- **Works when** values are sorted or change slowly: timestamp, sequential IDs, sensor readings. **Fails** on random order.

## Bit-packing
If every value lies between 0 and 127, store 7 bits per value instead of 32. Ages, percentage and small codes are typical.

## JPEG and MP3: data-aware and lossy
They know what human eyes and ears cannot notice and throw it away. Brilliant for media, never acceptable for business data: you cannot round off a bank balance.

## Pick the encoding
| Column                | Pattern                  | Best encoding                           |
| --------------------- | ------------------------ | --------------------------------------- |
| `order_date,` sorted  | Increasing, many repeats | RLE or delta                            |
| `country`             | ~200 distinct values     | Dictionary (+ RLE)                      |
| `is_active`           | Runs of true/false       | RLE, bit-packing                        |
| `user_id,` sequential | increases in small steps | Delta + bit-packing                     |
| `email`               | Every value unique       | General-purpose only (for example Zstd) |

## Task: beat LZ4 with a "synthesized" algorithm
The exercise asks to use ChatGPT build a compression algorithm tailored to one given dataset, then compare it with LZ4. A sound approach:

1. **Profile the data:** type per column, sorted or not, number of distinct values, value range.
2. **Pick an encoding per column** using the table above
3. **Store column by column**, so similar values sit next to each other.
4. Optionally run a general-purpose codec on top (exactly what Parquet does).
5. **Measure** compression ratio and speed against LZ4, and check the round trip: `decompress(compress(x)) == x`.

**Remember:** general-purpose = works on anything, knows nothing. Data-aware = RLE (runs), dictionary (few distinct values), delta (sorted or slowly chaning). Best results: encoding first codec second.

---
## 8. Data warehouse vs data lake (and the lakehouse)
**In one line:** a data warehouse takes your data inside and manages everything for you. A data lake keeps open files (such as Parquet) in cheap object storage and lets any engine query them, but you manage it. A lakehouse adds a table format on top of the lake to get warehouse-like guarantees.

**Analogy:** A warehouse is a supermarket: everything is cleaned, labelled and on the right shelf, but you only get what they stock, through their checkout. A lake is a real lake: water flows in raw from many streams and you can fish for anything, but with no upkeep it becomes a swamp.

![[Pasted image 20261129125011.png]]

Read each column top to bottom: queries go through the metadata layer to reach the stored files. The lake's dashed middle box is the gap that table formats fill.

|                                    | Data warehouse                                            | Data lake                                                                  |
| ---------------------------------- | --------------------------------------------------------- | -------------------------------------------------------------------------- |
| Philosophy                         | Put everything into the warehouse; it manages everything  | Keep open files anywhere; bring any engine                                 |
| What is stored                     | Structured, cleaned tables                                | Anything: CSV, JSON, Parquet, logs, images                                 |
| Schema                             | **Schema-on-write:** data must fit the schema when loaded | **Schema-on-read:** structure is applied when you query                    |
| Storage                            | Managed by the vendor in its own internal format          | Object storage (S3, Azure Data Lake, Google Cloud Storage) in open formats |
| Compute                            | Built-in SQL engine                                       | Separate engines: Spark, Trino, Athena, DuckDB                             |
| Transactions and concurrent writes | Yes (ACID)                                                | Not by default: two writers can clash                                      |
| Metadata, permisions               | Built in                                                  | You add them (a catalog such as AWS Glue or Hive Metastore)                |
| Cost                               | Higher per TB; you pay for convenience                    | Cheap storage; you pay in engineering effort                               |
| Lock-in                            | High                                                      | Low                                                                        |
| Main risk                          | Expensive; awkward for ML and unstructured data           | "Data swamp": nobody knows which files are current or correct              |
| Typical users                      | BI analysts, dashbourds                                   | Data scientists, ML and data engineers                                     |
| Examples                           | Snowflake, Google BigQuery, Amazon Redshift               | S3 + Parquet + Spark or Athena; Hadoop HDFS                                |
## The three questions Parquet leaves open
The unit overview asks: how do you store metadata, ensure concurrent access, and version the schema? Plain files cannot. **Table formats** can, and a lake plus a table format is called a **lakehouse**.

| Question                                 | Problem in a plain lake                                             | How a table format solves it                                          |
| ---------------------------------------- | ------------------------------------------------------------------- | --------------------------------------------------------------------- |
| Metadata: which files make up the table? | Listing 100,000 files in S3 is slow, and half-written files show up | A log or manifest lists exactly the files of each table version       |
| Concurrent access                        | Two jobs write at once; readers see half-finished data              | ACID transactions: a write becomes visible all at once, or not at all |
| Schema versioning                        | A column is added; old files lack it; types drift                   | The schema is stored and versioned with rules for safe changes        |
| Bonus                                    | None                                                                | **Time travel:** query the table as it was last tuesday               |

---
# 9. How not to store data: anti-patterns
**In one line:** most storage disasters come from "creative optimising" without understanding the mechanics. Each anti-pattern below makes data slower, bigger, more fragile or all three.

| Anti-pattern                                  | Bad example                                                                   | Why it hurts                                                                                                                                                       | Do instead                                                                                       |
| --------------------------------------------- | ----------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ |
| Recursive zip archives                        | `logs.zip` holds `day1.zip`, which holds `hour1.zip`                          | To read one file you must unpack every layer; no tool can jump straight to it or split the work                                                                    | One level of archiving at most; better, columnar files with built-in compression                 |
| Many tiny files, especially on remote storage | 1,000,000 JSON files of 5 KB each in S3                                       | Every file costs a network request (~10–100 ms) and a fee; listing is slow; metadata outweighs data                                                                | Compact into a few large files (hundreds of MB each)                                             |
| Custom CSV formats                            | Semicolons, decimal commas (`1.234,56`), comment lines, dates like `28.11.26` | Every reader needs custom code; a comma inside a field silently shifts columns; no types                                                                           | Standard CSV at the very least; better, Parquet with a schema                                    |
| Multi-layer compression                       | Applying gzip three times; gzipping a Parquet file                            | Compressed data looks random, so later passes gain almost nothing but cost CPU on every read; the outer layer hides the footer, so no column or row-group skipping | Compress once, at the right layer                                                                |
| Data in the file name or path                 | `sales_berlin_2026-11-28_FINAL_v2.csv`                                        | The facts vanish when files are renamed, moved or merged; parsing names is fragile                                                                                 | Store the values as columns inside the data                                                      |
| Storing everything as strings                 | `"34"`, `"true"`, `"2026-11-28"`, `"120.50"`                                  | Bigger on disk; no validation; wrong sorting (`"10" < "9"`); every calculation must parse first; weaker min/max statistics                                         | Real types: integer, decimal, boolean, date, timestamp                                           |
| Custom file format without versioning         | Your own binary layout with no version number                                 | Change the layout next year and old files are silently misread                                                                                                     | Use a standard format; if you must invent one, start each file with a magic number and a version |
**Partitioned folders are the approved exception** to "data in the path": `birth_year=2010/` follows a standard convention that every engine understands (section 5).

---




