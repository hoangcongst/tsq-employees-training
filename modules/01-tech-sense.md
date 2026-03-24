# Module 1: Tech Sense

**Thời lượng:** 1 tuần (5 ngày học)
**Mentor Session:** 2 buổi (1 giờ/buổi)
**Mục tiêu:** Hiểu cơ bản về Tech architecture và có "sense" khi nhìn sản phẩm

---

## 📅 Week Schedule

| Day | Topic | Duration | Deliverable |
|-----|-------|----------|-------------|
| 1 | Frontend vs Backend Basics | 2h | Quiz + Notes |
| 2 | API & Data Flow | 2h | API analysis report |
| 3 | Database Fundamentals | 1.5h | DB schema sketch |
| 4 | Mental Models | 1.5h | Apply to 1 feature |
| 5 | Review & Assessment | 1h | Complete assessment |

**Total self-study:** 8 giờ
**Mentor sessions:** 2 giờ

---

## Day 1: Frontend vs Backend Basics (2 giờ)

### 📖 Content to Read (45 phút)

#### 1.1 What is Frontend?

**Định nghĩa:** Frontend là phần giao diện mà người dùng nhìn thấy và tương tác trực tiếp.

**Ví dụ:**
- Website bạn đang xem
- Mobile app (Shopee, Grab)
- Desktop application

**Frontend làm gì?**
- Hiển thị nội dung (text, hình ảnh, video)
- Xử lý tương tác người dùng (click, scroll, type)
- Validate input cơ bản (email đúng format?)
- Animation và hiệu ứng

**Công nghệ phổ biến:**
- HTML: Cấu trúc trang web
- CSS: Màu sắc, layout
- JavaScript: Logic tương tác
- React, Vue, Angular: Framework phổ biến

---

#### 1.2 What is Backend?

**Định nghĩa:** Backend là phần "bộ não" của ứng dụng, xử lý logic nghiệp vụ và dữ liệu, chạy trên server.

**Ví dụ:**
- Khi login → Backend kiểm tra password có đúng không
- Khi mua hàng → Backend tính giá, trừ tồn kho
- Khi tìm kiếm → Backend query database

**Backend làm gì?**
- Xử lý logic nghiệp vụ (business logic)
- Lưu và đọc dữ liệu từ Database
- Xác thực và phân quyền (authentication/authorization)
- Tích hợp với services khác (payment, email)

**Công nghệ phổ biến:**
- Node.js, Python, Java, Go, PHP
- Framework: Express, Django, Spring Boot

---

#### 1.3 Client-Server Model

```
┌─────────────────┐                    ┌─────────────────┐
│    CLIENT       │                    │    SERVER       │
│   (Frontend)    │                    │   (Backend)     │
├─────────────────┤                    ├─────────────────┤
│ • Browser       │  ─── Request ───>  │ • API Server    │
│ • Mobile App    │                    │ • Database      │
│ • Desktop App   │  <── Response ───  │ • File Storage  │
└─────────────────┘                    └─────────────────┘
```

**Flow:**
1. Client gửi **Request** (yêu cầu)
2. Server xử lý
3. Server trả về **Response** (phản hồi)

---

### 🎯 Quick Decision: FE or BE?

| Feature | FE hoặc BE? | Giải thích |
|---------|-------------|------------|
| Button đổi màu khi hover | **FE** | Hiệu ứng tức thì, không cần server |
| Kiểm tra password đúng | **BE** | Cần query database |
| Validation "Email phải có @" | **FE** | Check format, không cần server |
| Lưu đơn hàng vào hệ thống | **BE** | Ghi vào database |
| Loading spinner hiển thị | **FE** | UI state |
| Tính tổng tiền + thuế | **BE** | Nghiệp vụ quan trọng, cần chính xác |
| Error message "Network failed" | **FE** | Hiển thị thông báo |
| Kiểm tra user có quyền admin | **BE** | Bảo mật, phải check ở server |

---

### ✍️ Exercise Day 1 (1 giờ)

**Exercise 1.1: Classify Features**

Cho app **Shopee**, phân loại các feature sau là FE hay BE:

1. Hiển thị danh sách sản phẩm theo grid ___
2. Lọc sản phẩm theo giá (filter) ___
3. Thêm sản phẩm vào giỏ hàng ___
4. Animation khi thêm vào giỏ ___
5. Tính phí ship ___
6. Hiển thị thông báo "Đã thêm vào giỏ" ___
7. Apply mã giảm giá ___
8. Check mã giảm giá hợp lệ ___
9. Sort sản phẩm theo giá ___
10. Lưu lịch sử mua hàng ___

**Exercise 1.2: Draw a Simple Flow**

