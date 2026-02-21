## Git Reflog — Short Notes

### 🔹 What is `git reflog`?

`git reflog` shows **history of where HEAD has pointed**.

It tracks:

* Commits
* Resets
* Rebases
* Checkouts
* Amend
* Branch moves

Even if commits are no longer in `git log`.

---

### 🔹 Why Is It Useful?

Recover “lost” commits after:

* `git reset --hard`
* `git rebase`
* `git commit --amend`
* Deleted branch

---

### 🔹 Example

```bash
git reflog
```

Output:

```
a1b2c3 HEAD@{0}: reset: moving to HEAD~1
d4e5f6 HEAD@{1}: commit: added feature
```

You can recover:

```bash
git reset --hard d4e5f6
```

---

### 🔹 Key Point

* `git log` → shows commit history
* `git reflog` → shows HEAD movement history

---

### 🔥 One-Line Definition

> `git reflog` is Git’s safety net to recover lost commits.
