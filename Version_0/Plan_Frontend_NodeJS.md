# Frontend Plan - Container Logistics Marketplace (Node.js / React)

## 1. Technology Stack

- **Framework**: React 18 + Next.js 14
- **Language**: TypeScript
- **State Management**: Redux Toolkit + RTK Query
- **UI Framework**: Material-UI (MUI) / Ant Design
- **Maps**: Google Maps API / Mapbox
- **Real-time**: Socket.io-client (SignalR client)
- **Forms**: React Hook Form + Yup validation
- **Charts**: Recharts / Chart.js
- **Date/Time**: Day.js
- **Notifications**: React-Toastify

---

## 2. Project Structure

```
src/
├── app/                      # Next.js App Router
│   ├── (auth)/
│   │   ├── login/
│   │   └── register/
│   ├── (dashboard)/
│   │   ├── orders/
│   │   ├── bids/
│   │   ├── tracking/
│   │   └── payments/
│   └── layout.tsx
├── components/
│   ├── layout/              # Layout components
│   ├── orders/              # Order components
│   ├── bids/                # Bidding components
│   ├── tracking/            # Tracking map
│   └── common/              # Shared components
├── store/                   # Redux store
│   ├── slices/
│   └── api/                 # RTK Query API
├── hooks/                   # Custom hooks
├── utils/                   # Utilities
├── types/                   # TypeScript types
└── services/                # API services
```

---

## 3. User Roles & Dashboards

### 3.1 Shipper Dashboard
**Features:**
- Tạo đơn đấu thầu vận chuyển
- Xem danh sách bids
- Chọn người thắng thầu
- Theo dõi tiến độ real-time
- Xem lịch sử đơn hàng
- Thanh toán hóa đơn

**Pages:**
- `/shipper/orders` - Danh sách đơn
- `/shipper/orders/new` - Tạo đơn mới
- `/shipper/orders/new-reusable` - Tạo cặp đơn reuse
- `/shipper/orders/:id` - Chi tiết đơn & bids
- `/shipper/tracking/:id` - Theo dõi real-time
- `/shipper/payments` - Hóa đơn & thanh toán
- `/shipper/disputes` - Tranh chấp của tôi

### 3.2 Carrier Dashboard
**Features:**
- Xem đơn đang mở thầu
- Báo giá (bidding)
- Quản lý giá thầu đã đặt
- Phân công tài xế
- Theo dõi đơn đang thực hiện
- Xem doanh thu

**Pages:**
- `/carrier/marketplace` - Sàn đấu thầu
- `/carrier/my-bids` - Giá thầu của tôi
- `/carrier/active-orders` - Đơn đang thực hiện
- `/carrier/drivers` - Quản lý tài xế
- `/carrier/vehicles` - Quản lý xe
- `/carrier/disputes` - Tranh chấp

### 3.3 Driver App
**Features:**
- Nhận thông báo đơn mới
- Kích hoạt đơn
- Check-in tại depot (Gate in/out)
- Chụp ảnh container
- Cập nhật vị trí real-time
- Xác nhận hoàn tất

**Pages:**
- `/driver/assignments` - Đơn được phân công
- `/driver/active` - Đơn đang thực hiện
- `/driver/gate-in` - Gate in
- `/driver/gate-out` - Gate out
- `/driver/history` - Lịch sử vận chuyển

### 3.4 Depot Dashboard
**Features:**
- Quản lý container inventory
- Gate in/out management
- Giám định container
- Xác nhận EIR

**Pages:**
- `/depot/containers` - Danh sách container
- `/depot/gate` - Gate transactions
- `/depot/inspections` - Giám định

### 3.5 Admin Dashboard
**Features:**
- Quản lý users
- Duyệt KYC
- Xem audit logs
- Thống kê hệ thống
- Xử lý tranh chấp

**Pages:**
- `/admin/users` - Quản lý người dùng
- `/admin/kyc` - Duyệt KYC
- `/admin/orders` - Quản lý đơn hàng
- `/admin/analytics` - Thống kê
- `/admin/audit-logs` - Audit logs

---

## 4. Core Components

### 4.1 Order Creation Form (Shipper)

