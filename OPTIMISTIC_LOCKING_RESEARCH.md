# Optimistic Locking Research: Multi-Step Read-Calculate-Write Pattern

## Overview

This document explores various approaches to implementing optimistic locking in Java for a multi-step process:
1. **Read** data from table
2. **Calculate** or process the data
3. **Write** back to table with concurrency protection

**Goal:** Ensure we're updating the latest version of the data, detecting if another process modified it between our read and write.

---

## Approach 1: Version Column (Most Common)

### Concept
Add a `version` column (integer or long) that increments with each update. The UPDATE statement includes the version in the WHERE clause.

### SQLite Implementation

```java
// Data model
public class InflationData {
    private Long id;
    private int year;
    private BigDecimal rate;
    private long version;  // Optimistic lock version

    // getters/setters
}

// Repository implementation
public class InflationDataRepository {
    private final Connection connection;

    // Read operation
    public InflationData findById(Long id) throws SQLException {
        String sql = "SELECT id, year, rate, version FROM inflation_data WHERE id = ?";
        try (PreparedStatement stmt = connection.prepareStatement(sql)) {
            stmt.setLong(1, id);
            ResultSet rs = stmt.executeQuery();
            if (rs.next()) {
                InflationData data = new InflationData();
                data.setId(rs.getLong("id"));
                data.setYear(rs.getInt("year"));
                data.setRate(rs.getBigDecimal("rate"));
                data.setVersion(rs.getLong("version"));
                return data;
            }
            return null;
        }
    }

    // Write operation with optimistic lock check
    public boolean update(InflationData data) throws SQLException {
        String sql = """
            UPDATE inflation_data
            SET year = ?, rate = ?, version = version + 1
            WHERE id = ? AND version = ?
            """;

        try (PreparedStatement stmt = connection.prepareStatement(sql)) {
            stmt.setInt(1, data.getYear());
            stmt.setBigDecimal(2, data.getRate());
            stmt.setLong(3, data.getId());
            stmt.setLong(4, data.getVersion());

            int rowsAffected = stmt.executeUpdate();
            return rowsAffected == 1;  // False if version mismatch (concurrent update)
        }
    }
}

// Service layer usage
public class InflationService {
    private final InflationDataRepository repository;
    private static final int MAX_RETRIES = 3;

    public void updateWithCalculation(Long id, Function<InflationData, BigDecimal> calculator)
            throws OptimisticLockException {

        for (int attempt = 0; attempt < MAX_RETRIES; attempt++) {
            // Step 1: Read current data
            InflationData data = repository.findById(id);
            if (data == null) {
                throw new IllegalArgumentException("Data not found");
            }

            // Step 2: Perform calculation
            BigDecimal newRate = calculator.apply(data);
            data.setRate(newRate);

            // Step 3: Attempt write with optimistic lock
            boolean updated = repository.update(data);

            if (updated) {
                return;  // Success!
            }

            // Version mismatch - another process updated the data
            // Retry the operation
            if (attempt < MAX_RETRIES - 1) {
                try {
                    Thread.sleep(50 * (attempt + 1));  // Exponential backoff
                } catch (InterruptedException e) {
                    Thread.currentThread().interrupt();
                    throw new OptimisticLockException("Interrupted during retry", e);
                }
            }
        }

        throw new OptimisticLockException("Failed to update after " + MAX_RETRIES + " attempts");
    }
}

// Custom exception
public class OptimisticLockException extends Exception {
    public OptimisticLockException(String message) {
        super(message);
    }

    public OptimisticLockException(String message, Throwable cause) {
        super(message, cause);
    }
}
```

### PostgreSQL Implementation

PostgreSQL implementation is identical to SQLite for the version column approach. The key difference is in transaction isolation levels:

