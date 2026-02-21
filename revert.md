Here’s a clear breakdown of `git revert` in Git:

---

### **1. What `git revert` does**

* `git revert` **undoes changes introduced by a specific commit** by creating a **new commit** that reverses those changes.
* **Important:** It **does not delete history**. Instead, it adds a new commit that "negates" a previous commit.

---

### **2. Syntax**

```bash
git revert <commit-hash>
```

* `<commit-hash>` → the SHA of the commit you want to undo.

Optional flags:

* `-n` → do not commit immediately (stages the revert for manual commit)
* `--no-edit` → uses the default commit message without opening an editor

---

### **3. Example**

Suppose you have this history:

```
A - B - C - D (HEAD)
```

* You want to undo commit `C`:

```bash
git revert C
```

After revert, history becomes:

```
A - B - C - D - C'
```

* `C'` is a **new commit** that undoes changes made by `C`.

---

### **4. When to use**

* Safe way to undo changes on **public/shared branches**.
* Preferable over `git reset` in shared repos because it **does not rewrite history**.

---

### **5. Notes**

* If `C` touched the same lines as later commits, you may get **merge conflicts** during revert.
* Reverting a revert is possible:

```bash
git revert <revert-commit-hash>
```

This effectively **restores** the original changes.

---

If you want, I can make a **small diagram showing the difference between `git revert` and `git reset`**, which makes it visually super clear.

Do you want me to do that?
