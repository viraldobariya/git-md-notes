## Git — Does it store full file or diff?

### 🔹 If 1 line changes in a 1000-line file

✔ Git creates a **new blob (full file content)**
✔ It does NOT store just the changed line
✔ Old blob remains for previous commit

---

### 🔹 Why?

Git is **snapshot-based**, not patch-based.

Each commit = snapshot of project state.

---

### 🔹 Why is Git still storage efficient?

1. **Unchanged files reuse old blobs**
2. **Delta compression (git gc)** optimizes similar files internally

---

### ✅ Final

* Change file → new full blob stored
* No change → blob reused
* Internally optimized later with compression