```java
public class PostgresInflationRepository {
    private final DataSource dataSource;

    public void updateWithCalculation(Long id, Function<InflationData, BigDecimal> calculator)
            throws SQLException, OptimisticLockException {

        try (Connection conn = dataSource.getConnection()) {
            // Set transaction isolation level
            conn.setTransactionIsolation(Connection.TRANSACTION_READ_COMMITTED);
            conn.setAutoCommit(false);

            try {
                // Step 1: Read
                InflationData data = findByIdForUpdate(conn, id);

                // Step 2: Calculate
                BigDecimal newRate = calculator.apply(data);
                data.setRate(newRate);

                // Step 3: Write with version check
                boolean updated = update(conn, data);

                if (!updated) {
                    conn.rollback();
                    throw new OptimisticLockException("Concurrent modification detected");
                }

                conn.commit();

            } catch (Exception e) {
                conn.rollback();
                throw e;
            }
        }
    }

    private InflationData findByIdForUpdate(Connection conn, Long id) throws SQLException {
        // Same as SQLite version
        String sql = "SELECT id, year, rate, version FROM inflation_data WHERE id = ?";
        // ... implementation
    }

    private boolean update(Connection conn, InflationData data) throws SQLException {
        // Same as SQLite version
        String sql = """
            UPDATE inflation_data
            SET year = ?, rate = ?, version = version + 1
            WHERE id = ? AND version = ?
            """;
        // ... implementation
    }
}
```

**Pros:**
- Simple and intuitive
- Works identically on SQLite and PostgreSQL
- Standard pattern supported by ORMs (JPA `@Version`)
- Low overhead

**Cons:**
- Requires schema change (adding version column)
- Version counter can overflow (use BIGINT)

---

## Approach 2: Timestamp-Based Locking

### Concept
Similar to version column, but uses a `last_modified` timestamp. Check that timestamp hasn't changed during update.

### Implementation

```java
public class InflationData {
    private Long id;
    private int year;
    private BigDecimal rate;
    private Instant lastModified;  // Timestamp for optimistic locking
}

// Repository
public class TimestampBasedRepository {

    public InflationData findById(Long id) throws SQLException {
        String sql = "SELECT id, year, rate, last_modified FROM inflation_data WHERE id = ?";
        // ... similar to version approach
    }

    public boolean update(InflationData data) throws SQLException {
        Instant now = Instant.now();

        String sql = """
            UPDATE inflation_data
            SET year = ?, rate = ?, last_modified = ?
            WHERE id = ? AND last_modified = ?
            """;

        try (PreparedStatement stmt = connection.prepareStatement(sql)) {
            stmt.setInt(1, data.getYear());
            stmt.setBigDecimal(2, data.getRate());
            stmt.setTimestamp(3, Timestamp.from(now));
            stmt.setLong(4, data.getId());
            stmt.setTimestamp(5, Timestamp.from(data.getLastModified()));

            int rowsAffected = stmt.executeUpdate();
            if (rowsAffected == 1) {
                data.setLastModified(now);  // Update in-memory object
                return true;
            }
            return false;
        }
    }
}
```

### PostgreSQL Enhancement with Trigger

```sql
-- Automatically update timestamp on any modification
CREATE OR REPLACE FUNCTION update_last_modified()
RETURNS TRIGGER AS $$
BEGIN
    NEW.last_modified = NOW();
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER inflation_data_update_timestamp
    BEFORE UPDATE ON inflation_data
    FOR EACH ROW
    EXECUTE FUNCTION update_last_modified();
```

**Pros:**
- Provides audit trail (when was record last modified)
- Human-readable version identifier
- Useful for caching strategies

**Cons:**
- Clock synchronization issues in distributed systems
- Precision can be problematic (microsecond vs millisecond)
- SQLite datetime handling requires careful formatting

---

## Approach 3: CAS (Compare-And-Swap) with Row Hash

### Concept
Calculate a hash/checksum of the entire row. On update, verify the hash matches before writing. Detects ANY change to the row.

### Implementation

