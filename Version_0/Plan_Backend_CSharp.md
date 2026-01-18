# Backend Plan - Container Logistics Marketplace (C# / .NET)

## 1. Technology Stack

- **Framework**: ASP.NET Core 8.0
- **Architecture**: Clean Architecture + DDD
- **Database**: PostgreSQL (Primary), Redis (Cache), MongoDB (Audit logs)
- **Message Queue**: RabbitMQ
- **Real-time**: SignalR
- **Authentication**: JWT + OAuth2
- **ORM**: Entity Framework Core

---

## 2. Core Database Tables

### Users & Authentication
```sql
Users (Id, Username, Email, PasswordHash, Role, Status, IsKycVerified, CreatedAt)
KycDocuments (Id, UserId, DocumentType, DocumentNumber, Status, VerifiedAt)
UserProfiles (Id, UserId, CompanyName, ReputationScore, TotalJobs, AverageRating)
```

### Orders & Bidding
```sql
Orders (Id, OrderCode, ShipperId, ContainerNumber, Status, BiddingStartTime, 
        BiddingEndTime, WinningBidPrice, PickupDepotId, DropoffDepotId,
        IsLinkedOrder, LinkedOrderId, IsReusable, CancellationReason, CancelledAt)
        
Bids (Id, OrderId, CarrierId, BidPrice, Status, IsWinner, UpdatedCount, CreatedAt, UpdatedAt)

OrderAssignments (Id, OrderId, CarrierId, DriverId, VehicleId, AssignedAt,
                  PreviousDriverId, ReassignedAt, ReassignmentReason)
```

### Vehicles & Depots
```sql
Vehicles (Id, CarrierId, LicensePlate, VehicleType, Status)
DriverDetails (Id, DriverId, LicenseNumber, CurrentVehicleId, Status)
Depots (Id, Name, Code, Address, Latitude, Longitude, WorkingHours)
ContainerInventory (Id, DepotId, ContainerNumber, Status, Condition)
```

### Gate & Inspections
```sql
GateTransactions (Id, OrderId, DepotId, TransactionType, ContainerImages, 
                  EirDocumentUrl, TransactionTime)
                  
ContainerInspections (Id, GateTransactionId, HasDamage, DamageDescription, 
                      Condition, InspectedAt)
```

### Payments
```sql
Invoices (Id, OrderId, ShipperId, CarrierId, BaseAmount, SurchargeAmount,
          PenaltyAmount, TotalAmount, Status, DueDate, PaidAt)
          
Transactions (Id, InvoiceId, Amount, TransactionType, PaymentMethod, Status)
```

### Disputes & Cancellations
```sql
Disputes (Id, OrderId, RaisedBy, AgainstParty, Reason, Description,
          Evidence, Status, ResolvedBy, Resolution, CreatedAt, ResolvedAt)
          
Cancellations (Id, OrderId, CancelledBy, Reason, PenaltyAmount, 
               RefundAmount, Status, CreatedAt)
```

### Notifications
```sql
Notifications (Id, UserId, Type, Title, Message, Priority, RelatedEntityType,
               RelatedEntityId, IsRead, ReadAt, CreatedAt)
-- Priority: LOW, MEDIUM, HIGH, URGENT
```

### GPS Tracking
```sql
LocationHistory (Id, OrderId, DriverId, Latitude, Longitude, Speed,
                 Accuracy, RecordedAt, UploadedAt, IsBatch)
```

### Audit
```sql
AuditLogs (Id, UserId, EntityType, EntityId, Action, OldValue, NewValue, 
           IpAddress, CreatedAt)
```

---

## 3. API Endpoints

### Authentication
```
POST /api/auth/register
POST /api/auth/login
POST /api/auth/refresh-token
```

