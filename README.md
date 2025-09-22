# Refactor `PlaceOrder`: Transactional Safety & Performance Improvements

## Overview
The original implementation of the `PlaceOrder` method worked correctly for the happy path but had several **data integrity** and **performance** issues.  
This refactor ensures **atomic order placement**, prevents **negative stock**, and reduces **database round-trips**, while also improving code readability and auditability.

--- 
## Problems in the Original Code
- **No transaction:** risk of partial orders if an exception occurs.
- **Race conditions:** concurrent orders could oversell stock.
- **Multiple DB hits per product:** `GetProductByName` was called twice per item (validation and update).
- **Product identified by name:** unstable and error-prone compared to IDs.
- **Duplicate items not aggregated:** stock checks per line instead of combined total.
- **No price snapshotting:** order lines relied on mutable `Product.Price`.
- **Currency rounding missing:** potential mismatched totals.
- **Generic exceptions:** poor error handling for UI/API.

---
## Performance Bottlenecks
- **N+1 queries:** each product fetched individually, multiple times.
- **Per-row writes:** every line triggered a separate update/insert.
- **Chatty service calls:** high latency under large orders or heavy load.

---
## Refactored Solution 

### Key Improvements
1. **Transactional safety**  
   - Wraps all operations in a DB transaction.  
   - Either all stock deductions + order lines succeed, or none.

2. **Atomic stock update**  
   - Uses a **conditional decrement** (`UPDATE Products SET Stock = Stock - @qty WHERE Stock >= @qty`).  
   - Prevents negative stock even under concurrency.


3. **Batch operations**  
   - Fetch products in a single query (`WHERE PID IN (...)`).  
   - Bulk insert order lines (`AddRange` or TVP).

4. **Duplicate aggregation**  
   - Combine duplicate items before processing.  

5. **Historical accuracy**  
   - Snapshots `UnitPrice` and `LineTotal` per order line.  
   - Ensures correct invoice history even if prices change.


6. **Consistent rounding**  
   - Line totals and order total rounded with `MidpointRounding.AwayFromZero`.


7. **Better error handling**  
   - `ProductNotFoundException`, `InsufficientStockException`, etc.