Vẽ flow cho feature "User đăng ký tài khoản":
```
User nhập thông tin
    ↓
[FE hay BE?] ______________
    ↓
[FE hay BE?] ______________
    ↓
[FE hay BE?] ______________
    ↓
User thấy thông báo thành công
```

**Exercise 1.3: Real-world Observation**

Mở **Shopee app hoặc web**, chọn 1 màn hình bất kỳ:
1. Chụp screenshot
2. Đánh dấu 3 element là FE
3. Đánh dấu 3 element cần BE

---

### 📚 Mentor Session 1 (Giữa tuần)

**Topics to discuss:**
1. Review exercises Day 1
2. Answer questions về FE/BE
3. Demo: Show DevTools Network tab
4. Q&A

**Preparation cho mentor:**
- Chuẩn bị 1 website để demo
- Show request/response trong DevTools
- Giải thích vai trò FE/BE trong company

---

## Day 2: API & Data Flow (2 giờ)

### 📖 Content to Read (45 phút)

#### 2.1 What is an API?

**API = Application Programming Interface**

**Định nghĩa đơn giản:** API là "người đưa thư" giúp các ứng dụng nói chuyện với nhau.

**Ví dụ thực tế:**
- Bạn gọi món ở nhà hàng → Người phục vụ là "API" → Bếp là Backend
- Bạn rút tiền ATM → ATM là "API" → Bank system là Backend

---

#### 2.2 RESTful API Basics

**HTTP Methods:**
| Method | Hành động | Ví dụ |
|--------|-----------|-------|
| GET | Lấy dữ liệu | Lấy danh sách users |
| POST | Tạo mới | Tạo user mới |
| PUT | Cập nhật toàn bộ | Update toàn bộ info user |
| PATCH | Cập nhật một phần | Đổi password |
| DELETE | Xóa | Xóa user |

**Endpoint Structure:**
```
https://api.example.com/v1/users
│                      │   │
│                      │   └── Resource (tài nguyên)
│                      └────── Version
└───────────────────────────── Base URL
```

**Ví dụ endpoints:**
- `GET /users` - Lấy danh sách users
- `GET /users/123` - Lấy user ID 123
- `POST /users` - Tạo user mới
- `PUT /users/123` - Update user ID 123
- `DELETE /users/123` - Xóa user ID 123

---

#### 2.3 Request & Response Structure

**Request Structure:**
```
POST /api/users HTTP/1.1
Host: api.example.com
Content-Type: application/json
Authorization: Bearer eyJhbGciOiJIUzI1NiIs...

{
  "name": "John Doe",
  "email": "john@example.com",
  "password": "secret123"
}
```

**Response Structure:**
```
HTTP/1.1 201 Created
Content-Type: application/json

{
  "id": 123,
  "name": "John Doe",
  "email": "john@example.com",
  "created_at": "2026-03-24T10:00:00Z"
}
```

---

#### 2.4 HTTP Status Codes

| Code Range | Nghĩa | Ví dụ |
|------------|-------|-------|
| **2xx** | Success | 200 OK, 201 Created |
| **3xx** | Redirect | 301 Moved Permanently |
| **4xx** | Client Error | 400 Bad Request, 401 Unauthorized, 404 Not Found |
| **5xx** | Server Error | 500 Internal Server Error |

**Codes cần nhớ:**
- **200 OK:** Request thành công
- **201 Created:** Tạo mới thành công
- **400 Bad Request:** Gửi sai data format
- **401 Unauthorized:** Chưa login hoặc token hết hạn
- **403 Forbidden:** Không có quyền
- **404 Not Found:** Không tìm thấy resource
- **500 Internal Server Error:** Lỗi server

---

#### 2.5 JSON Format

**JSON = JavaScript Object Notation**

**Cấu trúc:**
```json
{
  "key": "value",
  "number": 123,
  "boolean": true,
  "null_value": null,
  "array": [1, 2, 3],
  "object": {
    "nested_key": "nested_value"
  }
}
```

**Ví dụ response:**
```json
{
  "success": true,
  "data": {
    "user": {
      "id": 123,
      "name": "John Doe",
      "email": "john@example.com"
    }
  },
  "message": "User retrieved successfully"
}
```

---

### ✍️ Exercise Day 2 (1 giờ)

**Exercise 2.1: API Design**

Thiết kế API endpoints cho feature "Quản lý sản phẩm":
1. Lấy danh sách sản phẩm: `___ /products`
2. Lấy chi tiết sản phẩm ID 5: `___ /products/___`
3. Tạo sản phẩm mới: `___ /products`
4. Cập nhật sản phẩm ID 5: `___ /products/___`
5. Xóa sản phẩm ID 5: `___ /products/___`

**Exercise 2.2: Request/Response Analysis**

Cho API login, điền vào bảng:

