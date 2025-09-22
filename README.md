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

   ---

   ## Example Implementation (C#)

```csharp
public int PlaceOrder(List<OrderItemDTO> items, int userId)
{
    if (items == null || items.Count == 0)
        throw new ArgumentException("Empty order.");

    // 1. Aggregate duplicates
    var lines = items
        .GroupBy(x => x.ProductId)
        .Select(g => new { ProductId = g.Key, Qty = g.Sum(x => x.Quantity) })
        .ToList();

    // 2. Batch fetch products
    var products = _productService.GetByIds(lines.Select(x => x.ProductId).ToList());
    var prodMap = products.ToDictionary(p => p.PID);

    // 3. Validate existence & quantities
    foreach (var l in lines)
    {
        if (!prodMap.ContainsKey(l.ProductId))
            throw new ProductNotFoundException(l.ProductId);
        if (l.Qty <= 0)
            throw new ArgumentOutOfRangeException($"Invalid qty for PID {l.ProductId}");
    }

    using (var tx = _db.BeginTransaction())
    {
        try
        {
            var order = new Order
            {
                UID = userId,
                OrderDate = DateTimeOffset.UtcNow,
                TotalAmount = 0m
            };
            AddOrder(order);

            decimal total = 0m;
            var orderLines = new List<OrderProducts>();

            foreach (var l in lines.OrderBy(x => x.ProductId))
            {
                var p = prodMap[l.ProductId];

                // Atomic stock decrement
                var updated = _productService.TryDecrementStock(p.PID, l.Qty);
                if (!updated)
                    throw new InsufficientStockException(p.PID, l.Qty);

                var unit = p.Price;
                var lineTotal = Math.Round(unit * l.Qty, 2, MidpointRounding.AwayFromZero);

                orderLines.Add(new OrderProducts
                {
                    OID = order.OID,
                    PID = p.PID,
                    Quantity = l.Qty,
                    UnitPrice = unit,
                    LineTotal = lineTotal
                });

                total += lineTotal;
            }

            _orderProductsService.AddRange(orderLines); // bulk insert
            order.TotalAmount = Math.Round(total, 2, MidpointRounding.AwayFromZero);
            UpdateOrder(order);

            tx.Commit();
            return order.OID;
        }
        catch
        {
            tx.Rollback();
            throw;
        }
    }
}
```

## Comparison of Approaches
| Approach                           | Atomicity | Performance | Complexity   | Use Case                      |
| ---------------------------------- | --------- | ----------- | ------------ | ----------------------------- |
| **Original code**                  | Low     | Poor      | Low        | Prototype only                |
| **Refactored service (above)**     | High    | Good      | Medium     | Default for most apps         |
| **Stored Procedure w/ TVP**        | High    | Best     | Higher    | High traffic, enterprise apps |
| **Reservation model (soft hold)**  | High    | Good      | High      | E-commerce carts, flash sales |
| **Event-driven inventory service** | Eventual  | Best     | Very High | Microservices scale           |


## Conclusion
This refactor ensures PlaceOrder is safe, performant, and reliable.
It eliminates negative stock, avoids partial orders, and scales much better under real-world traffic.

