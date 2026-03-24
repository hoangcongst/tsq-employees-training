# Terminology Glossary

**Mục tiêu:** Từ điển thuật ngữ tech cần biết

---

## 🌐 Web & Internet

| Term | Định nghĩa | Ví dụ |
|------|------------|-------|
| **URL** | Địa chỉ của webpage | `https://google.com` |
| **Domain** | Tên website | `google.com` |
| **DNS** | Hệ thống dịch domain → IP | Khi gõ google.com → DNS tìm IP server |
| **SSL/TLS** | Giao thức bảo mật (https) | 🔒 icon trong browser |
| **Cookie** | Dữ liệu nhỏ lưu ở browser | Remember login |

---

## 💻 Architecture

| Term | Định nghĩa | Ví dụ |
|------|------------|-------|
| **Frontend (FE)** | Phần giao diện user thấy | Mobile app, website |
| **Backend (BE)** | Phần xử lý logic ở server | API server, database |
| **Server** | Máy tính chạy 24/7 serve requests | AWS EC2, VPS |
| **Database (DB)** | Kho chứa dữ liệu | MySQL, MongoDB |
| **API** | Giao diện giao tiếp giữa apps | REST API, GraphQL |
| **Client** | App/program gọi API | Browser, mobile app |

---

## 🔌 API Terms

| Term | Định nghĩa | Ví dụ |
|------|------------|-------|
| **Endpoint** | Địa chỉ cụ thể của API | `/api/users/login` |
| **Method** | Hành động HTTP | GET, POST, PUT, DELETE |
| **Request** | Yêu cầu gửi đi | Gửi data để tạo user |
| **Response** | Phản hồi trả về | `{success: true}` |
| **Payload** | Dữ liệu trong request body | `{email, password}` |
| **Header** | Metadata của request | Authorization token |
| **Status Code** | Mã trạng thái | 200, 404, 500 |
| **JSON** | Format dữ liệu phổ biến | `{"name": "John"}` |
| **CRUD** | Create, Read, Update, Delete | 4 thao tác cơ bản |

---

## 📊 Data Terms

| Term | Định nghĩa | Ví dụ |
|------|------------|-------|
| **Schema** | Cấu trúc của dữ liệu | Table definition |
| **Query** | Câu lệnh truy vấn DB | `SELECT * FROM users` |
| **Migration** | Thay đổi cấu trúc DB | Thêm column mới |
| **Record/Row** | 1 dòng dữ liệu | 1 user |
| **Field/Column** | 1 cột dữ liệu | `email`, `name` |
| **Primary Key** | ID duy nhất của record | `user_id` |
| **Foreign Key** | Liên kết với bảng khác | `order_id` trong items table |

---

## 🚀 Development

| Term | Định nghĩa | Ví dụ |
|------|------------|-------|
| **Code** | Chương trình máy tính | JavaScript, Python |
| **Commit** | Lưu thay đổi vào git | "Save point" |
| **Branch** | Phiên bản song song | `feature/login` |
| **Merge** | Gộp code branches | Merge PR |
| **PR (Pull Request)** | Yêu cầu merge code | Code review step |
| **Deploy** | Đưa code lên server | "Deploy to production" |
| **Rollback** | Quay lại version cũ | Khi deploy có bug |
| **CI/CD** | Tự động test & deploy | GitHub Actions |

---

## 🐛 Testing & Debugging

| Term | Định nghĩa | Ví dụ |
|------|------------|-------|
| **Bug** | Lỗi trong code | App crash |
| **Debug** | Tìm và sửa lỗi | Dùng DevTools |
| **Log** | Ghi chép hệ thống | Error logs |
| **Stack trace** | Chuỗi hàm gọi khi lỗi | Debug info |
| **Breakpoint** | Dừng code tại điểm | Debug mode |
| **Test case** | Kịch bản test | "Login with valid email" |
| **Regression** | Bug tái hiện sau fix | Test lại bị lỗi |

---

## 🌍 Environments

| Term | Định nghĩa | Dùng khi nào |
|------|------------|--------------|
| **Local** | Máy của dev | Development |
| **Dev** | Server test internal | Team testing |
| **Staging** | Server giống production | QA testing |
| **Production** | Server thật cho users | Live |

---

## 🔐 Security

| Term | Định nghĩa | Ví dụ |
|------|------------|-------|
| **Authentication** | Xác thực "bạn là ai" | Login với password |
| **Authorization** | Phân quyền "bạn được làm gì" | Admin vs User |
| **Token** | Chứng chỉ truy cập | JWT token |
| **Session** | Phiên làm việc | Login session |
| **Encryption** | Mã hóa dữ liệu | AES, RSA |
| **Hash** | Mã hóa 1 chiều | Password hash |

---

## 📈 Performance

| Term | Định nghĩa | Metric tốt |
|------|------------|------------|
| **Latency** | Thời gian phản hồi | < 200ms |
| **Throughput** | Số request xử lý/giây | > 1000 req/s |
| **Cache** | Lưu tạm để nhanh hơn | Redis cache |
| **Load time** | Thời gian tải trang | < 3 giây |
| **Downtime** | Thời gian hệ thống chết | 0% ideally |
| **Uptime** | Thời gian hoạt động | 99.9%+ |

---

## 🔄 Process

| Term | Định nghĩa | Context |
|------|------------|---------|
| **Sprint** | Chu kỳ làm việc (1-2 tuần) | Agile |
| **Backlog** | Danh sách tasks chưa làm | Jira backlog |
| **Standup** | Meeting ngắn hàng ngày | Daily standup |
| **Retrospective** | Meeting review cuối sprint | Retro |
| **Velocity** | Tốc độ làm việc team | Story points/sprint |
| **Scope creep** | Feature不断增加 | Deadline bị trễ |

---

## 💬 Common Phrases

| Phrase | Nghĩa | Context |
|--------|-------|---------|
| "It works on my machine" | Chạy OK ở local nhưng lỗi ở khác nơi | Classic dev excuse |
| "I'll hotfix it" | Sửa gấp ngay | Urgent bug |
| "Can you repro?" | Bạn reproduce được không? | Debugging |
| "It's a feature, not a bug" | Cái này là tính năng | Joke |
| "Let's take this offline" | Discuss riêng | Meeting |
| "What's the ETA?" | Khi nào xong? | Deadline |
| "LGTM" | Looks Good To Me | Code review approval |

---

## 🎴 Flashcard Practice

**Front:** [Term]
**Back:** [Definition]

**Daily practice:** 5-10 cards/ngày

**Progress tracking:**
- [ ] Week 1: Learn 10 terms
- [ ] Week 2: Learn 10 more terms
- [ ] Week 3: Learn 10 more terms
- [ ] Week 4: Review all 30+ terms