```tsx
<OrderCreationForm>
  <ContainerInfo>
    - Container Number
    - Container Type (20FT, 40FT, 40HC)
    - Container Status (EMPTY, LOADED)
  </ContainerInfo>
  
  <LocationInfo>
    - Pickup Depot (dropdown)
    - Dropoff Depot (dropdown)
    - Pickup Date/Time
    - Dropoff Date/Time
  </LocationInfo>
  
  <BiddingSettings>
    - Bidding Start Time
    - Bidding End Time
    - Estimated Price (optional)
    - Special Requirements (textarea)
  </BiddingSettings>
  
  <ActionButtons>
    - Preview
    - Submit
  </ActionButtons>
</OrderCreationForm>
```

### 4.1.2 Reusable Order Form (Shipper)

```tsx
<ReusableOrderCreationForm>
  <ContainerInfo>
    - Container Number
    - Container Type (20FT, 40FT, 40HC)
  </ContainerInfo>
  
  <Journey>
    - Empty Depot (Gate Out từ đây)
    - Loading Location (Đi đóng hàng)
    - Return Depot (Gate In vào đây)
  </Journey>
  
  <DateTime>
    - Pickup Date/Time
    - Loading Deadline
    - Return Date/Time
  </DateTime>
  
  <BiddingSettings>
    - Bidding Start/End Time
    - Apply to both orders (checkbox)
  </BiddingSettings>
  
  <OrderPreview>
    - Order 1: GATE_OUT (Empty)
    - Order 2: GATE_IN (Loaded)
    - Linked indicator
  </OrderPreview>
  
  <ActionButtons>
    - Submit Reusable Pair
  </ActionButtons>
</ReusableOrderCreationForm>
```

### 4.1.3 Order Cancellation Modal

```tsx
<CancellationModal>
  <OrderSummary>
    - Order code
    - Current status
  </OrderSummary>
  
  <PenaltyCalculation>
    {order.status === 'NEW' || 'BIDDING' || 'QUOTED' ? (
      <Alert severity="success">
        Miễn phí hủy đơn
      </Alert>
    ) : order.status === 'ACCEPTED' || 'ASSIGNED_DRIVER' ? (
      <Alert severity="warning">
        Phí phạt: {winningBid * 0.1} VNĐ (10%)
        Hoàn lại: {winningBid * 0.9} VNĐ
      </Alert>
    ) : (
      <Alert severity="error">
        Không thể hủy đơn đang thực hiện.
        Vui lòng tạo tranh chấp.
      </Alert>
    )}
  </PenaltyCalculation>
  
  <CancellationReason>
    <Select>
      - Thay đổi kế hoạch
      - Tìm được giá tốt hơn
      - Lỗi nhập liệu
      - Khác (nhập lý do)
    </Select>
  </CancellationReason>
  
  <Actions>
    - Confirm Cancel
    - Go Back
  </Actions>
</CancellationModal>
```

### 4.2 Bidding Marketplace (Carrier)

```tsx
<BiddingMarketplace>
  <Filters>
    - Container Type
    - Route (Pickup → Dropoff)
    - Price Range
    - Bidding Deadline
  </Filters>
  
  <OrderCard>
    - Order Code
    - Container Info
    - Route map preview
    - Current lowest bid
    - Time remaining
    - "Place Bid" button
  </OrderCard>
  
  <BidModal>
    - Your bid price
    - Estimated delivery time
    - Message to shipper
    - Submit bid
  </BidModal>
</BiddingMarketplace>
```

### 4.2.2 Update Bid Modal

```tsx
<UpdateBidModal>
  <CurrentBid>
    - Your current bid: {currentPrice}
    - Rank: #{rank} / {totalBids}
    - Updates remaining: {3 - updateCount}
  </CurrentBid>
  
  <NewBidPrice>
    <Input
      label="New bid price"
      type="number"
      validation={newPrice < currentPrice}
      helperText="Must be lower than current bid"
    />
  </NewBidPrice>
  
  <PriceComparison>
    - Current lowest: {lowestBid}
    - Your new position: Estimated #{newRank}
  </PriceComparison>
  
  <Actions>
    - Update Bid
    - Cancel
  </Actions>
</UpdateBidModal>
```

### 4.3 Order Detail & Bids (Shipper)

