# Apps to Analyze

Danh sách apps để thực hành Reverse Engineering và phân tích

---

## Tier 1: Super Apps (Complex Flows)

### Shopee
**Phân tích:**
- Checkout flow (Add to cart → Checkout → Payment)
- Search & Filter system
- Flash sale countdown
- Gamification elements

**Học được:**
- Complex e-commerce logic
- Real-time updates
- Payment integration

---

### Grab
**Phân tích:**
- Booking flow (Pickup → Destination → Confirm)
- Real-time driver tracking
- Multi-service navigation (Ride, Food, Mart)
- Payment methods

**Học được:**
- Location-based features
- Real-time data sync
- Multi-service architecture

---

### Gojek
**Phân tích:**
- Similar to Grab
- Paylater feature
- Rewards system

**Học được:**
- Financial features
- Loyalty programs

---

## Tier 2: B2B/SaaS Products

### Slack
**Phân tích:**
- Channel organization
- Message threading
- File sharing
- Search functionality

**Học được:**
- Real-time messaging
- Workspace organization
- Notification system

---

### Notion
**Phân tích:**
- Block-based editing
- Database views
- Template system
- Collaboration features

**Học được:**
- Flexible data models
- Real-time collaboration
- Block architecture

---

### Figma
**Phân tích:**
- Canvas navigation
- Real-time collaboration
- Component system
- Plugin architecture

**Học được:**
- Real-time sync
- Complex interactions
- Design systems

---

## Tier 3: Clean Design (UI/UX Reference)

### Apple Apps (iOS built-in)
**Apps:** Settings, Notes, Reminders, Health

**Phân tích:**
- Navigation patterns
- Form design
- System integration
- Accessibility

**Học được:**
- iOS Human Interface Guidelines
- Clean UI patterns
- Accessibility best practices

---

### Linear
**Website:** https://linear.app

**Phân tích:**
- Issue tracking
- Keyboard shortcuts
- Speed & performance
- Team collaboration

**Học được:**
- Keyboard-first design
- Performance optimization
- Minimal UI

---

### Things 3
**Platform:** macOS, iOS

**Phân tích:**
- Task management
- GTD methodology
- Clean interactions
- Sync system

**Học được:**
- Task management UX
- Simple yet powerful
- Cross-platform sync

---

## Tier 4: Social/Media

### Facebook
**Phân tích:**
- News feed algorithm
- Reaction system
- Story feature
- Marketplace

**Học được:**
- Infinite scroll
- Real-time updates
- Complex feed logic

---

### Instagram
**Phân tích:**
- Story feature
- Reels
- Shopping integration
- DM system

**Học được:**
- Media-heavy features
- Short-form video
- Social commerce

---

### TikTok
**Phân tích:**
- Video feed
- Recommendation system
- Creator tools
- Sound/music integration

**Học được:**
- Algorithmic feed
- Video player UX
- Content creation tools

---

## Exercise Suggestions

### Week 1: Consumer Apps
- Day 1: Shopee - Product Detail Page
- Day 2: Grab - Booking Flow
- Day 3: Facebook - News Feed

### Week 2: Productivity Apps
- Day 1: Slack - Message Thread
- Day 2: Notion - Block Editor
- Day 3: Linear - Issue View

### Week 3: Design Reference
- Day 1: iOS Settings
- Day 2: Things 3 - Task View
- Day 3: Linear - Keyboard Shortcuts

### Week 4: Complex Analysis
- Full flow analysis: Shopee Checkout (all screens)
- Compare: Grab vs Gojek booking flows

---

## Analysis Framework

Cho mỗi app analyzed, điền:

```markdown
## [App Name] - [Feature/Screen]

### What I See
- Layout: ...
- Interactions: ...
- Data displayed: ...

### FE vs BE
- FE handles: ...
- BE handles: ...
- API calls (guessed): ...

### Design Decisions
- Why this layout: ...
- Why this flow: ...
- Trade-offs: ...

### What I'd Change
- Improvement 1: ...
- Improvement 2: ...

### Apply to My Work
- Pattern to use: ...
- Insight gained: ...
```

---

## Resources

### Design Systems
- Apple HIG: https://developer.apple.com/design/human-interface-guidelines/
- Material Design: https://material.io
- Tailwind UI: https://tailwindui.com

### Case Studies
- Refactoring UI: https://refactoringui.com
- Laws of UX: https://lawsofux.com

### Videos
- Figma YouTube channel
- Linear blog: https://linear.app/blog