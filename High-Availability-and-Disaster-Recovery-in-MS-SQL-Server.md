
## What is High Availability (HA)?
High Availability ensures a database stays online with little or no downtime. It helps prevent disruptions due to hardware failures, software crashes, or maintenance.

**Example:** If a server crashes, another server takes over automatically.

---

## What is Disaster Recovery (DR)?
Disaster Recovery helps restore a database after a major failure, like a hardware crash, cyberattack, or natural disaster.

**Example:** If a fire destroys a data center, backups from another location restore the system.

---

## High Availability Methods

### 1. **Failover Clustering (WSFC)**
- Uses multiple servers (nodes) sharing the same storage.
- If one server fails, another takes over automatically.

🔹 **Illustration:**  
[Primary Node] → **Failure** → [Secondary Node Takes Over]

### 2. **Always On Availability Groups (AGs)**
- Works across multiple servers.
- Keeps real-time copies of databases on secondary servers.
- Some copies can handle read-only queries.

🔹 **Illustration:**  
[Primary Replica] → Syncs → [Secondary Replica (Read/Failover)]

### 3. **Database Mirroring (Deprecated)**
- Keeps an identical copy of a database on another server.
- Supports automatic failover if a third **witness server** is present.

🔹 **Illustration:**  
[Primary Server] ↔ [Mirror Server]

### 4. **Log Shipping**
- Backups transaction logs from one server and restores them on another.
- Requires manual failover.

🔹 **Illustration:**  
[Primary Server] → Backup Logs → [Secondary Server]

### 5. **Replication**
- Copies data to another database for reporting or backups.
- Types:
  - **Snapshot Replication** (full copy at set intervals)
  - **Transactional Replication** (real-time sync)
  - **Merge Replication** (both sides can update data)

🔹 **Illustration:**  
[Main DB] → Sync → [Replica DB]

---

## Disaster Recovery Strategies

### 1. **Regular Backups**
- **Full Backup:** Saves entire database.
- **Differential Backup:** Saves changes since last full backup.
- **Transaction Log Backup:** Saves all transactions since the last backup.

### 2. **Offsite Backup Storage**
- Saves backups in another location (e.g., cloud or remote server).

### 3. **Failover Testing**
- Regularly test recovery plans to ensure they work.

---

## Choosing the Right HA/DR Solution

| Need                     | Recommended Solution |
|--------------------------|---------------------|
| Automatic Failover       | Always On AGs, Failover Clustering |
| Read-Only Reporting      | Always On AGs, Replication |
| Disaster Recovery        | Log Shipping, Always On AGs |
| Simple Backup & Restore  | Full/Differential/Log Backups |
| Load Balancing           | Replication |

---

## Summary
- **High Availability** prevents downtime with clustering, mirroring, and replication.
- **Disaster Recovery** restores data using backups and log shipping.
- The right solution depends on how fast recovery is needed and available resources.