```tsx
<OrderDetailPage>
  <OrderSummary>
    - Order info
    - Status badge
    - Container details
    - Route info
  </OrderSummary>
  
  <BidsTable>
    Columns:
    - Carrier name
    - Reputation score (⭐)
    - Bid price
    - Estimated time
    - Bid time
    - Actions (Select winner)
    
    Sort by: Price ↓, Reputation ↑, Time ↑
  </BidsTable>
  
  <BidComparison>
    - Chart comparing bids
    - Carrier ratings
  </BidComparison>
</OrderDetailPage>
```

### 4.3.2 Bidding Auto-Close Notification

```tsx
<BiddingClosedNotification priority="HIGH">
  <Alert severity="info">
    <AlertTitle>Đấu thầu đã đóng tự động</AlertTitle>
    Đơn #{orderCode} đã đóng thầu lúc {biddingEndTime}
    <br/>
    Tổng số giá thầu: {totalBids}
    <br/>
    Giá thấp nhất: {lowestBid}
  </Alert>
  
  <QuickActions>
    - View All Bids
    - Select Winner Now
  </QuickActions>
</BiddingClosedNotification>
```

### 4.4 Real-time Tracking

```tsx
<TrackingPage>
  <TrackingMap>
    - Google Maps / Mapbox
    - Driver marker (real-time)
    - Route polyline
    - Pickup/Dropoff markers
    - ETA calculation
  </TrackingMap>
  
  <TrackingTimeline>
    - Order created ✓
    - Bidding closed ✓
    - Driver assigned ✓
    - Gate out ✓
    - In transit (live)
    - Gate in
    - Completed
  </TrackingTimeline>
  
  <LiveUpdates>
    - Current location
    - Speed
    - Last updated time
    - Driver info
  </LiveUpdates>
</TrackingPage>
```

### 4.5 Driver Check-in/Check-out

```tsx
<GateCheckInOut>
  <ContainerPhotoCapture>
    - Camera component
    - Multiple angles
    - Damage detection
    - Upload to server
  </ContainerPhotoCapture>
  
  <EIRForm>
    - Container number (auto-filled)
    - Seal number
    - Condition checkbox
    - Driver signature
    - Timestamp
  </EIRForm>
  
  <LocationVerification>
    - GPS coordinates
    - Verify at depot
  </LocationVerification>
</GateCheckInOut>
```

### 4.6 Payment & Invoice

```tsx
<PaymentPage>
  <InvoiceList>
    - Invoice number
    - Order code
    - Amount
    - Status (Pending, Paid, Overdue)
    - Due date
    - Pay button
  </InvoiceList>
  
  <InvoiceDetail>
    - Base amount (winning bid)
    - Surcharges
    - Total amount
    - Payment history
  </InvoiceDetail>
  
  <PaymentMethods>
    - Bank transfer
    - E-wallet
    - Cash (confirm offline)
  </PaymentMethods>
</PaymentPage>
```

### 4.7 Dispute Management

```tsx
<DisputeRaisingForm>
  <OrderInfo>
    - Order code
    - Current status
    - Involved parties
  </OrderInfo>
  
  <DisputeDetails>
    <Select label="Lý do tranh chấp">
      - Container damaged
      - Delivery delay
      - Wrong location
      - Payment issue
      - Other
    </Select>
    
    <Textarea
      label="Mô tả chi tiết"
      rows={5}
      required
    />
    
    <FileUpload
      label="Bằng chứng (photos/documents)"
      multiple
      accept="image/*,application/pdf"
    />
  </DisputeDetails>
  
  <AgainstParty>
    <Select>
      - Shipper
      - Carrier
      - Driver
      - Depot
    </Select>
  </AgainstParty>
  
  <Actions>
    - Submit Dispute
    - Cancel
  </Actions>
</DisputeRaisingForm>

<DisputeListPage>
  <DisputeCard>
    - Dispute ID
    - Order code
    - Raised by
    - Reason
    - Status badge (OPEN, INVESTIGATING, RESOLVED)
    - Created date
    - Action: View Details
  </DisputeCard>
</DisputeListPage>

<DisputeDetailPage>
  <DisputeTimeline>
    - Dispute raised
    - Admin investigating
    - Evidence submitted
    - Resolution provided
  </DisputeTimeline>
  
  <Evidence>
    - Photo gallery
    - Document links
  </Evidence>
  
  <Resolution (if resolved)>
    - Admin decision
    - Compensation/Penalty
    - Final remarks
  </Resolution>
</DisputeDetailPage>
```

