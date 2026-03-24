# Bug Report Template

**Mục tiêu:** Báo cáo lỗi đầy đủ thông tin để Dev debug nhanh

---

## Bug Report: [Tiêu đề ngắn gọn]

### 🔴 Severity

- [ ] **Critical** - App crash, data loss, security issue
- [ ] **High** - Feature broken, no workaround
- [ ] **Medium** - Feature broken, workaround exists
- [ ] **Low** - Minor issue, cosmetic

---

### 📱 Environment

| Item | Value |
|------|-------|
| **Device** | [iOS/Android/Web + model] |
| **OS Version** | [iOS 16.5 / Android 13 / Chrome 120] |
| **App Version** | [1.2.3] |
| **Account** | [test account if needed] |
| **Server** | [Staging / Production] |

---

### 🔄 Steps to Reproduce

1. ________________________
2. ________________________
3. ________________________
4. ________________________

*(Càng chi tiết càng tốt - ai cũng reproduce được)*

---

### ✅ Expected Behavior

```
________________________
```

---

### ❌ Actual Behavior

```
________________________
```

---

### 📸 Evidence

**Screenshot:**
[Paste image here]

**Video:**
[Link or paste gif]

**Error Message:**
```
[Paste exact error text]
```

**Console Log (if applicable):**
```
[Paste log]
```

---

### 📊 Additional Info

| Item | Value |
|------|-------|
| **Frequency** | Always / Sometimes / Rarely |
| **First occurred** | [Date/Version] |
| **Workaround** | [If any] |
| **User impact** | [How many users affected?] |

---

### 🔗 Related

- **Related tickets:** [JIRA link]
- **Similar bugs:** [Link]
- **PR causing this:** [Link if known]

---

## Example

```markdown
## Bug Report: App crash when clicking Profile on iOS

### Severity
[x] Critical

### Environment
- Device: iPhone 14 Pro
- OS: iOS 17.2
- App Version: 2.1.0
- Server: Production

### Steps to Reproduce
1. Open app
2. Login with email test@example.com
3. Tap on Profile tab
4. App crashes immediately

### Expected Behavior
Profile page should load and display user info

### Actual Behavior
App crashes to home screen

### Evidence
- Screenshot: [image of crash]
- Video: https://...
- Error: "EXC_BAD_ACCESS (code=1, address=0x0)"

### Additional Info
- Frequency: Always
- User impact: 100% of iOS users cannot access profile
- Workaround: None
```

---

## Quick Checklist

Trước khi gửi:
- [ ] Severity đánh giá đúng?
- [ ] Environment đầy đủ?
- [ ] Steps reproduce được test?
- [ ] Expected vs Actual rõ?
- [ ] Có evidence (screenshot/video)?
- [ ] Error message exact copy?