### Orders & Bidding
```
GET    /api/orders
POST   /api/orders
POST   /api/orders/create-reuse-pair       // Tạo 2 đơn linked
GET    /api/orders/{id}
PUT    /api/orders/{id}
POST   /api/orders/{id}/cancel             // Cancel với penalty logic
DELETE /api/orders/{id}                   // Soft delete

POST   /api/orders/{orderId}/bids          // Carrier báo giá
GET    /api/orders/{orderId}/bids          // Xem danh sách giá thầu
PUT    /api/bids/{bidId}                   // Update bid (nếu chưa đóng)
DELETE /api/bids/{bidId}                   // Withdraw bid
POST   /api/orders/{orderId}/award/{bidId} // Chọn người thắng
POST   /api/orders/{orderId}/close-bidding // Manual close bidding
```

### Order Execution
```
POST   /api/orders/{orderId}/assign-driver
PUT    /api/orders/{orderId}/reassign-driver  // Đổi driver
PUT    /api/orders/{orderId}/activate
POST   /api/gate/out
POST   /api/gate/in
GET    /api/orders/{orderId}/tracking
POST   /api/tracking/locations/batch          // Batch GPS upload
```

### Disputes
```
POST   /api/disputes
GET    /api/disputes
GET    /api/disputes/{id}
PUT    /api/disputes/{id}/resolve             // Admin only
GET    /api/orders/{orderId}/disputes
```

### Notifications
```
GET    /api/notifications
PUT    /api/notifications/{id}/read
PUT    /api/notifications/read-all
GET    /api/notifications/unread-count
```

### Payments
```
GET    /api/invoices
POST   /api/invoices
PUT    /api/invoices/{id}/pay
```

---

## 4. Order State Machine

```csharp
public enum OrderStatus {
    NEW → BIDDING → QUOTED → ACCEPTED → ASSIGNED_DRIVER → 
    IN_PROGRESS → GATE_OUT → DELIVERING → GATE_IN → 
    COMPLETED → PAID
}

// Allowed transitions
NEW → BIDDING, CANCELLED
BIDDING → QUOTED, CANCELLED
QUOTED → ACCEPTED, CANCELLED
ACCEPTED → ASSIGNED_DRIVER, CANCELLED
ASSIGNED_DRIVER → IN_PROGRESS
IN_PROGRESS → GATE_OUT
GATE_OUT → DELIVERING
DELIVERING → GATE_IN
GATE_IN → COMPLETED
COMPLETED → PAID
```

---

## 5. Advanced Business Logic

### 5.1 Bidding Logic

```csharp
public async Task<Bid> SelectWinner(Guid orderId)
{
    var bids = await _bidRepository.GetByOrderIdAsync(orderId);
    
    // Chọn theo: Giá thấp nhất + Uy tín cao + Thời gian sớm
    var winner = bids
        .OrderBy(b => b.BidPrice)
        .ThenByDescending(b => b.Carrier.ReputationScore)
        .ThenBy(b => b.CreatedAt)
        .First();
        
    winner.IsWinner = true;
    order.Status = OrderStatus.ACCEPTED;
    
    await _eventBus.PublishAsync(new OrderAwardedEvent(orderId, winner.Id));
    
    return winner;
}

// Update bid (nếu bidding chưa đóng)
public async Task<Bid> UpdateBid(Guid bidId, decimal newPrice)
{
    var bid = await _bidRepository.GetByIdAsync(bidId);
    var order = await _orderRepository.GetByIdAsync(bid.OrderId);
    
    if (order.Status != OrderStatus.BIDDING)
        throw new InvalidOperationException("Bidding is closed");
        
    if (DateTime.UtcNow > order.BiddingEndTime)
        throw new InvalidOperationException("Bidding period has ended");
    
    bid.BidPrice = newPrice;
    bid.UpdatedCount++;
    bid.UpdatedAt = DateTime.UtcNow;
    
    await _bidRepository.UpdateAsync(bid);
    await _eventBus.PublishAsync(new BidUpdatedEvent(bidId, newPrice));
    
    return bid;
}
```

### 5.2 Auto-Bidding Closure (Background Job)