### 4.8 Driver Reassignment (Carrier)

```tsx
<DriverReassignmentModal>
  <CurrentAssignment>
    - Current driver: {driverName}
    - Assigned at: {assignedTime}
    - Status: {orderStatus}
  </CurrentAssignment>
  
  <NewDriverSelection>
    <Select
      label="Chọn tài xế mới"
      options={availableDrivers}
      filterBy={['name', 'licenseNumber', 'rating']}
    >
      {driver => (
        <DriverOption>
          - {driver.name}
          - License: {driver.licenseNumber}
          - Rating: ⭐ {driver.rating}
          - Status: {driver.status}
        </DriverOption>
      )}
    </Select>
  </NewDriverSelection>
  
  <ReassignmentReason>
    <Select>
      - Driver unavailable
      - Vehicle maintenance
      - Emergency
      - Better suited driver
      - Other (specify)
    </Select>
  </ReassignmentReason>
  
  <WarningMessage>
    {orderStatus >= 'IN_PROGRESS' ? (
      <Alert severity="error">
        Không thể đổi tài xế khi đơn đang thực hiện
      </Alert>
    ) : null}
  </WarningMessage>
  
  <Actions>
    - Confirm Reassignment
    - Cancel
  </Actions>
</DriverReassignmentModal>
```

### 4.9 Priority Notifications UI

```tsx
<NotificationCenter>
  <NotificationBadge count={unreadCount} showZero={false} />
  
  <NotificationList>
    {notifications.map(notif => (
      <NotificationItem priority={notif.priority}>
        {/* Styling based on priority */}
        <Icon color={
          priority === 'URGENT' ? 'error' :
          priority === 'HIGH' ? 'warning' :
          priority === 'MEDIUM' ? 'info' : 'default'
        } />
        
        <Content>
          <Title>{notif.title}</Title>
          <Message>{notif.message}</Message>
          <Time>{formatTimeAgo(notif.createdAt)}</Time>
        </Content>
        
        {!notif.isRead && <Badge variant="dot" color="primary" />}
        
        {/* Sound alert for URGENT */}
        {notif.priority === 'URGENT' && (
          <SoundEffect src="/sounds/urgent-alert.mp3" />
        )}
      </NotificationItem>
    ))}
  </NotificationList>
  
  <QuickActions>
    - Mark all as read
    - Clear all
    - Notification settings
  </QuickActions>
</NotificationCenter>

<NotificationSound>
  {/* Play different sounds based on priority */}
  URGENT: urgent-alert.mp3 (loud beep)
  HIGH: high-priority.mp3 (notification chime)
  MEDIUM: medium-tone.mp3 (soft ping)
  LOW: No sound
</NotificationSound>
```

### 4.10 Offline GPS Tracking (Driver)

```tsx
<OfflineGPSTracker>
  {/* Location queue in IndexedDB */}
  <LocationQueue>
    - Store locations locally when offline
    - Auto-sync when online
    - Show sync status
  </LocationQueue>
  
  <ConnectionStatus>
    {isOnline ? (
      <Chip
        label="Online - Syncing"
        color="success"
        icon={<WifiIcon />}
      />
    ) : (
      <Chip
        label={`Offline - ${queuedLocations} locations queued`}
        color="warning"
        icon={<WifiOffIcon />}
      />
    )}
  </ConnectionStatus>
  
  <SyncIndicator>
    {isSyncing && (
      <LinearProgress>
        Uploading {syncProgress}/{queuedLocations} locations...
      </LinearProgress>
    )}
  </SyncIndicator>
</OfflineGPSTracker>

// Implementation
const useOfflineGPS = () => {
  const [locationQueue, setLocationQueue] = useState([]);
  const isOnline = useOnlineStatus();
  
  // Capture location every 5 seconds
  useInterval(() => {
    navigator.geolocation.getCurrentPosition((pos) => {
      const location = {
        orderId,
        lat: pos.coords.latitude,
        lng: pos.coords.longitude,
        speed: pos.coords.speed,
        accuracy: pos.coords.accuracy,
        recordedAt: new Date().toISOString()
      };
      
      if (isOnline) {
        // Send immediately
        uploadLocation(location);
      } else {
        // Queue in IndexedDB
        queueLocation(location);
      }
    });
  }, 5000);
  
  // Auto-sync when online
  useEffect(() => {
    if (isOnline && locationQueue.length > 0) {
      uploadLocationBatch(locationQueue);
    }
  }, [isOnline]);
};
```