```java
public class InflationData {
    private Long id;
    private int year;
    private BigDecimal rate;
    private String rowHash;  // MD5/SHA-256 of row content

    // Calculate hash of row content
    public String calculateHash() {
        try {
            MessageDigest md = MessageDigest.getInstance("SHA-256");
            String content = String.format("%d:%s", year, rate.toPlainString());
            byte[] hash = md.digest(content.getBytes(StandardCharsets.UTF_8));
            return Base64.getEncoder().encodeToString(hash);
        } catch (NoSuchAlgorithmException e) {
            throw new RuntimeException("SHA-256 not available", e);
        }
    }
}

public class HashBasedRepository {

    public InflationData findById(Long id) throws SQLException {
        String sql = "SELECT id, year, rate FROM inflation_data WHERE id = ?";
        try (PreparedStatement stmt = connection.prepareStatement(sql)) {
            stmt.setLong(1, id);
            ResultSet rs = stmt.executeQuery();
            if (rs.next()) {
                InflationData data = new InflationData();
                data.setId(rs.getLong("id"));
                data.setYear(rs.getInt("year"));
                data.setRate(rs.getBigDecimal("rate"));
                data.setRowHash(data.calculateHash());  // Compute hash on read
                return data;
            }
            return null;
        }
    }

    public boolean update(InflationData data) throws SQLException {
        String expectedHash = data.getRowHash();  // Hash from when we read
        String newHash = data.calculateHash();    // Hash of new values

        String sql = """
            UPDATE inflation_data
            SET year = ?, rate = ?
            WHERE id = ?
            """;

        try (PreparedStatement stmt = connection.prepareStatement(sql)) {
            // First, verify current state matches expected hash
            InflationData current = findById(data.getId());
            if (current == null) {
                return false;
            }

            if (!current.getRowHash().equals(expectedHash)) {
                return false;  // Data changed, optimistic lock failure
            }

            // Hashes match, proceed with update
            stmt.setInt(1, data.getYear());
            stmt.setBigDecimal(2, data.getRate());
            stmt.setLong(3, data.getId());

            return stmt.executeUpdate() == 1;
        }
    }
}
```

### PostgreSQL with Stored Hash Column

```sql
-- Store hash in database for better performance
ALTER TABLE inflation_data ADD COLUMN row_hash VARCHAR(64);

-- Update hash automatically with trigger
CREATE OR REPLACE FUNCTION update_row_hash()
RETURNS TRIGGER AS $$
BEGIN
    NEW.row_hash = encode(
        digest(NEW.year::text || ':' || NEW.rate::text, 'sha256'),
        'base64'
    );
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER inflation_data_update_hash
    BEFORE INSERT OR UPDATE ON inflation_data
    FOR EACH ROW
    EXECUTE FUNCTION update_row_hash();
```

```java
// With stored hash column
public boolean update(InflationData data) throws SQLException {
    String sql = """
        UPDATE inflation_data
        SET year = ?, rate = ?
        WHERE id = ? AND row_hash = ?
        """;

    try (PreparedStatement stmt = connection.prepareStatement(sql)) {
        stmt.setInt(1, data.getYear());
        stmt.setBigDecimal(2, data.getRate());
        stmt.setLong(3, data.getId());
        stmt.setString(4, data.getRowHash());

        return stmt.executeUpdate() == 1;
    }
}
```

**Pros:**
- Detects any change to row (not just version column)
- No schema change needed (can compute hash in application)
- Strong integrity checking

**Cons:**
- CPU overhead for hash calculation
- Requires reading before writing
- False negatives if non-significant changes (whitespace, precision)

---

## Approach 4: Database-Specific Optimistic Locking

### PostgreSQL: Row Version System Column (xmin)

PostgreSQL maintains a hidden `xmin` system column that tracks the transaction ID that created each row version.

```java
public class PostgresXminRepository {

    public InflationData findById(Long id) throws SQLException {
        // Include xmin in SELECT
        String sql = "SELECT id, year, rate, xmin FROM inflation_data WHERE id = ?";
        try (PreparedStatement stmt = connection.prepareStatement(sql)) {
            stmt.setLong(1, id);
            ResultSet rs = stmt.executeQuery();
            if (rs.next()) {
                InflationData data = new InflationData();
                data.setId(rs.getLong("id"));
                data.setYear(rs.getInt("year"));
                data.setRate(rs.getBigDecimal("rate"));
                data.setXmin(rs.getLong("xmin"));  // Capture transaction ID
                return data;
            }
            return null;
        }
    }

    public boolean update(InflationData data) throws SQLException {
        String sql = """
            UPDATE inflation_data
            SET year = ?, rate = ?
            WHERE id = ? AND xmin = ?::text::xid
            """;

        try (PreparedStatement stmt = connection.prepareStatement(sql)) {
            stmt.setInt(1, data.getYear());
            stmt.setBigDecimal(2, data.getRate());
            stmt.setLong(3, data.getId());
            stmt.setLong(4, data.getXmin());

            return stmt.executeUpdate() == 1;
        }
    }
}
```

**Important:** `xmin` wraps around every ~4 billion transactions, so it's best for short-lived transactions or combined with other approaches.

### SQLite: ROWID Stability

