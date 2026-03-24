# Task Request Format

**Mục tiêu:** Format chuẩn để gửi yêu cầu cho team Dev

---

## Template

```markdown
## Feature Request: [Tên Feature]

### 📌 WHAT (Cái gì?)
[Mô tả ngắn gọn trong 1-2 câu]

### 🎯 WHY (Tại sao?)
- **Business goal:** [Mục tiêu kinh doanh]
- **User benefit:** [Lợi ích cho user]
- **Priority:** High / Medium / Low

### 🔄 HOW (Thế nào?)

#### User Flow
1. User vào màn hình [X]
2. Click/tap [Y]
3. Xảy ra [Z]

#### Acceptance Criteria
- [ ] [Criteria 1]
- [ ] [Criteria 2]
- [ ] [Criteria 3]

#### Edge Cases
- Nếu [A] xảy ra → [action]
- Nếu [B] xảy ra → [action]

### 📊 DATA

#### Input
| Field | Type | Required | Validation |
|-------|------|----------|------------|
| | | ✅/❌ | |
| | | ✅/❌ | |

#### Output
```
Expected response structure
```

### 🎨 UI
- **Screenshot:** [Paste image]
- **Figma link:** [URL]
- **Design notes:** [Additional info]

### ⏱️ Timeline
- **Deadline:** [Date]
- **Dependencies:** [Any dependencies]
```

---

## Example

```markdown
## Feature Request: User Profile Edit

### 📌 WHAT
Cho phép user chỉnh sửa thông tin cá nhân trong trang Profile

### 🎯 WHY
- **Business goal:** Tăng user engagement, giảm support tickets
- **User benefit:** User tự quản lý thông tin cá nhân
- **Priority:** Medium

### 🔄 HOW

#### User Flow
1. User vào trang Profile
2. Click nút "Edit Profile"
3. Form edit hiện ra
4. User sửa thông tin
5. Click "Save"
6. Hiển thị success message

#### Acceptance Criteria
- [ ] User có thể edit: name, phone, avatar
- [ ] Validation: name không rỗng, phone đúng format
- [ ] Success message hiển thị sau khi save
- [ ] Data cập nhật realtime trên UI

#### Edge Cases
- Nếu name rỗng → error "Name is required"
- Nếu phone sai format → error "Invalid phone number"
- Nếu network fail → error "Network error, please retry"

### 📊 DATA

#### Input
| Field | Type | Required | Validation |
|-------|------|----------|------------|
| name | string | ✅ | min 1, max 100 chars |
| phone | string | ❌ | format +84xxx |
| avatar | file | ❌ | jpg/png, max 2MB |

#### Output
```json
{
  "success": true,
  "user": {
    "id": 123,
    "name": "John Doe",
    "phone": "+84123456789",
    "avatar": "https://..."
  }
}
```

### 🎨 UI
- **Screenshot:** [image]
- **Figma link:** https://figma.com/...
- **Design notes:** Nút Save màu primary, Nút Cancel màu secondary

### ⏱️ Timeline
- **Deadline:** 2026-04-15
- **Dependencies:** API từ Backend team
```

---

## Quick Checklist

Trước khi gửi, kiểm tra:
- [ ] WHAT rõ ràng?
- [ ] WHY có business justification?
- [ ] HOW có flow cụ thể?
- [ ] Acceptance criteria đủ?
- [ ] Edge cases đã nghĩ?
- [ ] Data structure rõ?
- [ ] UI có visual?