###
```

---

## 5. State Management (Redux)

### 5.1 Redux Slices

```typescript
// authSlice
{
  user: User | null,
  token: string | null,
  role: UserRole,
  isAuthenticated: boolean
}

// ordersSlice
{
  orders: Order[],
  currentOrder: Order | null,
  filters: OrderFilters,
  pagination: Pagination
}

// bidsSlice
{
  bids: Bid[],
  myBids: Bid[],
  activeBidModal: boolean
}

// trackingSlice
{
  liveOrders: Map<orderId, LocationData>,
  selectedOrderId: string | null
}

// notificationSlice
{
  notifications: Notification[],
  unreadCount: number
}
```

### 5.2 RTK Query API

```typescript
// API endpoints
ordersApi.endpoints = {
  getOrders: query<Order[]>(),
  getOrderById: query<Order, id>(),
  createOrder: mutation<Order, CreateOrderDto>(),
  updateOrder: mutation<Order, UpdateOrderDto>(),
  
  getBidsByOrder: query<Bid[], orderId>(),
  placeBid: mutation<Bid, PlaceBidDto>(),
  awardBid: mutation<void, { orderId, bidId }>()
}

invoicesApi.endpoints = {
  getInvoices: query<Invoice[]>(),
  payInvoice: mutation<void, { invoiceId, paymentMethod }>()
}
```

---

## 6. Real-time Features (Socket.io)

```typescript
// Socket.io events
const socket = io('ws://localhost:5000');

// Subscribe to order updates
socket.on(`order:${orderId}:updated`, (data) => {
  dispatch(updateOrderStatus(data));
  showNotification('Order status updated');
});

// Subscribe to new bids
socket.on(`order:${orderId}:newBid`, (bid) => {
  dispatch(addBid(bid));
  playSound('newBid.mp3');
});

// Real-time location
socket.on(`order:${orderId}:location`, (location) => {
  dispatch(updateDriverLocation(location));
});

// Emit location (for drivers)
useInterval(() => {
  navigator.geolocation.getCurrentPosition((pos) => {
    socket.emit('driver:updateLocation', {
      orderId,
      lat: pos.coords.latitude,
      lng: pos.coords.longitude
    });
  });
}, 5000); // Every 5 seconds
```

---

## 7. Forms & Validation

```typescript
// Order creation validation
const orderSchema = yup.object({
  containerNumber: yup.string().required().matches(/^[A-Z]{4}[0-9]{7}$/),
  containerType: yup.string().oneOf(['20FT', '40FT', '40HC']).required(),
  pickupDepotId: yup.string().uuid().required(),
  dropoffDepotId: yup.string().uuid().required(),
  pickupDate: yup.date().min(new Date()).required(),
  biddingEndTime: yup.date().min(yup.ref('biddingStartTime')).required()
});