SQLite has stable `ROWID` values, but they're not suitable for optimistic locking alone. Better to use version column or timestamp.

---

## Approach 5: Application-Level Transaction Serialization

### Concept
Use `SELECT FOR UPDATE` to lock the row during read-calculate-write, preventing concurrent modifications.

**Note:** This is **pessimistic** locking, but included for comparison.

```java
public class PessimisticLockingRepository {

    public void updateWithCalculation(Long id, Function<InflationData, BigDecimal> calculator)
            throws SQLException {

        try (Connection conn = dataSource.getConnection()) {
            conn.setAutoCommit(false);

            try {
                // Lock the row for update
                String selectSql = """
                    SELECT id, year, rate
                    FROM inflation_data
                    WHERE id = ?
                    FOR UPDATE
                    """;

                InflationData data;
                try (PreparedStatement stmt = conn.prepareStatement(selectSql)) {
                    stmt.setLong(1, id);
                    ResultSet rs = stmt.executeQuery();
                    if (!rs.next()) {
                        throw new IllegalArgumentException("Data not found");
                    }

                    data = new InflationData();
                    data.setId(rs.getLong("id"));
                    data.setYear(rs.getInt("year"));
                    data.setRate(rs.getBigDecimal("rate"));
                }

                // Perform calculation (row is locked)
                BigDecimal newRate = calculator.apply(data);
                data.setRate(newRate);

                // Update
                String updateSql = """
                    UPDATE inflation_data
                    SET year = ?, rate = ?
                    WHERE id = ?
                    """;

                try (PreparedStatement stmt = conn.prepareStatement(updateSql)) {
                    stmt.setInt(1, data.getYear());
                    stmt.setBigDecimal(2, data.getRate());
                    stmt.setLong(3, data.getId());
                    stmt.executeUpdate();
                }

                conn.commit();

            } catch (Exception e) {
                conn.rollback();
                throw e;
            }
        }
    }
}
```

**SQLite Limitation:** SQLite does not support `SELECT FOR UPDATE`. Entire database is locked during write transactions.

**PostgreSQL:** Full support for row-level locking with `FOR UPDATE`, `FOR UPDATE SKIP LOCKED`, etc.

**Pros:**
- Guarantees no concurrent modifications
- Simpler logic (no retry needed)

**Cons:**
- Reduced concurrency (blocks other transactions)
- Potential for deadlocks
- Longer lock duration = worse scalability
- Not true optimistic locking

---

## SQLite-Specific Considerations

### 1. Transaction Locking Model

SQLite uses database-level locks:
- **Shared Lock (READ)**: Multiple readers allowed
- **Reserved Lock**: Indicates intent to write
- **Exclusive Lock (WRITE)**: Only one writer, blocks all readers

```java
public class SQLiteOptimisticLocking {

    // Use IMMEDIATE transaction to acquire reserved lock early
    public void updateWithImmediateTransaction(Long id,
            Function<InflationData, BigDecimal> calculator) throws SQLException {

        try (Connection conn = dataSource.getConnection()) {
            // Start transaction with IMMEDIATE to get write lock early
            try (Statement stmt = conn.createStatement()) {
                stmt.execute("BEGIN IMMEDIATE");
            }

            try {
                // Read
                InflationData data = findById(conn, id);

                // Calculate
                BigDecimal newRate = calculator.apply(data);
                data.setRate(newRate);

                // Write with version check
                boolean updated = update(conn, data);

                if (!updated) {
                    conn.rollback();
                    throw new OptimisticLockException("Version mismatch");
                }

                conn.commit();

            } catch (Exception e) {
                conn.rollback();
                throw e;
            }
        }
    }
}
```

### 2. WAL Mode for Better Concurrency

Enable Write-Ahead Logging for concurrent reads during writes:

```java
// Enable WAL mode
try (Connection conn = DriverManager.getConnection("jdbc:sqlite:inflation.db");
     Statement stmt = conn.createStatement()) {
    stmt.execute("PRAGMA journal_mode=WAL");
    stmt.execute("PRAGMA synchronous=NORMAL");
    stmt.execute("PRAGMA busy_timeout=5000");  // Wait 5s for locks
}
```

### 3. Mobile-Specific Patterns

For Android/mobile apps:

