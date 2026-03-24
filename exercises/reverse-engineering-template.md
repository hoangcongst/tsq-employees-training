# Reverse Engineering Template

**Thời gian:** 10-15 phút
**Mục tiêu:** Hiểu sâu về một màn hình/feature của app

---

## App Information

- **App Name:** __________________
- **Screen/Feature:** __________________
- **Date:** __________________

---

## 1. Layout Analysis (3 phút)

### Screenshot
[Chụp màn hình và paste ở đây]

### Sections
Có bao nhiêu sections chính?

| # | Section Name | Purpose |
|---|--------------|---------|
| 1 | | |
| 2 | | |
| 3 | | |

### Visual Hierarchy
- Element nổi bật nhất: __________________
- Tại sao nổi bật? (màu sắc, size, position) __________________
- Element thứ yếu: __________________

---

## 2. Flow Analysis (3 phút)

### Entry Points
Từ đâu user đến màn này?
- __________________
- __________________

### Exit Points
User có thể đi đâu từ màn này?
- __________________
- __________________

### Primary vs Secondary Actions
| Action | Priority | Why? |
|--------|----------|------|
| | Primary | |
| | Secondary | |

---

## 3. FE vs BE Analysis (3 phút)

### Phần nào là Frontend?
- [ ] Animations/transitions
- [ ] Hover states
- [ ] Client-side validation
- [ ] Sort/filter on current data
- [ ] Other: __________________

### Phần nào cần Backend?
- [ ] Load data from server
- [ ] Save data to database
- [ ] Authentication/authorization
- [ ] Business calculations
- [ ] Other: __________________

### API Calls Guess
Dự đoán API calls được thực hiện:

| Endpoint (guess) | Method | Purpose |
|------------------|--------|---------|
| | | |
| | | |

---

## 4. Hypothesis (3 phút)

### Tại sao thiết kế như vậy?
1. __________________
2. __________________

### Nếu được đổi?
1. Đổi gì: __________________
   - Tại sao: __________________
2. Đổi gì: __________________
   - Tại sao: __________________

### Trade-offs
- Ưu điểm của thiết kế hiện tại: __________________
- Nhược điểm: __________________

---

## 5. Learnings

**Tôi học được gì từ màn này?**
- __________________
- __________________

**Apply vào work của tôi như thế nào?**
- __________________

---

**Total time spent:** ____ phút