```csharp
public class BiddingClosureJob : IJob
{
    public async Task Execute(IJobExecutionContext context)
    {
        var openOrders = await _orderRepository
            .GetByStatusAsync(OrderStatus.BIDDING);
            
        foreach (var order in openOrders)
        {
            if (DateTime.UtcNow >= order.BiddingEndTime)
            {
                await CloseBiddingAsync(order.Id);
            }
        }
    }
    
    private async Task CloseBiddingAsync(Guid orderId)
    {
        var order = await _orderRepository.GetByIdAsync(orderId);
        var bids = await _bidRepository.GetByOrderIdAsync(orderId);
        
        if (!bids.Any())
        {
            order.Status = OrderStatus.CANCELLED;
            await _notificationService.NotifyShipperNoBids(order.ShipperId);
        }
        else
        {
            order.Status = OrderStatus.QUOTED;
            await _eventBus.PublishAsync(new BiddingClosedEvent(orderId));
        }
        
        await _orderRepository.UpdateAsync(order);
    }
}

// Hangfire configuration
RecurringJob.AddOrUpdate<BiddingClosureJob>(
    "bidding-closure",
    job => job.Execute(null),
    "*/5 * * * *"); // Every 5 minutes
```

### 5.3 Cancellation & Penalty Logic

```csharp
public async Task<Cancellation> CancelOrder(Guid orderId, Guid userId, string reason)
{
    var order = await _orderRepository.GetByIdAsync(orderId);
    var user = await _userRepository.GetByIdAsync(userId);
    
    // Business rules
    decimal penaltyAmount = 0;
    string refundAmount = order.WinningBidPrice ?? 0;
    
    switch (order.Status)
    {
        case OrderStatus.NEW:
        case OrderStatus.BIDDING:
        case OrderStatus.QUOTED:
            // Free cancellation
            penaltyAmount = 0;
            break;
            
        case OrderStatus.ACCEPTED:
        case OrderStatus.ASSIGNED_DRIVER:
            // 10% penalty
            penaltyAmount = order.WinningBidPrice * 0.1m;
            refundAmount = order.WinningBidPrice * 0.9m;
            break;
            
        case OrderStatus.IN_PROGRESS:
        case OrderStatus.GATE_OUT:
        case OrderStatus.DELIVERING:
            // Cannot cancel - must dispute
            throw new InvalidOperationException(
                "Cannot cancel order in progress. Please raise a dispute instead.");
            
        default:
            throw new InvalidOperationException(
                $"Cannot cancel order with status: {order.Status}");
    }
    
    var cancellation = new Cancellation
    {
        OrderId = orderId,
        CancelledBy = userId,
        Reason = reason,
        PenaltyAmount = penaltyAmount,
        RefundAmount = refundAmount,
        Status = CancellationStatus.PENDING
    };
    
    order.Status = OrderStatus.CANCELLED;
    order.CancellationReason = reason;
    order.CancelledAt = DateTime.UtcNow;
    
    await _cancellationRepository.CreateAsync(cancellation);
    await _orderRepository.UpdateAsync(order);
    await _eventBus.PublishAsync(new OrderCancelledEvent(orderId, penaltyAmount));
    
    return cancellation;
}
```

### 5.4 Reusable Order (Linked Orders)

