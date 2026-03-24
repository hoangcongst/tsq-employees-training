# Module 3: Làm Việc Với Team Dev

**Thời lượng:** 3-4 giờ (2 tuần)
**Mục tiêu:** Giao tiếp hiệu quả, sử dụng tools debug cơ bản

---

## 3.1 Giao Tiếp Hiệu Quả (30 phút)

### 📝 Format Yêu Cầu Chuẩn

**Template gửi yêu cầu cho Dev:**

```markdown
## Feature Request: [Tên Feature]

### WHAT (Cái gì?)
- Mô tả ngắn gọn: 1-2 câu

### WHY (Tại sao?)
- Business goal: ...
- User benefit: ...
- Priority: High / Medium / Low

### HOW (Thế nào?)
**User Flow:**
1. User vào màn hình X
2. Click button Y
3. Xảy ra Z

**Acceptance Criteria:**
- [ ] Criteria 1
- [ ] Criteria 2
- [ ] Criteria 3

**Edge Cases:**
- Nếu A xảy ra → làm gì?
- Nếu B xảy ra → làm gì?

### DATA
**Input:**
- Field 1: Type, Required?, Validation
- Field 2: ...

**Output:**
- Expected response: ...

### UI
- [Screenshot/Wireframe nếu có]
- Link Figma: ...
```

### ❌ Common Communication Pitfalls

| ❌ Sai | ✅ Đúng |
|--------|---------|
| "Làm nút này đi" | "Nút X khi click sẽ gọi API Y, trả về data Z, hiển thị dạng list" |
| "Lỗi rồi!" | "Steps: 1. Vào màn A 2. Click B → Expected: C → Actual: D (screenshot kèm)" |
| "Sửa nhanh đi" | "Impact: X users affected, Priority: High, Deadline: Y" |
| "Không work" | "Error: [exact error message], Status code: 500" |
| "App bị lag" | "Page load time: 10s (expected: <3s), Steps to reproduce: ..." |

### 🐛 Bug Report Template

```markdown
## Bug Report: [Tiêu đề ngắn]

### Severity
- 🔴 Critical: App crash, data loss
- 🟡 High: Feature broken, workaround exists
- 🟢 Medium: Minor issue, cosmetic

### Environment
- Device: [iOS/Android/Web]
- Version: [App version]
- Account: [Test account nếu cần]

### Steps to Reproduce
1. ...
2. ...
3. ...

### Expected Behavior
- ...

### Actual Behavior
- ...

### Evidence
- Screenshot:
- Video:
- Error log:

### Additional Info
- Frequency: Always / Sometimes / Once
- Workaround: ...
```

---

## 3.2 Tools: Chrome DevTools (30 phút)

### 🛠️ DevTools Network Tab

**Mở DevTools:**
- Windows: `F12` hoặc `Ctrl+Shift+I`
- Mac: `Cmd+Option+I`

**Tab Network:**
```
┌─────────────────────────────────────────────────────────┐
│ Name          │ Status │ Type │ Method │ Time  │ Size  │
├───────────────┼────────┼──────┼────────┼───────┼───────┤
│ /api/users    │ 200    │ xhr  │ GET    │ 120ms │ 2.1KB │
│ /api/login    │ 401    │ xhr  │ POST   │ 50ms  │ 0.5KB │
│ main.js       │ 200    │ js   │ GET    │ 300ms │ 150KB │
└───────────────┴────────┴──────┴────────┴───────┴───────┘
```

### 📊 Status Codes

| Code | Nghĩa | Action |
|------|-------|--------|
| **2xx** | Success ✅ | OK, nothing to do |
| **3xx** | Redirect | Usually OK |
| **400** | Bad Request | FE gửi sai data |
| **401** | Unauthorized | Chưa login hoặc token expired |
| **403** | Forbidden | Không có quyền |
| **404** | Not Found | API không tồn tại hoặc data không có |
| **500** | Server Error | BE có vấn đề → báo Dev |

### 🔍 Debug Steps

**Khi có lỗi:**
1. Mở DevTools → Network
2. Filter "XHR" (chỉ xem API calls)
3. Tìm request có status đỏ (4xx, 5xx)
4. Click vào request → xem:
   - **Headers:** URL, Method, Status
   - **Payload:** Data gửi lên
   - **Response:** Error message từ BE

