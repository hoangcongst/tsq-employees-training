# Module 1: Tech Sense

**Thời lượng:** 3-5 giờ (2 tuần)
**Mục tiêu:** Hiểu cơ bản về Tech và có "sense" khi nhìn sản phẩm

---

## 1.1 Core Concepts (30 phút)

### 🔑 4 Khái niệm cốt lõi

| Concept | Định nghĩa | Ví dụ thực tế |
|---------|------------|---------------|
| **Frontend (FE)** | Giao diện người dùng thấy & tương tác | App Shopee trên điện thoại |
| **Backend (BE)** | "Bộ não" xử lý logic & dữ liệu ở server | Server kiểm tra tài khoản khi login |
| **API** | "Người đưa thư" giao tiếp giữa FE và BE | Nhập email/password → API gửi lên server |
| **Database** | Kho chứa dữ liệu có tổ chức | Danh sách users, orders, products |

### 🎯 Rule of Thumb: FE vs BE

```
┌─────────────────────────────────────────────────────┐
│                    FRONTEND                         │
│  • Hiển thị (animation, màu sắc, layout)            │
│  • Tương tác tức thời (hover, click response)       │
│  • Validation format (email đúng format chưa?)      │
│  • Sort/Filter trên dữ liệu đã có                   │
└─────────────────────────────────────────────────────┘
                         ↕
                        API
                         ↕
┌─────────────────────────────────────────────────────┐
│                    BACKEND                          │
│  • Lưu/đọc dữ liệu từ Database                      │
│  • Kiểm tra quyền hạn (User A được xem data B?)     │
│  • Tính toán nghiệp vụ (giá, tồn kho, payment)      │
│  • Bảo mật & validate dữ liệu quan trọng            │
└─────────────────────────────────────────────────────┘
```

### 🧪 Quick Test

**Xác định FE hay BE:**

| Feature | FE hoặc BE? | Giải thích |
|---------|-------------|------------|
| Nút đổi màu khi hover | FE | Hiển thị tức thời |
| Kiểm tra mật khẩu đúng | BE | Cần query database |
| Thông báo "Email không hợp lệ" | FE | Check format |
| Lưu đơn hàng vào hệ thống | BE | Ghi vào database |
| Animation chuyển trang | FE | Hiệu ứng hiển thị |
| Tính tổng tiền đơn hàng | BE | Nghiệp vụ quan trọng |

---

## 1.2 Mental Models (30 phút)

### 🧠 3 Mental Models cơ bản

#### 1. Systems Thinking

**Khái niệm:** Mọi thứ kết nối với nhau. Thay đổi A → ảnh hưởng B, C, D.

**Ví dụ:**
```
Thêm 1 field trong form đăng ký
    ↓
Frontend phải code thêm UI
    ↓
Backend phải validate & lưu field mới
    ↓
Database phải thêm column
    ↓
Migration script cần viết
    ↓
Testing cần test thêm cases
```

**Apply:** Khi đề xuất thay đổi, luôn hỏi "Cái này ảnh hưởng đến những đâu?"

---

#### 2. Pareto Principle (80/20)

**Khái niệm:** 20% effort tạo ra 80% value.

**Ví dụ:**
- 20% features được dùng 80% thời gian
- 20% bugs gây 80% crashes
- 20% customers tạo 80% revenue

**Apply:** Khi prioritize, luôn chọn high-impact, low-effort trước.

---

#### 3. Opportunity Cost

**Khái niệm:** Làm A = Không làm B (với resource cố định).

**Ví dụ:**
```
Team có 40 giờ/tuần

Option A: Feature X (20 giờ) + Feature Y (20 giờ)
Option B: Feature Z (30 giờ) + Bug fixes (10 giờ)

Chọn A = Không làm Z
Chọn B = Không làm X và Y
```

**Apply:** Hiểu rằng Dev team luôn phải trade-off. Đừng đòi "tất cả".

---

## 1.3 Exercises (Hàng ngày)

### Exercise 1: Reverse Engineering (10 phút/ngày)

**Hướng dẫn:**
1. Mở 1 app bạn dùng hàng ngày
2. Chọn 1 màn hình bất kỳ
3. Trả lời các câu hỏi sau:

```markdown
## Reverse Engineering: [Tên App] - [Tên Màn hình]

### 1. Layout Analysis
- Có bao nhiêu sections?
- Element nào nổi bật nhất? Tại sao?

### 2. Flow Analysis
- Từ màn này, user có thể đi đâu?
- Flow nào là primary? Flow nào là secondary?

### 3. Hypothesis
- Tại sao thiết kế như vậy?
- Nếu đổi, sẽ đổi gì? Tại sao?

### 4. FE vs BE Guess
- Phần nào là FE (hiển thị)?
- Phần nào cần BE (data/logic)?
```

**Apps nên phân tích:**
- Shopee: Checkout flow
- Grab: Booking flow
- Facebook: News feed
- Zalo: Chat screen

---

### Exercise 2: The "Why" Chain (15 phút)

**Hướng dẫn:**
1. Chọn 1 feature bất kỳ trong app
2. Hỏi "Why?" 5 lần liên tiếp

**Ví dụ:**
```
Feature: "Forgot Password" link

Why #1: Tại sao có link này?
→ Vì user quên password

Why #2: Tại sao user quên password?
→ Vì password phức tạp, nhiều account

Why #3: Tại sao password phức tạp?
→ Vì yêu cầu bảo mật của hệ thống

Why #4: Tại sao không dùng cách khác?
→ Có! Social login, biometric

Why #5: Tại sao không default social login?
→ Vì privacy concerns, không phải ai cũng có
```

**Output:** Hiểu sâu hơn về design decisions.

---

### Exercise 3: Before/After Analysis (khi có update)

**Hướng dẫn:**
1. Khi app update → note lại những gì thay đổi
2. So sánh version cũ vs mới
3. Đoán lý do thay đổi

```markdown
## Update Analysis: [App Name] v[X.X.X]

### Changes Detected:
1. [Change 1]
2. [Change 2]

### Hypothesis:
- Tại sao change 1? → [Guess]
- Tại sao change 2? → [Guess]

### Impact:
- Positive: ...
- Potential issues: ...
```

---

## 1.4 Quiz: Tech Sense Assessment

### Part A: Concepts

1. API là gì? (giải thích bằng ngôn ngữ của bạn)
2. Phân biệt FE và BE trong 2 câu.
3. Database lưu những gì? Cho 3 ví dụ.

### Part B: Application

4. Khi bạn click "Đặt hàng", những gì xảy ra? Liệt kê steps.
5. App có loading spinner 5 giây. Có thể là lỗi gì?
6. User báo "Không login được". Bạn sẽ check những gì?

### Part C: Mental Models

7. Áp dụng 80/20 cho danh sách tasks của bạn tuần này.
8. Áp dụng Systems Thinking cho feature "Push notification".

---

## 📚 Resources

### Apps để phân tích:
- **Tier 1 (Complex flows):** Shopee, Grab, Gojek
- **Tier 2 (B2B):** Slack, Notion, Figma
- **Tier 3 (Clean design):** Apple apps, Linear

### Videos:
- [How Apps Work - Crash Course](https://youtube.com)
- [Frontend vs Backend Explained](https://youtube.com)

### Reading:
- [The Tech Stack Explained](https://example.com)

---

**Next:** [Module 2: Workflow Management](./02-workflow-management.md)