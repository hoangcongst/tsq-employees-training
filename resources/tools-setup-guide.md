# Tools Setup Guide

Hướng dẫn cài đặt các công cụ cần thiết

---

## 1. Task Management Tool

### Option A: Todoist (Recommended)

**Download:** https://todoist.com

**Setup:**
1. Create account (free tier OK)
2. Create projects:
   - 📥 Inbox
   - 📋 Todo
   - 🔥 Doing
   - ✅ Done
3. Install mobile app for on-the-go capture

**Basic Usage:**
```
- Type task → Enter
- Add due date: "task tomorrow"
- Add priority: "task p1"
- Add project: "#project-name task"
```

---

### Option B: Notion

**Download:** https://notion.so

**Setup:**
1. Create account
2. Create page "My Tasks"
3. Add Kanban board view
4. Columns: Inbox, Todo, Doing, Done

**Pros:**
- Integrates with docs
- Good for team use
- Customizable

**Cons:**
- Heavier than Todoist
- More setup needed

---

### Option C: Apple Reminders (iOS/Mac only)

**Already installed** on Apple devices

**Setup:**
1. Open Reminders app
2. Create lists:
   - 📥 Inbox
   - 📋 Todo
   - 🔥 Doing
   - ✅ Done

**Pros:**
- Native, fast
- Siri integration
- Free

**Cons:**
- Apple ecosystem only

---

## 2. Chrome DevTools

**Already installed** with Chrome browser

**Open DevTools:**
- **Windows:** `F12` or `Ctrl+Shift+I`
- **Mac:** `Cmd+Option+I`

**Key Tabs:**
| Tab | Dùng để |
|-----|---------|
| **Elements** | Inspect HTML/CSS |
| **Console** | See logs, errors |
| **Network** | See API calls |
| **Application** | Storage, cookies |

**Practice Exercise:**
1. Open any website
2. Open DevTools → Network tab
3. Refresh page
4. See all requests loading
5. Click on any request → see details

---

## 3. Postman

### Download & Install

**Website:** https://postman.com

1. Download for your OS
2. Create account (free)
3. Open app

### Basic Setup

**Create Collection:**
1. Click "New" → "Collection"
2. Name: "TSQ Training"

**Create Environment (optional):**
1. Click gear icon → "Add"
2. Name: "TSQ Dev"
3. Add variables:
   - `base_url`: `https://api.example.com`
   - `token`: (leave empty, will fill after login)

### Basic Usage

**GET Request:**
```
Method: GET
URL: https://jsonplaceholder.typicode.com/users

Click "Send"
→ See response below
```

**POST Request:**
```
Method: POST
URL: https://jsonplaceholder.typicode.com/posts

Body → raw → JSON:
{
  "title": "Test",
  "body": "Test content",
  "userId": 1
}

Click "Send"
→ See response below
```

### Save Requests

1. After sending, click "Save"
2. Choose collection
3. Name the request
4. Can reuse later

---

## 4. Screenshot Tools

### Built-in

**Windows:**
- `Win+Shift+S` → Snipping Tool
- `PrtScn` → Full screen

**Mac:**
- `Cmd+Shift+4` → Selection
- `Cmd+Shift+3` → Full screen

### Recommended: CleanShot X (Mac)

**Website:** https://cleanshot.com

**Features:**
- Annotate screenshots
- Scrolling capture
- Quick share

---

## 5. Screen Recording (for bug reports)

### Built-in

**Windows:**
- `Win+G` → Game Bar
- Or use PowerPoint → Insert → Screen Recording

**Mac:**
- `Cmd+Shift+5` → Screenshot/Screen Recording

### Recommended: Loom (Free tier)

**Website:** https://loom.com

**Features:**
- Record screen + camera
- Auto-transcribe
- Easy share link

---

## 6. Communication Tools

### Slack
- Already have if company uses
- Use threads for focused discussion

### Discord
- Good for voice/video calls
- Screen share for pair sessions

---

## Quick Setup Checklist

- [ ] Task management tool installed & configured
- [ ] Chrome DevTools tested (open any site, check Network tab)
- [ ] Postman installed & tested (1 GET, 1 POST)
- [ ] Screenshot tool ready
- [ ] Screen recording tool ready

---

## Troubleshooting

**Postman not connecting?**
- Check if VPN is blocking
- Try turning off firewall temporarily
- Check if corporate proxy is interfering

**DevTools not showing data?**
- Make sure you're on the correct tab
- Try refreshing the page
- Check if request already completed (filter by XHR)

**Task tool not syncing?**
- Check internet connection
- Log out and log back in
- Check if using same account on all devices