```java
public class MobileOptimisticLockingRepository {
    private final SQLiteDatabase db;

    public boolean update(InflationData data) {
        // Android SQLite API
        ContentValues values = new ContentValues();
        values.put("year", data.getYear());
        values.put("rate", data.getRate().toPlainString());
        values.put("version", data.getVersion() + 1);

        // WHERE clause includes version check
        String whereClause = "id = ? AND version = ?";
        String[] whereArgs = {
            String.valueOf(data.getId()),
            String.valueOf(data.getVersion())
        };

        int rowsAffected = db.update("inflation_data", values, whereClause, whereArgs);
        return rowsAffected == 1;
    }

    // Retry pattern for mobile (with backoff)
    public void updateWithRetry(InflationData data, int maxRetries)
            throws OptimisticLockException {

        for (int i = 0; i < maxRetries; i++) {
            if (update(data)) {
                return;
            }

            // Refresh data and retry
            data = findById(data.getId());

            if (i < maxRetries - 1) {
                try {
                    Thread.sleep((long) Math.pow(2, i) * 100);  // Exponential backoff
                } catch (InterruptedException e) {
                    Thread.currentThread().interrupt();
                    throw new OptimisticLockException("Interrupted", e);
                }
            }
        }

        throw new OptimisticLockException("Update failed after retries");
    }
}
```

---

## PostgreSQL-Specific Considerations

### 1. MVCC and Transaction Isolation

PostgreSQL uses Multi-Version Concurrency Control (MVCC):

```java
public class PostgresMVCCRepository {

    // Choose appropriate isolation level
    public void updateWithSerializableIsolation(Long id,
            Function<InflationData, BigDecimal> calculator) throws SQLException {

        try (Connection conn = dataSource.getConnection()) {
            // SERIALIZABLE: Highest isolation, detects conflicts
            conn.setTransactionIsolation(Connection.TRANSACTION_SERIALIZABLE);
            conn.setAutoCommit(false);

            try {
                InflationData data = findById(conn, id);
                BigDecimal newRate = calculator.apply(data);
                data.setRate(newRate);

                update(conn, data);
                conn.commit();

            } catch (SQLException e) {
                conn.rollback();

                // Check for serialization failure
                if ("40001".equals(e.getSQLState())) {
                    throw new OptimisticLockException("Serialization conflict", e);
                }
                throw e;
            }
        }
    }

    // READ COMMITTED: Default, good for most cases
    public void updateWithReadCommitted(Long id,
            Function<InflationData, BigDecimal> calculator) throws SQLException {

        try (Connection conn = dataSource.getConnection()) {
            conn.setTransactionIsolation(Connection.TRANSACTION_READ_COMMITTED);
            conn.setAutoCommit(false);

            try {
                // Use version column for optimistic locking
                InflationData data = findById(conn, id);
                BigDecimal newRate = calculator.apply(data);
                data.setRate(newRate);

                boolean updated = updateWithVersionCheck(conn, data);

                if (!updated) {
                    conn.rollback();
                    throw new OptimisticLockException("Version mismatch");
                }

                conn.commit();

            } catch (Exception e) {
                conn.rollback();
                throw e;
            }
        }
    }
}
```

### 2. Advisory Locks for Custom Locking

PostgreSQL supports application-defined locks:

```java
public class AdvisoryLockRepository {

    public void updateWithAdvisoryLock(Long id,
            Function<InflationData, BigDecimal> calculator) throws SQLException {

        try (Connection conn = dataSource.getConnection()) {
            conn.setAutoCommit(false);

            try {
                // Acquire advisory lock (application-level)
                String lockSql = "SELECT pg_advisory_xact_lock(?)";
                try (PreparedStatement stmt = conn.prepareStatement(lockSql)) {
                    stmt.setLong(1, id);
                    stmt.executeQuery();  // Blocks until lock acquired
                }

                // Now we have exclusive access to this logical entity
                InflationData data = findById(conn, id);
                BigDecimal newRate = calculator.apply(data);
                data.setRate(newRate);

                update(conn, data);
                conn.commit();  // Lock released on commit

            } catch (Exception e) {
                conn.rollback();
                throw e;
            }
        }
    }

    // Try to acquire lock without blocking
    public boolean tryUpdateWithAdvisoryLock(Long id,
            Function<InflationData, BigDecimal> calculator) throws SQLException {

        try (Connection conn = dataSource.getConnection()) {
            conn.setAutoCommit(false);

            try {
                // Try to acquire lock (non-blocking)
                String lockSql = "SELECT pg_try_advisory_xact_lock(?)";
                boolean lockAcquired;
                try (PreparedStatement stmt = conn.prepareStatement(lockSql)) {
                    stmt.setLong(1, id);
                    ResultSet rs = stmt.executeQuery();
                    rs.next();
                    lockAcquired = rs.getBoolean(1);
                }

                if (!lockAcquired) {
                    conn.rollback();
                    return false;  // Someone else is working on this
                }

                InflationData data = findById(conn, id);
                BigDecimal newRate = calculator.apply(data);
                data.setRate(newRate);

                update(conn, data);
                conn.commit();
                return true;

            } catch (Exception e) {
                conn.rollback();
                throw e;
            }
        }
    }
}
```