```csharp
public async Task<(Order gateOutOrder, Order gateInOrder)> CreateReusablePair(
    CreateReusableOrderDto dto)
{
    // Order 1: Empty container gate out
    var gateOutOrder = new Order
    {
        OrderCode = GenerateOrderCode("OUT"),
        ShipperId = dto.ShipperId,
        ContainerNumber = dto.ContainerNumber,
        ContainerType = dto.ContainerType,
        ContainerStatus = ContainerStatus.EMPTY,
        PickupDepotId = dto.EmptyDepotId,
        DropoffDepotId = dto.LoadingLocationId,
        IsReusable = true,
        IsLinkedOrder = true,
        Status = OrderStatus.NEW
    };
    
    // Order 2: Loaded container gate in
    var gateInOrder = new Order
    {
        OrderCode = GenerateOrderCode("IN"),
        ShipperId = dto.ShipperId,
        ContainerNumber = dto.ContainerNumber,
        ContainerType = dto.ContainerType,
        ContainerStatus = ContainerStatus.LOADED,
        PickupDepotId = dto.LoadingLocationId,
        DropoffDepotId = dto.ReturnDepotId,
        IsReusable = true,
        IsLinkedOrder = true,
        Status = OrderStatus.NEW
    };
    
    await _orderRepository.CreateAsync(gateOutOrder);
    await _orderRepository.CreateAsync(gateInOrder);
    
    // Link them
    gateOutOrder.LinkedOrderId = gateInOrder.Id;
    gateInOrder.LinkedOrderId = gateOutOrder.Id;
    
    await _orderRepository.UpdateAsync(gateOutOrder);
    await _orderRepository.UpdateAsync(gateInOrder);
    
    return (gateOutOrder, gateInOrder);
}
```

### 5.5 Driver Reassignment

```csharp
public async Task ReassignDriver(Guid orderId, Guid newDriverId, string reason)
{
    var order = await _orderRepository.GetByIdAsync(orderId);
    var assignment = await _assignmentRepository.GetByOrderIdAsync(orderId);
    
    // Only allow if not yet in progress
    if (order.Status >= OrderStatus.IN_PROGRESS)
        throw new InvalidOperationException(
            "Cannot reassign driver for order in progress");
    
    assignment.PreviousDriverId = assignment.DriverId;
    assignment.DriverId = newDriverId;
    assignment.ReassignedAt = DateTime.UtcNow;
    assignment.ReassignmentReason = reason;
    
    await _assignmentRepository.UpdateAsync(assignment);
    await _eventBus.PublishAsync(
        new DriverReassignedEvent(orderId, newDriverId, reason));
}
```

### 5.6 Dispute Resolution

```csharp
public async Task<Dispute> RaiseDispute(RaiseDisputeDto dto)
{
    var dispute = new Dispute
    {
        OrderId = dto.OrderId,
        RaisedBy = dto.UserId,
        AgainstParty = dto.AgainstPartyId,
        Reason = dto.Reason,
        Description = dto.Description,
        Evidence = dto.EvidenceUrls,
        Status = DisputeStatus.OPEN,
        CreatedAt = DateTime.UtcNow
    };
    
    await _disputeRepository.CreateAsync(dispute);
    await _eventBus.PublishAsync(new DisputeRaisedEvent(dispute.Id));
    
    // Notify admin
    await _notificationService.NotifyAdminsAboutDispute(dispute.Id);
    
    return dispute;
}

public async Task ResolveDispute(Guid disputeId, Guid adminId, string resolution)
{
    var dispute = await _disputeRepository.GetByIdAsync(disputeId);
    
    dispute.Status = DisputeStatus.RESOLVED;
    dispute.ResolvedBy = adminId;
    dispute.Resolution = resolution;
    dispute.ResolvedAt = DateTime.UtcNow;
    
    await _disputeRepository.UpdateAsync(dispute);
    await _eventBus.PublishAsync(new DisputeResolvedEvent(disputeId));
}
```

### 5.7 Batch GPS Location Upload

```csharp
public async Task UploadLocationBatch(List<LocationDto> locations)
{
    var locationRecords = locations.Select(loc => new LocationHistory
    {
        OrderId = loc.OrderId,
        DriverId = loc.DriverId,
        Latitude = loc.Latitude,
        Longitude = loc.Longitude,
        Speed = loc.Speed,
        Accuracy = loc.Accuracy,
        RecordedAt = loc.RecordedAt,
        UploadedAt = DateTime.UtcNow,
        IsBatch = true
    }).ToList();
    
    await _locationRepository.BulkInsertAsync(locationRecords);
    
    // Update latest location for each order
    var groupedByOrder = locations.GroupBy(l => l.OrderId);
    foreach (var group in groupedByOrder)
    {
        var latest = group.OrderByDescending(l => l.RecordedAt).First();
        await _trackingHub.Clients.Group($"order_{group.Key}")
            .SendAsync("LocationUpdated", latest);
    }
}
```

