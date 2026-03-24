# Module 2: Workflow & Task Management

**Thời lượng:** 2-3 giờ (2 tuần)
**Mục tiêu:** Không miss tasks, biết divide & conquer, có hệ thống quản lý công việc

---

## 2.1 Divide & Conquer với MECE (30 phút)

### 🎯 MECE là gì?

**MECE = Mutually Exclusive, Collectively Exhaustive**

- **Mutually Exclusive:** Các phần không overlap
- **Collectively Exhaustive:** Tổng hợp lại cover hết vấn đề

### 📊 Ví dụ thực tế

**BAD - Overlap & Missing:**
```
Task: "Làm marketing campaign"
├── Research
├── Viết content
├── Thiết kế
├── Đăng bài
└── ??? (thiếu nhiều)
```
❌ Research overlap với Viết content
❌ Thiếu: Setup ads, Monitor, Report...

**GOOD - MECE:**
```
Task: "Làm marketing campaign"
├── 1. Planning (2h)
│   ├── Define goals
│   ├── Target audience
│   └── Budget allocation
├── 2. Creative (4h)
│   ├── Copywriting
│   ├── Visual design
│   └── Review & approval
├── 3. Execution (3h)
│   ├── Channel setup
│   ├── Launch
│   └── Monitor daily
└── 4. Analysis (2h)
    ├── Collect metrics
    ├── Insights
    └── Report
```
✅ Mỗi phần rõ ràng
✅ Tổng hợp = 1 campaign hoàn chỉnh

### 🛠️ Template Breakdown

```markdown
## Task: [Tên Task lớn]

### Level 1 Breakdown (MECE):
| # | Sub-task | Thời gian ước | Deliverable |
|---|----------|---------------|-------------|
| 1 | ... | ... | ... |
| 2 | ... | ... | ... |
| 3 | ... | ... | ... |

### Checklist MECE:
- [ ] Các phần KHÔNG overlap?
- [ ] Tổng hợp lại COVER hết problem?
- [ ] Mỗi phần có deliverable rõ ràng?
```

---

## 2.2 Task Management System (45 phút)

### 📥 Capture Everything

**Rule #1: KHÔNG giữ task trong đầu**

**Capture vào đâu?**
- Todoist (cross-platform, free tier OK)
- Notion (tốt nếu team dùng)
- Apple Reminders (iOS native)
- Things 3 (macOS only, paid)

**Rule 2 phút:**
```
Task mới xuất hiện:
├── Nếu làm < 2 phút → LÀM NGAY
└── Nếu không → GHI VÀO SYSTEM
```

### 📋 Task Board Setup

**Kanban đơn giản:**
```
┌─────────┐ ┌──────────┐ ┌──────────┐ ┌─────────┐
│ Inbox   │ │ Todo     │ │ Doing    │ │ Done    │
├─────────┤ ├──────────┤ ├──────────┤ ├─────────┤
│ Task A  │ │ Task B   │ │ Task E   │ │ Task X  │
│ Task C  │ │ Task D   │ │          │ │ Task Y  │
│ ...     │ │ Task F   │ │          │ │ ...     │
└─────────┘ └──────────┘ └──────────┘ └─────────┘
```

**Flow:**
1. **Inbox:** Mọi task mới → dump vào đây
2. **Todo:** Process inbox → prioritize → move to Todo
3. **Doing:** Max 3 tasks cùng lúc
4. **Done:** Archive để review

### 🎯 Prioritization: Eisenhower Matrix

```
                    URGENT          NOT URGENT
              ┌─────────────────┬─────────────────┐
     IMPORTANT│   DO NOW        │   SCHEDULE      │
              │   (Quadrant 1)  │   (Quadrant 2)  │
              │                 │                 │
              │ • Deadlines     │ • Planning      │
              │ • Crisis        │ • Learning      │
              │ • Bugs urgent   │ • Relationship  │
              ├─────────────────┼─────────────────┤
 NOT IMPORTANT│   DELEGATE      │   DELETE        │
              │   (Quadrant 3)  │   (Quadrant 4)  │
              │                 │                 │
              │ • Interruptions │ • Time wasters  │
              │ • Some emails   │ • Busy work     │
              │ • Some meetings │ • Doom scroll   │
              └─────────────────┴─────────────────┘
```

**Apply hàng ngày:**
1. Mở inbox
2. Mỗi task → hỏi: Important? Urgent?
3. Assign quadrant
4. Action

### ⏱️ Estimation: T-Shirt Sizing

| Size | Thời gian | Khi nào dùng |
|------|-----------|--------------|
| **XS** | < 30 phút | Quick fixes, replies |
| **S** | 30 phút - 2 giờ | Emails, small tasks |
| **M** | 2-4 giờ | Reports, meetings |
| **L** | 1-2 ngày | Features, projects |
| **XL** | 3-5 ngày | Big projects |
| **XXL** | > 1 tuần | **CẦN BREAK DOWN!** |

---

## 2.3 Weekly Review (30 phút/tuần)

### 📅 Weekly Review Template

**Khi:** Thứ 6 cuối ngày hoặc Chủ nhật

```markdown
## Weekly Review - Week [X] ([Date])

### 📊 LOOK BACK
**Completed:**
- [ ] Task A ✅
- [ ] Task B ✅
- [ ] Task C ❌ (lý do: ...)

**Metrics:**
- Tasks planned: __
- Tasks completed: __
- Completion rate: __%

**Wins:**
- ...

**Lessons:**
- ...

### 🔮 LOOK AHEAD
**Next Week Priorities:**
1. [ ] Priority 1
2. [ ] Priority 2
3. [ ] Priority 3

**Blockers anticipated:**
- ...

**Support needed:**
- ...

### 🧹 CLEAN UP
**Inbox zero check:**
- [ ] All tasks in inbox processed

**Backlog grooming:**
- Tasks to delete: ...
- Tasks to defer: ...
```

---

## 2.4 Daily Workflow

### 🌅 Morning Routine (15 phút)

```
1. Open task board
2. Review tasks for today
3. Pick top 3 priorities
4. Estimate time for each
5. Block calendar nếu cần focus time
```

### 🔥 During Work

**Single-tasking:**
- Focus 1 task tại lúc
- Dùng Pomodoro nếu cần (25 phút focus + 5 phút break)

**When stuck:**
```
Stuck > 15 phút?
    ↓
Check: Có phải thiếu info?
    ↓ YES → Ask for clarification
    ↓ NO
Check: Có phải quá complex?
    ↓ YES → Break down thêm
    ↓ NO
ESCALATE to mentor
```

### 🌆 End of Day (10 phút)

```
1. Check off completed tasks
2. Move incomplete tasks to tomorrow
3. Note any blockers
4. Quick brain dump for tomorrow
```

---

## 2.5 Common Pitfalls

| ❌ Problem | ✅ Solution |
|------------|-------------|
| Quên tasks | Capture everything into system |
| Overwhelmed | Break down with MECE |
| Missed deadlines | Estimate + buffer time |
| Too many priorities | Eisenhower Matrix |
| Procrastination | Start with smallest task |
| Perfectionism | "Done is better than perfect" |

---

## 📝 Exercise: Break Down a Big Task

**Task:** "Làm BA document cho feature [X]"

1. Áp dụng MECE để break down
2. Estimate mỗi sub-task
3. Assign priority (MoSCoW)
4. Create task board entry

---

**Next:** [Module 3: Working with Dev](./03-working-with-dev.md)