### 3. SKIP LOCKED for Queue Processing

Process rows concurrently without blocking:

```java
public class SkipLockedRepository {

    // Multiple workers can process different rows concurrently
    public InflationData getNextUnprocessedAndLock(Connection conn) throws SQLException {
        String sql = """
            SELECT id, year, rate, version
            FROM inflation_data
            WHERE processed = false
            ORDER BY id
            LIMIT 1
            FOR UPDATE SKIP LOCKED
            """;

        try (PreparedStatement stmt = conn.prepareStatement(sql)) {
            ResultSet rs = stmt.executeQuery();
            if (rs.next()) {
                InflationData data = new InflationData();
                data.setId(rs.getLong("id"));
                data.setYear(rs.getInt("year"));
                data.setRate(rs.getBigDecimal("rate"));
                data.setVersion(rs.getLong("version"));
                return data;
            }
            return null;  // No unprocessed rows available
        }
    }

    public void processUnprocessedRows(Function<InflationData, BigDecimal> calculator)
            throws SQLException {

        try (Connection conn = dataSource.getConnection()) {
            conn.setAutoCommit(false);

            try {
                // Get next unlocked row
                InflationData data = getNextUnprocessedAndLock(conn);

                if (data == null) {
                    conn.rollback();
                    return;  // No work to do
                }

                // Process it (row is locked)
                BigDecimal newRate = calculator.apply(data);
                data.setRate(newRate);

                // Update and mark as processed
                String updateSql = """
                    UPDATE inflation_data
                    SET rate = ?, processed = true, version = version + 1
                    WHERE id = ? AND version = ?
                    """;

                try (PreparedStatement stmt = conn.prepareStatement(updateSql)) {
                    stmt.setBigDecimal(1, data.getRate());
                    stmt.setLong(2, data.getId());
                    stmt.setLong(3, data.getVersion());

                    int rows = stmt.executeUpdate();
                    if (rows != 1) {
                        throw new OptimisticLockException("Version mismatch");
                    }
                }

                conn.commit();

            } catch (Exception e) {
                conn.rollback();
                throw e;
            }
        }
    }
}
```

### 4. Partitioning and Sharding Considerations

For large distributed systems:

```java
public class DistributedOptimisticLocking {
    private final Map<Integer, DataSource> shards;

    // Determine which shard based on ID
    private DataSource getShardForId(Long id) {
        int shardKey = (int) (id % shards.size());
        return shards.get(shardKey);
    }

    public void updateAcrossShards(Long id,
            Function<InflationData, BigDecimal> calculator) throws SQLException {

        DataSource shard = getShardForId(id);

        try (Connection conn = shard.getConnection()) {
            conn.setTransactionIsolation(Connection.TRANSACTION_READ_COMMITTED);
            conn.setAutoCommit(false);

            try {
                // Version-based optimistic locking still works per shard
                InflationData data = findById(conn, id);
                BigDecimal newRate = calculator.apply(data);
                data.setRate(newRate);

                boolean updated = updateWithVersionCheck(conn, data);

                if (!updated) {
                    conn.rollback();
                    throw new OptimisticLockException("Version mismatch");
                }

                conn.commit();

            } catch (Exception e) {
                conn.rollback();
                throw e;
            }
        }
    }
}
```

---

## Comparison Matrix

