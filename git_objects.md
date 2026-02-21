## Yes ✅ — Both are stored inside `.git/objects/`

Inside `.git/objects/` Git stores **all object types**:

### 🔹 1️⃣ Blob objects

→ File contents

### 🔹 2️⃣ Tree objects

→ Directory structure

### 🔹 3️⃣ Commit objects

→ Metadata (author, message, parent, pointer to tree)

---

## 🔹 Structure Example

```
.git/
 └── objects/
      ├── ab/1234...  (blob)
      ├── cd/5678...  (tree)
      ├── ef/9012...  (commit)
```

Each is stored separately by its hash.

---

## ✅ Final

✔ Commit objects → inside `.git/objects/`
✔ Blob objects → inside `.git/objects/`
✔ Tree objects → inside `.git/objects/`
✔ Everything in Git = object stored by hash