Request:
```json
POST /api/auth/login
{
  "email": "user@test.com",
  "password": "123456"
}
```

Response (success):
```json
{
  "code": 200,
  "data": {
    "token": "abc123xyz",
    "user": {
      "id": 1,
      "name": "Test User"
    }
  }
}
```

| Question | Answer |
|----------|--------|
| HTTP Method? | |
| Endpoint? | |
| Request payload có những field nào? | |
| Response status code? | |
| Response có những field nào? | |

**Exercise 2.3: Status Code Matching**

Match status code với tình huống:

| Situation | Code |
|-----------|------|
| User cố gắng truy cập admin page nhưng là user thường | 403 |
| API endpoint không tồn tại | ___ |
| Login thành công | ___ |
| Gửi email không đúng format | ___ |
| Server database crash | ___ |

---

## Day 3: Database Fundamentals (1.5 giờ)

### 📖 Content to Read (30 phút)

#### 3.1 What is a Database?

**Định nghĩa:** Database là kho lưu trữ dữ liệu có tổ chức, cho phép lưu, tìm kiếm, và quản lý dữ liệu hiệu quả.

**Ví dụ:**
- Users table: Lưu thông tin người dùng
- Orders table: Lưu đơn hàng
- Products table: Lưu sản phẩm

---

#### 3.2 Relational Database (SQL)

**Concept:** Dữ liệu lưu trong các bảng (tables), có quan hệ với nhau.

**Ví dụ table:**
```
Users Table
┌────┬──────────┬─────────────────┬─────────────┐
│ id │ name     │ email           │ created_at  │
├────┼──────────┼─────────────────┼─────────────┤
│ 1  │ John     │ john@test.com   │ 2026-01-01  │
│ 2  │ Jane     │ jane@test.com   │ 2026-01-02  │
└────┴──────────┴─────────────────┴─────────────┘
```

**Popular databases:**
- MySQL
- PostgreSQL
- SQL Server
- Oracle

**Basic SQL:**
```sql
-- Lấy tất cả users
SELECT * FROM users;

-- Lấy user có id = 1
SELECT * FROM users WHERE id = 1;

-- Tạo user mới
INSERT INTO users (name, email) VALUES ('Bob', 'bob@test.com');

-- Cập nhật user
UPDATE users SET name = 'Robert' WHERE id = 3;

-- Xóa user
DELETE FROM users WHERE id = 3;
```

---

#### 3.3 NoSQL Database

**Concept:** Linh hoạt hơn, không cần cấu trúc bảng cố định.

**Types:**
- **Document:** MongoDB (lưu JSON-like documents)
- **Key-Value:** Redis (lưu key-value pairs)
- **Graph:** Neo4j (lưu relationships)

**Khi nào dùng NoSQL?**
- Data không có cấu trúc cố định
- Cần scale lớn
- Real-time data

---

#### 3.4 Relationships

**One-to-One:** 1 user có 1 passport
```
users ────── passports
```

**One-to-Many:** 1 user có nhiều orders
```
users ──────< orders
```

**Many-to-Many:** 1 student có nhiều courses, 1 course có nhiều students
```
students >─────< courses
    │
    └── enrollments (junction table)
```

---

### ✍️ Exercise Day 3 (1 giờ)

**Exercise 3.1: Design Tables**

Thiết kế tables cho e-commerce (Shopee-like):

1. **Users table:**
   - Columns cần có: ___
   - Primary key: ___

2. **Products table:**
   - Columns cần có: ___
   - Primary key: ___

3. **Orders table:**
   - Columns cần có: ___
   - Primary key: ___
   - Foreign keys: ___

**Exercise 3.2: SQL Practice**

Cho table `users`, viết SQL:

1. Lấy tất cả users:
```sql
___
```

2. Lấy user có email = "test@example.com":
```sql
___
```

3. Tạo user mới tên "Alice", email "alice@test.com":
```sql
___
```

**Exercise 3.3: Identify Relationships**

Cho hệ thống e-commerce:
- User → Orders: Relationship type? ___
- Order → Products: Relationship type? ___
- Category → Products: Relationship type? ___

---

## Day 4: Mental Models (1.5 giờ)

### 📖 Content to Read (30 phút)

#### 4.1 Systems Thinking

**Khái niệm:** Mọi thứ kết nối với nhau. Thay đổi A → ảnh hưởng B, C, D.

**Ví dụ: Thêm field "Phone" vào form đăng ký**
```
Thêm field "Phone"
    ↓
Frontend: Update form UI (2h)
    ↓
Frontend: Add validation (1h)
    ↓
API: Update endpoint to receive phone (1h)
    ↓
Backend: Validation logic (1h)
    ↓
Database: Add column (0.5h)
    ↓
Migration: Write migration script (0.5h)
    ↓
Testing: Test all scenarios (2h)
    ↓
Total: 8 hours
```