| Approach | SQLite Support | PostgreSQL Support | Schema Change | Complexity | Concurrency | Overhead |
|----------|----------------|-------------------|---------------|------------|-------------|----------|
| **Version Column** | ✅ Excellent | ✅ Excellent | Yes (add column) | Low | High | Very Low |
| **Timestamp** | ✅ Good | ✅ Excellent | Yes (add column) | Low | High | Low |
| **Row Hash** | ✅ Good | ✅ Good | Optional | Medium | High | Medium |
| **xmin (PostgreSQL)** | ❌ No | ✅ Good | No | Medium | High | Very Low |
| **SELECT FOR UPDATE** | ❌ Limited | ✅ Excellent | No | Low | Low | Low |
| **Advisory Locks** | ❌ No | ✅ Excellent | No | Medium | Medium | Low |
| **SERIALIZABLE** | ✅ Yes | ✅ Excellent | No | Low | Medium | Medium |

---

## Recommended Approaches

### For SQLite (Mobile/Local)

**Best Choice: Version Column**
- Simple, reliable, low overhead
- Works perfectly with single-device access
- Easy to implement and debug
- Standard pattern

```sql
CREATE TABLE inflation_data (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    year INTEGER NOT NULL,
    rate DECIMAL(10,2) NOT NULL,
    version INTEGER NOT NULL DEFAULT 0
);
```

**Alternative: Timestamp with WAL**
- Enable WAL mode for better concurrency
- Use `last_modified` timestamp
- Good for sync scenarios

### For PostgreSQL (Distributed Cloud)

**Best Choice: Version Column + READ COMMITTED**
- Industry standard
- Excellent performance
- Works with connection pools
- ORM support (JPA, Hibernate)

**For High Contention: Advisory Locks**
- Custom locking semantics
- Non-blocking variants available
- Good for queue processing

**For Queue Processing: SKIP LOCKED**
- Multiple workers process concurrently
- No blocking between workers
- Excellent for job queues

**For Complex Transactions: SERIALIZABLE**
- Automatic conflict detection
- Simplifies application logic
- Higher overhead, use judiciously

---

## Complete Working Example

### Database Schema

```sql
-- PostgreSQL and SQLite compatible
CREATE TABLE inflation_data (
    id BIGSERIAL PRIMARY KEY,
    year INTEGER NOT NULL,
    rate DECIMAL(10,4) NOT NULL,
    version BIGINT NOT NULL DEFAULT 0,
    last_modified TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    UNIQUE(year)
);

CREATE INDEX idx_inflation_year ON inflation_data(year);
```

### Full Java Implementation

