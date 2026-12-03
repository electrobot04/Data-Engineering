RAID is a technique that combines multiple hard drives or SSDs into a single system to improve performance, data safety or both. If one drive fails, data can still be recovered from the others.

> **Note:** Different RAID levels offer different combinations of speed, storage capacity and fault tolerance

---

# RAID Works
In RAID (Redundant Array of Independent Disks), data is not stored on just one hard drive but is distributed across multiple disks.

- The data is split into small blocks (like dividing a file into chunks). These blocks are written across multiple drives in parallel.
- **Mirroring (RAID 1):** Exact copy of data is kept on another drive.
- **Parity (RAID 5, RAID 6):** A calculated value (parity block) is stored to allow data recovery in case of failure.
- **Fault tolerence:** If one drive fails, RAID uses the redundant data (mirror or parity) to reconstruct missing data.

> **Note:** This improves performance by allowing multiple drives to read/write data simultaneously

---

# RAID Controller
A RAID controller manages multiple hard drives, making them work together as one system. It helps improve speed and adds data protection by handling drive failures. Think of it as a smart manager that boosts performance and keeps your data safe.

![[Pasted image 20261129175604.png]]

## Types of RAID Controller
There are three types of RAID controller:

### 1. Hardware-Based
Uses a dedicated physical controller to manage hard drives.
- Offers high speed and reliability
- Can work independently from the computer's processor
- Often built into the motherboard or as a separate card
- Think of it as a captain managing the drives smoothly

### 2. Software-Based
Uses the computer's processor and memory to manage RAID.
- No special hardware needed
- Cost-effective, but may reduce overall system performance
- Slower than hardware RAID
- Acts like a helpful assistant, but shares the load with other tasks.

### 3. Firmware-Based (Fake RAID)
Built into the computer's BIOS/firmware and works during boot-up.
- Needs a driver after the OS loads
- Cheaper than hardware RAID, but still uses CPU resources
- Also known as hybrid RAID or fake RAID
- A startup helper that hands over the job to software once the system runs.

---

# Data Redundancy
Data redundancy although taking up extra space, adds to disk reliability. This means,

- That in case of disk failure, if the same data is also backed up onto another disk, we can retrieve the data and go on with the operation.
- On the other hand, if the data is spread across multiple disks without the RAID technique, the loss of a single disk can affect the entire data.

---

# Key Evaluation Points for a RAID System
When evaluating a RAID system, the following critical aspects should be considered:

## 1. Reliability
Refers to the system's ability to tolerate disk faults and prevent data loss.
**Example:**
- RAID 0 offers no fault tolerance; if one disk fails all data is lost.
- RAID 5 can tolerate one disk failure due to parity data.
- RAID 6 can handle two simultaneous disk failures
## 2. Availability
The fraction of time the RAID system is operational and available for use.
**Example:**
- RAID 1 (Mirroring) allows immediate data access even during a single disk failure.
- RAID 5 and 6 may degrade performance during a rebuild, but data remains available

## 3. Performance
Measures how efficiently the RAID system handles data processing tasks. This includes:
- **Response Time:** How quickly the system responds to data requests.
- **Throughput:** The rate at which the system process data (e.g., MB/s or IOPS).

**Key factors:**
- RAID levels affect performance differently:
- RAID 0 offers high throughput but no redundancy.
- RAID 1 improves read performance by serving data from either mirrored disk but may not improve write performance significantly.
- RAID 5/6 introduces overhead for parity calculations, affecting write speeds.
- Workload type (e.g., sequential vs. random read/write operations).

## 4. Capacity
The amount of usable storage available to the user after accounting for redundancy mechanisms. For a set of N disks, each with B blocks, the available capacity depends on the RAID level:
- **RAID 0:** All N×BN×B blocks are usable (no redundancy).
- **RAID 1:** Usable capacity is BB (only one disk's capacity due to mirroring).
- **RAID 5:** Usable capacity is (N−1)×B(N−1)×B (one disk's worth of capacity used for parity).
- **RAID 6:** Usable capacity is (N−2)×B(N−2)×B (two disks’ worth used for parity).

---
# Different RAID Levels
- RAID-0 (Striping)  
- RAID-1 (Mirroring) 
- RAID-2 (Bit-Level Striping with Dedicated Parity)
- RAID-3 (Byte-Level Striping with Dedicated Parity)
- RAID-4 (Block-Level Striping with Dedicated Parity) 
- RAID-5 (Block-Level Striping with Distributed Parity) 
- RAID-6 (Block-Level Striping with two Parity Bits)

## 1. RAID-0 (Striping)
RAID-0 improves system performance by splitting data into smaller "blocks" and spreading them across multiple disks. This process is called "striping." It enhances data access speed by enabling parallel read/write operations but provides no redundancy or fault tolerance.

![[Pasted image 20261129181343.png]]

**Evaluation:**
- **Reliability:** 0, There is no duplication of data. Hence, a block once lost cannot be recovered. 
- **Capacity:** N∗B, The entire space is being used to store data. Since there is no duplication, N disks each having B blocks are fully utilized. 

**Benefits:**
- It is easy to implement.
- It utilizes the storage capacity in a better way.

**Limitations:**
- A single drive loss can result in the complete failure of the system.
- It's not a good choice for a critical system.

## 2. RAID-1 (Mirroring)
RAID-1 enhances reliability by creating an identical copy (mirror) of each data block on separate disks. This ensures that even if one disk fails, the data remains accessible from its duplicate. While this configuration is highly reliable, it requires significant storage overhead.

![[Pasted image 20261129181537.png]]

**Evaluation:** Assume a RAID system with mirroring level 2.
- **Reliability:** 1 to N/21 to N/2, If we are lucky enough and disks 0 and 2 fail, then this can be handled as the blocks of these disks have duplicates on disks 1 and 3. So, in the best case, N/2 disk failures can be handled. 
- **Capacity:** (N*B)/ 2(N*B)/ 2, Only half the space is being used to store data. The other half is just a mirror of the already stored data. 

**Benefits:**
- It covers complete redundancy.
- It can increase data security and speed.

**Limitations:**
- It is highly expensive.
- Storage capacity is less.

## 3. RAID-2 (Bit-Level striping with dedicated parity)
RAID-2 is a specialized RAID level that uses bit-level striping combined with error correction using Hamming Code. In this configuration, data is distributed at the bit level across multiple drives and a dedicated parity drive is used for error detection and correction. While it offers strong fault tolerance, its complexity and cost make it rarely used in practice.

![[Pasted image 20261129184002.png|608]]'

**Benefits:**
- In case of Error Correction, it uses hamming code.
- It Uses one designated drive to store parity.

**Limitations:**
- It has a complex structure and high cost due to extra drive.
- It requires an extra drive for error detection.

## 4. RAID-3 (Byte-Level Striping with Dedicated Parity)
RAID-3 enhances fault tolerance by employing byte-level striping across multiple drives and storing parity information on a dedicated parity drive. The dedicated parity drive allows for the reconstruction of lost data if a single drive fails. This configuration is suitable for workloads requiring high throughput for sequential data but is less efficient for random I/O operations.