---

## 6. Domain Events

```csharp
OrderCreatedEvent(OrderId, ShipperId)
BiddingOpenedEvent(OrderId)
BidPlacedEvent(BidId, OrderId, CarrierId, BidPrice)
OrderAwardedEvent(OrderId, WinningBidId, CarrierId)
OrderCompletedEvent(OrderId)
PaymentReceivedEvent(InvoiceId, Amount)
```

---

## 7. Security

### RBAC Permissions
```csharp
SHIPPER:  order:create, order:view, order:update
CARRIER:  bid:create, bid:view, order:view
DRIVER:   gate:checkin, gate:checkout, order:view
DEPOT:    container:inspect, gate:manage
ADMIN:    admin:manage_users, admin:view_audit_logs
```

### Audit Logging
- Log tất cả state transitions
- Log tất cả payment transactions
- Log user actions (IP, UserAgent)

---

## 8. Real-time Features (SignalR)

```csharp
// TrackingHub
UpdateLocation(orderId, lat, lng)      // Driver gửi GPS
OnBidPlaced(orderId, bidInfo)          // Notify shipper về bid mới
OnOrderStatusChanged(orderId, status)   // Notify về thay đổi trạng thái
```

---

## 9. Performance Optimization

### Caching (Redis)
- Depot information (24h TTL)
- User profiles (1h TTL)
- Container inventory (30min TTL)

### Database Indexes
```sql
CREATE INDEX idx_orders_status ON Orders(Status);
CREATE INDEX idx_orders_shipper ON Orders(ShipperId);
CREATE INDEX idx_bids_order ON Bids(OrderId);
CREATE INDEX idx_bids_carrier ON Bids(CarrierId);
```

---

## 10. Implementation Phases

### Phase 1: Foundation (Week 1-2)
- [ ] Setup Clean Architecture project structure
- [ ] Configure EF Core + PostgreSQL
- [ ] Implement User & Auth module (JWT)
- [ ] Setup RBAC authorization

### Phase 2: Core Bidding (Week 3-4)
- [ ] Implement Order & Bid entities
- [ ] Create bidding logic service
- [ ] Implement state machine
- [ ] Setup RabbitMQ event bus

### Phase 3: Order Execution (Week 5-6)
- [ ] Assignment & activation logic
- [ ] Gate in/out endpoints
- [ ] Real-time tracking (SignalR)
- [ ] Container inspection module

### Phase 4: Payments (Week 7)
- [ ] Invoice generation
- [ ] Payment processing
- [ ] Transaction history

### Phase 5: Admin & Monitoring (Week 8)
- [ ] Admin dashboard APIs
- [ ] Audit logging system
- [ ] Performance optimization
- [ ] Load testing

---

## 11. Testing Strategy

### Unit Tests
- Bidding logic (winner selection)
- State machine transitions
- Business rule validations

### Integration Tests
- API endpoints
- Database operations
- Event publishing/handling

### Load Tests
- 1000 concurrent bids
- 100 real-time tracking connections
- Payment processing under load

---

## 12. Important Notes

> [!IMPORTANT]
> - Tất cả state transitions phải qua State Machine validation
> - Mọi actions phải có Audit Log
> - Bidding logic xét: Giá + Uy tín + Thời gian

> [!WARNING]
> - Giá trúng thầu lock sau khi chọn winner
> - Gate in/out phải có signature + timestamp photo
> - Không cho phép state transition ngược (trừ cancel)

> [!CAUTION]
> - Payment transactions cần ACID compliance
> - Real-time tracking cần rate limiting
> - File uploads cần virus scanning