```java
import java.math.BigDecimal;
import java.sql.*;
import java.util.function.Function;
import javax.sql.DataSource;

public class OptimisticLockingInflationRepository {
    private final DataSource dataSource;
    private static final int MAX_RETRIES = 5;

    public OptimisticLockingInflationRepository(DataSource dataSource) {
        this.dataSource = dataSource;
    }

    // Core read operation
    public InflationData findByYear(int year) throws SQLException {
        String sql = """
            SELECT id, year, rate, version, last_modified
            FROM inflation_data
            WHERE year = ?
            """;

        try (Connection conn = dataSource.getConnection();
             PreparedStatement stmt = conn.prepareStatement(sql)) {

            stmt.setInt(1, year);
            ResultSet rs = stmt.executeQuery();

            if (rs.next()) {
                return mapResultSet(rs);
            }
            return null;
        }
    }

    // Core write operation with optimistic locking
    private boolean updateWithVersionCheck(Connection conn, InflationData data)
            throws SQLException {

        String sql = """
            UPDATE inflation_data
            SET rate = ?, version = version + 1, last_modified = CURRENT_TIMESTAMP
            WHERE id = ? AND version = ?
            """;

        try (PreparedStatement stmt = conn.prepareStatement(sql)) {
            stmt.setBigDecimal(1, data.getRate());
            stmt.setLong(2, data.getId());
            stmt.setLong(3, data.getVersion());

            int rowsAffected = stmt.executeUpdate();
            return rowsAffected == 1;
        }
    }

    // High-level update with retry logic
    public void updateRateWithCalculation(int year,
            Function<InflationData, BigDecimal> calculator)
            throws SQLException, OptimisticLockException {

        SQLException lastException = null;

        for (int attempt = 0; attempt < MAX_RETRIES; attempt++) {
            try (Connection conn = dataSource.getConnection()) {
                conn.setTransactionIsolation(Connection.TRANSACTION_READ_COMMITTED);
                conn.setAutoCommit(false);

                try {
                    // Step 1: Read current data
                    InflationData data = findByYearWithConnection(conn, year);
                    if (data == null) {
                        conn.rollback();
                        throw new IllegalArgumentException("Year " + year + " not found");
                    }

                    // Step 2: Perform calculation
                    BigDecimal originalRate = data.getRate();
                    BigDecimal newRate = calculator.apply(data);
                    data.setRate(newRate);

                    // Step 3: Attempt write with version check
                    boolean updated = updateWithVersionCheck(conn, data);

                    if (!updated) {
                        conn.rollback();
                        // Version mismatch - retry
                        lastException = new SQLException("Version mismatch on attempt " + (attempt + 1));

                        // Exponential backoff
                        if (attempt < MAX_RETRIES - 1) {
                            Thread.sleep(50L * (1L << attempt));  // 50ms, 100ms, 200ms, 400ms, 800ms
                        }
                        continue;
                    }

                    // Success!
                    conn.commit();
                    System.out.printf("Updated year %d: %.4f -> %.4f (attempt %d)%n",
                        year, originalRate, newRate, attempt + 1);
                    return;

                } catch (SQLException e) {
                    conn.rollback();
                    throw e;
                } catch (InterruptedException e) {
                    conn.rollback();
                    Thread.currentThread().interrupt();
                    throw new OptimisticLockException("Interrupted during retry", e);
                }
            } catch (SQLException e) {
                lastException = e;
            }
        }

        throw new OptimisticLockException(
            "Failed to update after " + MAX_RETRIES + " attempts",
            lastException
        );
    }

    private InflationData findByYearWithConnection(Connection conn, int year)
            throws SQLException {
        String sql = """
            SELECT id, year, rate, version, last_modified
            FROM inflation_data
            WHERE year = ?
            """;

        try (PreparedStatement stmt = conn.prepareStatement(sql)) {
            stmt.setInt(1, year);
            ResultSet rs = stmt.executeQuery();

            if (rs.next()) {
                return mapResultSet(rs);
            }
            return null;
        }
    }

    private InflationData mapResultSet(ResultSet rs) throws SQLException {
        InflationData data = new InflationData();
        data.setId(rs.getLong("id"));
        data.setYear(rs.getInt("year"));
        data.setRate(rs.getBigDecimal("rate"));
        data.setVersion(rs.getLong("version"));
        data.setLastModified(rs.getTimestamp("last_modified").toInstant());
        return data;
    }
}

// Usage example
public class InflationCalculationService {
    private final OptimisticLockingInflationRepository repository;

    public void adjustInflationRate(int year, BigDecimal adjustmentFactor)
            throws SQLException, OptimisticLockException {

        repository.updateRateWithCalculation(year, data -> {
            // Calculation logic
            BigDecimal currentRate = data.getRate();
            BigDecimal adjustedRate = currentRate.multiply(adjustmentFactor);

            // Business validation
            if (adjustedRate.compareTo(BigDecimal.ZERO) < 0) {
                throw new IllegalArgumentException("Inflation rate cannot be negative");
            }

            return adjustedRate;
        });
    }

    public void recalculateBasedOnCPI(int year, BigDecimal newCPI, BigDecimal oldCPI)
            throws SQLException, OptimisticLockException {

        repository.updateRateWithCalculation(year, data -> {
            // Calculate new rate based on CPI change
            BigDecimal cpiRatio = newCPI.divide(oldCPI, 10, RoundingMode.HALF_UP);
            BigDecimal percentageChange = cpiRatio.subtract(BigDecimal.ONE)
                                                   .multiply(new BigDecimal("100"));
            return percentageChange;
        });
    }
}
```

---

## Key Takeaways

1. **Version Column is the gold standard** - Simple, reliable, works everywhere
2. **SQLite is simpler** - Database-level locking, fewer options needed
3. **PostgreSQL offers more tools** - MVCC, advisory locks, SKIP LOCKED, etc.
4. **Always retry** - Implement exponential backoff for optimistic lock failures
5. **Choose isolation level carefully** - READ COMMITTED usually sufficient
6. **Transaction scope matters** - Keep transactions short for better concurrency
7. **Mobile/Local vs Cloud** - SQLite needs less sophistication; PostgreSQL benefits from advanced features

