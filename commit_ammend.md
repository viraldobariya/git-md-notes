## Git `commit --amend` — Short Notes

### 🔹 What It Does

* Modifies the **last commit**
* Rewrites commit history
* Creates a **new commit hash**

---

### 🔹 Common Uses

1. **Change last commit message**

```bash
git commit --amend
```

2. **Add forgotten changes to last commit**

```bash
git add file.txt
git commit --amend
```

Instead of creating a new commit, it updates the previous one.

---

### 🔹 Internally

Old commit:

```
A --- B
```

After amend:

```
A --- B'
```

👉 `B` is replaced by `B'`
👉 New hash generated

---

### 🔹 Important Warning ⚠

* If already pushed → need:

```bash
git push --force-with-lease
```

* Avoid amending shared/public commits

---

### 🔹 Simple Definition

> `git commit --amend` edits the most recent commit instead of creating a new one.