**Ví dụ:**
```
Status: 401 Unauthorized
Response: {"error": "Invalid token"}

→ Conclusion: Token expired, cần refresh hoặc login lại
```

---

## 3.3 Tools: Postman Basics (30 phút)

### 🚀 Setup

1. Download: https://postman.com (free)
2. Create account
3. Create new Collection: "TSQ API Tests"

### 📤 GET Request

```
Method: GET
URL: https://api.example.com/users

Headers:
- Authorization: Bearer [token]
- Content-Type: application/json

→ Click Send
→ Xem Response ở dưới
```

### 📥 POST Request

```
Method: POST
URL: https://api.example.com/login

Headers:
- Content-Type: application/json

Body (raw JSON):
{
  "email": "user@example.com",
  "password": "password123"
}

→ Click Send
→ Xem Response
```

### 💡 Khi nào dùng Postman?

- ✅ Test API không cần FE
- ✅ Debug khi FE có vấn đề (tách biệt FE vs BE issue)
- ✅ Xem cấu trúc data trả về
- ✅ Test các edge cases khác nhau

---

## 3.4 Terminology Flashcards

### 🔤 Terms cần biết

| Term | Nghĩa | Context |
|------|-------|---------|
| **Endpoint** | Địa chỉ API | `/api/users/login` |
| **Payload** | Dữ liệu gửi lên | `{email, password}` |
| **Response** | Dữ liệu trả về | `{token, user}` |
| **CRUD** | Create, Read, Update, Delete | 4 thao tác cơ bản |
| **Deploy** | Đưa code lên server | "Deploy xong chưa?" |
| **Hotfix** | Sửa lỗi gấp | "Cần hotfix ngay" |
| **PR** | Pull Request | Code change cần review |
| **Merge** | Gộp code vào main | "PR merged rồi" |
| **Staging** | Môi trường test | "Test trên staging" |
| **Production** | Môi trường thật | "Bug trên production!" |
| **Latency** | Thời gian phản hồi | "API latency cao" |
| **Downtime** | Thời gian hệ thống chết | "Server downtime 10 phút" |
| **Cache** | Lưu tạm để nhanh hơn | "Clear cache đi" |
| **Logs** | Ghi chép hệ thống | "Check logs xem lỗi gì" |

### 🎴 Flashcard Practice

**Front (Question):**
- "Endpoint là gì?"

**Back (Answer):**
- "Địa chỉ API, ví dụ `/api/users`"

**Practice daily:** 5-10 cards/ngày

---

## 3.5 Pair Programming Etiquette

### 🤝 Khi ngồi với Dev

**DO:**
- ✅ Quan sát và đặt câu hỏi
- ✅ Note những gì học được
- ✅ Hỏi "Tại sao làm như vậy?"
- ✅ Respect time của Dev

**DON'T:**
- ❌ Làm phiền khi Dev đang focus
- ❌ Đòi hỏi giải thích từng dòng code
- ❌ Quên cảm ơn sau session

### 📝 Questions để hỏi:

1. "Feature này xử lý ở FE hay BE?"
2. "API này gọi khi nào?"
3. "Nếu data rỗng thì sao?"
4. "Có edge case nào cần test?"

---

## 📝 Exercise: API Debug Session

1. Mở app/web đang develop
2. Mở DevTools → Network
3. Thực hiện 1 action (VD: Login)
4. Identify:
   - Endpoint gọi là gì?
   - Payload gửi lên là gì?
   - Response trả về là gì?
   - Có lỗi không?
5. Ghi lại trong format:

```markdown
## API Debug Report

**Action:** [VD: User login]
**Endpoint:** [URL]
**Method:** [GET/POST/PUT/DELETE]
**Payload:** [JSON]
**Response:** [JSON]
**Status:** [Code]
**Issue:** [Nếu có]
```

---

## 🎯 Module 3 Assessment

1. Viết 1 feature request theo format chuẩn
2. Sử dụng DevTools để debug 1 API call
3. Dùng Postman test 1 GET và 1 POST request
4. Định nghĩa 10 terms từ flashcards

---

**Congratulations! 🎉**
Bạn đã hoàn thành toàn bộ curriculum!