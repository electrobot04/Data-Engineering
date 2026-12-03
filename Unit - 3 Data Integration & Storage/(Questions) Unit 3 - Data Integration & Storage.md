# 1. The storage hierarchy

1. **What is the difference between latency and bandwidth? Name a storage level where bandwidth is good but latency is bad.**

	**Latency vs bandwidth:** Latency is the wait until the first byte arrives; bandwidth is how many bytes per second flow after that. Tape is the classic case: it streams ~400MB/s, but loading and winding to the right spot takes seconds to minutes.  Object storage such as S3 is similar: high total throughput, but 10-100ms before the first byte.

2. **Why are HDDs slow at random reads but fine at sequential reads?**

	**HDD mechanics:** Every random read must move the arm to the right track and wait for the platter to spin round: ~5-10ms, so only ~100-200 random reads per second. Once the head is in place, data streams at ~200MB/s. So HDDs suit large sequential files, not many small random reads.

3. **A report needs 10,000 random lookups on HDDs. Roughly how long does it take, and hot would you speed it up?**

	**Back-of-envelope:** 10,000$\times$~10ms = ~100seconds. Move the hot data to SSD (10,000 $\times$ 0.1ms = ~1ms) or a RAM cache (well under a second), or reorganise the data so it can be read in one sequential pass.

---
# 2. RAID (Redundant Array of Independent Disks)

1. You have 5 disks of 8 TB each. What usable space, and how many disk failures survived, do RAID 0, RAID 5 and RAID 6 give?

	**Capacity:** RAID 0: 5 $\times$ 8 = 40 TB, survives 0 failures. RAID 5: (5 - 1) $\times$ 8 = 32 TB, survives 1. RAID 6: (5 - 2) $\times$ 8 = 24 TB, survives 2. 

2. In RAID 5, D1 = 0110 and D2 = 1011. What is the parity block, and how do you rebuild D1 if its disk dies?

	**XOR.** P = 0110 $\oplus$ 1011 = 1101. To Rebuild D1, XOR everything that survived: D2 $\oplus$ P = 1011 $\oplus$ 1101 = 0110, exactly the lost data.

3. Why is RAID not a backup, and why do databases prefer RAID 10 to RAID 5?

	**Backup and write speed.** RAID copies every change instantly to all disks, so an accidental delete, ransomware or a fire destroys every copy at once; a backup is a separate copy, kept elsewhere and from an earlier point in time. Databases make many small writes: RAID 10 needs 2 disk writes per change, while RAID 5 needs 4 operations (read old data and old parity, write new data and new parity). RAID 10 also rebuilds faster, by simply copying the mirror.

---
# 3. Row-oriented vs Column-oriented storage

1. Explain OLTP and OLAP with one example each, and say which storage layout suits each.

	**OLTP vs OLAP**. OLTP(Online Transaction Processing) means many small reads and writes of whole records, such as a bank transfer or a shop checkout: a row store suits it. OLAP (Online Analytical Processing) means big scans over a few columns of millions of rows, such as revenue per country per month: a column store suits it.

2. A table has 100 columns of equal width. For `SELECT AVG(Price)`, roughly what share of the data does each layout read?

	**Share of data read.** Row store: all of it, because every block holds every column. Column store: about 1/100 (1%), only the price column, and even less after compression.

3. Why does `SELECT * FROM movies WHERE movie_id = 3` need more block reads in a column store than in a row store?

	**Block reads**. In a row store the whole row sits in one block, so about 3 block reads find it (by scan or by index). In a column store the row is spread over one block per column: read the movie_id block to find position 3, then one block for each other column, decompress each, and stitch the row together that is 5 reads for 5 columns.

---
# 4. Apache Parquet

1. List the parts of a Parquet file from largest to smallest, and say what the footer holds.

	**Structure.** File -> row groups (slice of rows) -> column chunks (one column inside a row group) -> pages (the unit that is encoded and compressed). The footer holds the schema, row counts, where every column chunk starts, its encoding and codec, and min/max/null-count statistics.

2. What is the difference between projection pushdown and predicate pushdown? Give one example of each.

	**Two kinds of skipping.** Projection pushdowon skips columns: `SELECT name` reads only the name chunks. Predicate pushdown skips row groups using min/max: `WHERE age > 60` skips a row group whose footer says the maximum age is 55. 

3. Why does a reader start at the end of a Parquet file, and why does that matter on S3?

	**Footer first.** The last 8 bytes give the footer's length plus `PAR1`, so one or two small reads fetch the whole footer. From it the reader knows exactly which byte range it needs. On S3 each request costs ~10-100ms and money, so reading only those ranges saves both time and cost.

---
# 5. Partition pruning

1. Logs are stored as `logs/date=YYYY-MM-DD`. Which of these queries benefits from partition pruning: (a) `WHERE data = '2026-11-28'`, (b) `WHERE status = 500`, (c) `WHERE data >= '2026-11-01' AND status = 500`?

	**Which queries prune**. (a) Yes: one folder is read. (b) No: status is not the partition column, so every folder is opened (min/max statistics may still skip some row groups inside). (c) Yes, for the date part: only November's folders are read, then status is filtered inside them.

2. Why is `user_id` a bad partition column?

	**Too many partitions.** Millions of distinct user IDs create millions of tiny folders and files. Each costs a request to list and open, metadata outweighs the data, and compression has little to work with: the many-tiny-files anti-pattern.

3. What is the difference between partition pruning and row-group skipping?

	**Different levels.** Partition pruning decides from folder names alone, before opening any file, and skips whole folders. Row-group skipping happens inside a Parquet file after its footer is read, using min/max statistics. The two stack: first prune folders, then skip row groups in the files that remain.