// Bid validation
const bidSchema = yup.object({
  bidPrice: yup.number().positive().required(),
  estimatedTime: yup.number().positive(),
  message: yup.string().max(500)
});
```

---

## 8. UI/UX Flows

### 8.1 Shipper Flow - Tạo đơn đấu thầu

```
1. Login → Shipper Dashboard
2. Click "Tạo đơn mới"
3. Fill form: Container info + Route + Bidding time
4. Preview đơn
5. Submit → Order created
6. Redirect to Order Detail page
7. Wait for bids (real-time notifications)
8. Review bids table
9. Select winner
10. Confirm selection
11. Order moves to "ACCEPTED" status
12. Track order progress
```

### 8.2 Carrier Flow - Báo giá & nhận đơn

```
1. Login → Carrier Dashboard
2. Browse "Marketplace" (đơn đang mở thầu)
3. Filter by route, container type
4. Click "Place Bid" on order
5. Enter bid price + estimated time
6. Submit bid
7. Wait for shipper to select winner
8. Receive notification "Bid accepted!"
9. Assign driver to order
10. Driver activates order
11. Monitor progress
```

### 8.3 Driver Flow - Thực hiện vận chuyển

```
1. Receive assignment notification
2. View order details
3. Navigate to pickup depot
4. Click "Gate Out"
5. Capture container photos (4 sides + seal)
6. Sign EIR
7. Start journey (GPS tracking enabled)
8. Navigate to dropoff depot
9. Click "Gate In"
10. Capture arrival photos
11. Sign EIR
12. Complete order
```

---

## 9. Mobile Responsiveness

### 9.1 Breakpoints
```css
xs: 0-599px      (Mobile)
sm: 600-959px    (Tablet)
md: 960-1279px   (Desktop)
lg: 1280-1919px  (Large Desktop)
xl: 1920px+      (Extra Large)
```

### 9.2 Mobile-first Components
- Bottom navigation for driver app
- Swipeable order cards
- Mobile-optimized forms
- Touch-friendly map controls
- Camera integration for photo capture

---

## 10. Performance Optimization

### 10.1 Code Splitting
```typescript
// Lazy load pages
const OrderDetailPage = lazy(() => import('@/app/orders/[id]'));
const TrackingPage = lazy(() => import('@/app/tracking/[id]'));
```

### 10.2 Caching
- API responses cached with RTK Query (30s - 5min TTL)
- Images cached with service worker
- Static data (depots, container types) cached locally

### 10.3 Virtual Scrolling
- Use `react-window` for large lists (orders, bids)

---

## 11. Security

### 11.1 Authentication
```typescript
// JWT token stored in httpOnly cookie
// Refresh token rotation
// Auto logout on token expiry

// Protected routes
<ProtectedRoute allowedRoles={['SHIPPER']}>
  <ShipperDashboard />
</ProtectedRoute>
```

### 11.2 Input Sanitization
- XSS protection with DOMPurify
- SQL injection prevented by parameterized queries (backend)

---

## 12. Implementation Phases

### Phase 1: Foundation (Week 1-2)
- [ ] Setup Next.js + TypeScript project
- [ ] Configure Redux Toolkit + RTK Query
- [ ] Setup authentication flow (login, register)
- [ ] Create base layouts for each role
- [ ] Setup routing

### Phase 2: Order Management (Week 3-4)
- [ ] Shipper: Create order form
- [ ] Shipper: Order list & detail pages
- [ ] Carrier: Marketplace view
- [ ] Carrier: Place bid modal
- [ ] Shipper: Bids table & select winner

### Phase 3: Real-time Tracking (Week 5)
- [ ] Integrate Google Maps / Mapbox
- [ ] Setup Socket.io client
- [ ] Real-time location updates
- [ ] Tracking timeline component
- [ ] ETA calculation

### Phase 4: Driver App (Week 6)
- [ ] Driver assignment view
- [ ] Gate in/out forms
- [ ] Camera integration
- [ ] Photo upload
- [ ] EIR signature component

### Phase 5: Payments (Week 7)
- [ ] Invoice list & detail
- [ ] Payment integration
- [ ] Transaction history
- [ ] Payment status updates

### Phase 6: Admin & Polish (Week 8)
- [ ] Admin dashboard
- [ ] User management
- [ ] KYC approval
- [ ] Analytics charts
- [ ] Mobile optimization
- [ ] Performance tuning

---

## 13. Testing Strategy

### Unit Tests (Jest + React Testing Library)
- Component rendering
- Form validation
- Redux actions/reducers

### Integration Tests
- API integration with RTK Query
- Socket.io event handling
- Navigation flows

### E2E Tests (Playwright)
- Complete user journey: Create order → Bid → Award → Track → Complete
- Payment flow
- Driver check-in/out

---

## 14. Important Notes

> [!IMPORTANT]
> - Tất cả real-time updates phải có fallback polling (mỗi 10s)
> - Form validation phải consistent với backend
> - Images phải compress trước khi upload (max 2MB)

> [!WARNING]
> - Token expiry phải handle gracefully (auto refresh)
> - Socket disconnection phải auto reconnect
> - GPS location cần user permission trước

> [!CAUTION]
> - Không lưu sensitive data trong localStorage
> - Camera photos cần EXIF metadata (timestamp, GPS)
> - Payment screens cần extra security (no screenshots on mobile)

---

**Document này là nền tảng để:**
- Implement từng module UI theo phase
- Setup CI/CD cho frontend
- Deploy lên Vercel / Netlify
- Tích hợp với Backend API
