# File Changes Summary

**Branch:** Fix/Aptis-118  
**Base:** main (508e28b)

---

## Changed Files (6 files, +158 / -97)

### 1. `GP-Admin/src/pages/Exam/components/CreateExam.jsx`
- **Fixed invalid regex** `/[^a-zA-Z0-9 ,._-:]/g` → `/[^a-zA-Z0-9 ,.\-_:]/g` (escaped hyphen to fix "Range out of order" build error)
- **Added Creator field** — auto-populates from the logged-in user's name (`user.firstName` + `user.lastName`) on create; displays saved creator name on view/edit
- **Added Last Edited By field** — displays the last editor's name from `topicData.updater`; shows "None" placeholder when no edits have been made
- **Both fields are read-only** (disabled inputs)

### 2. `GP-Admin/src/pages/Exam/index.jsx`
- **Moved `getValueFromEvent`** regex sanitization into the `onChange` handler (it was previously a prop on `Input` directly, which is only valid on `Form.Item`)
- **Search input validation** — sanitizes input to allow only `a-zA-Z0-9 ,.-_:` characters

### 3. `GP-API/services/TopicService.js`
- **Imported `User` model** for associations
- **`createTopic`** — now sets `CreatedBy: req.user.userId` from JWT
- **`updateTopic`** — now sets `UpdatedBy: req.user.userId` from JWT on every update
- **`getTopicWithRelations`** — includes `creator` and `updater` User associations (returns `firstName`, `lastName`) in the topic response

### 4. `GP-API/routes/TopicRoute.js`
- **Added `authorize()` middleware** from `AuthMiddleware` to `POST /topics` and `PUT /topics/:id` routes so `req.user` is populated from the JWT token

### 5. `GP-API/routes/GradeRoute.js`
- Formatting/refactoring changes

### 6. `Dockerfile.minio-init`
- Minor fix