---
# 6. Compression: more than just saving space

1. The network delivers 12.5 GB/s, data is compressed to 25% of its size (r = 0.25), and the CPU decompresses 30 GB/s in total. What is the effective throughput, and what is the bottleneck?

	**min(network ÷ r, CPU).** The network side gives 12.5 ÷ 0.25 = 50 GB/s of information, but the CPU manages only 30 GB/s, so min(50, 30) = 30 GB/s. The CPU is the bottleneck, yet this is still 2.4x better than the uncompressed 12.5 GB/s.

2. How can a stronger compressor make a query slower?

	**The CPU becomes the bottleneck.** Stronger codecs such as gzip decompress far more slowly. Once decompression is slower than the network delivers, the CPU limits everything: in the worked example above, gzip on 8 cores gives 3.6 GB/s, worse than the 12.5 GB/s with no compression at all.

3. When is a strong, slow codec still the right choice?

	**When bytes are the expensive part.** On slow links (the internet, between regions), for cold archives that are rarely read, or when you pay per GB stored or transferred. There the saved bytes are worth more than the CPU time.

---
# 7. Instance-optimized compression: general-purpose vs data-aware

1. Encode `A A A A B B C C C C C` with run-length encoding, and `100, 101, 103, 106` with delta encoding.

	**RLE and delta.** RLE: (A,4) (B,2) (C,5). Delta: 100, +1, +2, +3.

2. A `country` column has 50,000,000 rows and 195 distinct values. How many bits per value does dictionary encoding need, and roughly how big is the column?

	**Dictionary.** 195 distinct values need 8 bits (7 bits give only 128 codes; 8 bits give 256). So each row costs 1 byte: 50,000,000 bytes, about 50 MB, plus a tiny 195-entry dictionary. Stored as text, the column would be several times bigger.

3. Why can a data-aware encoding beat LZ4, and what is the risk of a custom, instance-optimized compressor?

	**Knowledge vs fragility.** A data-aware encoding knows each column's type, sort order and repeated values, which a byte-level codec like LZ4 cannot see. The risk: it only fits data shaped like this one instance, so it loses its edge or breaks when the data changes, and the custom code and format must be maintained and versioned.

---
# 8. Data warehouse vs data lake (and the lakehouse)

1. **Why might a 5-person startup with no data engineers pick a warehouse?**

	**Startup -> Warehouse.** A warehouse is fully managed: the vendor handles storage, schema, optimisation, security and backups, so no data engineers are needed. Analysts use plain SQL and BI tools straight away. With little data, pay-per-use pricing and lock-in hardly matters yet.

 2. **Why might a company with petabytes of logs and ML models pick a lake?**
 
	**Petabytes + ML -> Lake**. Cost: Object storage (S3) is far cheaper per TB than warehouse storage, and at petabyte scale the gap is huge. Flexibility: a lake stores any data (logs, JSON, image, audio) in open formats with schema-on-read, so data can be kept before anyone knows how it will be used. ML: Python and Spark read the raw files directly, with no loading into a warehouse.

3. **What turns a lake into a swamp, and how does a table format help?**

	**Lake -> swamp, and the fix:** A swamp forms when files are dumped without metadata or governance: nobody knows which files are current, what the schema is or who owns them. That brings duplicates, half-written files and schemas that drift. A table format (Delta, Iceberg, Hudi) adds a transaction log recording which files make up each table version, the schema and its changes, plus atomic (ACID) commits. Readers see one consistent table, schemas evolve safely and time travel becomes possible.

---
# 9. How not to store data: anti-patterns

1. **Why does gzipping a Parquet file usually make things worse?**

	**Multilayer compression:** Parquet pages are already encoded and compressed, so gzip saves almost nothing. Worse, a reader must decompress the whole file before it can reach the footer, so column pruning and row-group skipping stop working.

2. **A colleague stores money amounts as strings like `1.234,56`. Name three problems.**

	**String for numbers:** No validation, so any text slips in. Sorting and comparisons are wrong (`"10" < "9"`). Every calculation must parse first, and the decimal comma breaks parsers that expect a point. It also takes more space and gives weaker min/max statistics.

3. **2,000,000 sensor readings arrive in S3 as one 1KB JSON file each. What is the problem, and what do you do?**

	**Many tiny files.** Reading 2,000,000 objects at ~20ms each takes about 11 hours one at a time, and S3 charges for every request. Compact them into a few large Parquet files (hundreds of MB each), partitioned by date if queries filter on it.

---
# 9. How not to store data: anti-patterns

1. Why does gzipping a Parquet file usually make things worse?

	**Multi-layer compression.** Parquet pages are already encoded and compressed, so gzip saves almost nothing. Worse, a reader must decompress the whole file before it can reach the footer, so column pruning and row-group skipping stop working.

2. A colleague store money amounts as strings like `"1.234,56"`. Name three problems.

	**Strings for numbers:** No validation, so any text slips in. Sorting and comparisons are (`"10" < "9"`). Every calculation must parse first, and the decimal comma breaks parsers that expect a point. It also takes more space and gives weaker min/max statistics.

3. 2,000,000 sensor readings arrive in S3 as one 1KB JSON file each. What is the problem, and what do you do?

	**Many tiney files:** Reading 2,000,000 objects at ~20ms each takes about 11 hours one at a time, and S3 charges for every request. Compact them into a few large Parquet files (hundreds of MB each), partitioned by date if queries filter on it.

---