**Lesson:** Một yêu cầu nhỏ "thêm 1 field" = nhiều work không ngờ.

---

#### 4.2 Pareto Principle (80/20)

**Khái niệm:** 20% effort tạo ra 80% value.

**Apply vào work:**
- 20% features được dùng 80% thời gian
- 20% bugs gây 80% issues
- 20% customers tạo 80% revenue

**Khi prioritize:**
```
✅ DO: Focus vào 20% high-impact tasks
❌ DON'T: Spread effort equally on all tasks
```

---

#### 4.3 Opportunity Cost

**Khái niệm:** Làm A = Không làm B (resource cố định)

**Ví dụ:**
```
Sprint có 40 giờ

Option A: Feature X (20h) + Feature Y (20h)
Option B: Feature Z (30h) + Bug fixes (10h)

Chọn A = Không làm Z
Chọn B = Không làm X và Y
```

**Lesson:** Hiểu rằng team luôn phải trade-off.

---

### ✍️ Exercise Day 4 (1 giờ)

**Exercise 4.1: Systems Thinking Map**

Feature: "Thêm nút 'Save for Later' trong giỏ hàng"

Vẽ impact map:
```
Thêm nút "Save for Later"
    ├── FE: ____________
    ├── BE: ____________
    ├── DB: ____________
    └── Testing: ____________
```

**Exercise 4.2: 80/20 Analysis**

Cho danh sách tasks, identify 20% high-impact:

| Task | Effort | Impact | Priority? |
|------|--------|--------|-----------|
| Fix typo in docs | 0.5h | Low | |
| Add payment feature | 20h | High | |
| Update button color | 1h | Low | |
| Fix login crash | 2h | Critical | |
| Add dark mode | 10h | Medium | |

Top 3 tasks to do: ___

**Exercise 4.3: Opportunity Cost Decision**

Team có 40 giờ/sprint. Choose wisely:

**Features requested:**
- A: Payment integration (25h) - Critical for revenue
- B: UI refresh (15h) - Nice to have
- C: Bug fixes (10h) - Affects 5% users
- D: Performance optimization (20h) - Speed up 50%

**Your decision:**
1. Which features to include? ___
2. Which to defer? ___
3. Why? ___

---

## Day 5: Review & Assessment (1 giờ)

### 📝 Final Assessment

**Part A: Multiple Choice (10 phút)**

1. Frontend làm những việc nào sau?
   - a) Lưu dữ liệu vào database
   - b) Hiển thị giao diện
   - c) Xử lý thanh toán
   - d) Animation

2. API method nào dùng để tạo mới dữ liệu?
   - a) GET
   - b) POST
   - c) PUT
   - d) DELETE

3. Status code 404 nghĩa là?
   - a) Success
   - b) Unauthorized
   - c) Not Found
   - d) Server Error

4. SQL command nào dùng để lấy dữ liệu?
   - a) INSERT
   - b) UPDATE
   - c) SELECT
   - d) DELETE

**Part B: Short Answer (15 phút)**

1. Giải thích sự khác biệt giữa Frontend và Backend bằng ngôn ngữ của bạn:
   ___

2. Khi user click "Đặt hàng", diễn tả flow từ FE đến BE và ngược lại:
   ___

3. Tại sao phải hiểu opportunity cost khi làm việc với dev team?
   ___

**Part C: Practical (20 phút)**

1. Mở Shopee app/web
2. Chọn màn hình "Product Detail"
3. Phân tích:
   - 5 elements là FE
   - 3 elements cần BE
   - Estimate 2 API calls được thực hiện khi load trang

Submit: Screenshot + Analysis notes

---

### 📚 Mentor Session 2 (End of Week)

**Agenda:**
1. Review assessment results
2. Deep dive vào areas cần improve
3. Preview Module 2
4. Q&A

**Mentor preparation:**
- Review submitted exercises
- Prepare real examples từ company projects
- Demo: Show actual API calls từ company product

---

## 📖 Resources

### Tools to Install:
- Chrome Browser (có DevTools built-in)

### Practice Websites:
- JSONPlaceholder: https://jsonplaceholder.typicode.com (Fake API để test)
- HTTPBin: https://httpbin.org (Test HTTP requests)

### Recommended Reading:
- "Don't Make Me Think" by Steve Krug (UX basics)
- "Clean Code" by Robert Martin (chapters về naming, functions)

---

## ✅ Module Completion Checklist

- [ ] Completed all 5 days exercises
- [ ] Attended 2 mentor sessions
- [ ] Passed final assessment (≥70%)
- [ ] Can explain FE vs BE to non-tech person
- [ ] Can identify API calls in browser DevTools

**Next:** Module 2 - Workflow Management