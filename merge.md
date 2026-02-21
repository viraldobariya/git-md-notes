# Git Merge — In-Depth Notes (With Examples)

## 🔹 What is `git merge`?

Combines another branch into your **current branch**.

```bash
git switch main
git merge feature
```

👉 Merges `feature` into `main`

---

# 🔹 How Git Decides What to Merge

Git finds the **merge base** (common ancestor) and performs a **3-way merge**:

Compare:

* Base → Current branch
* Base → Incoming branch

---

# 🔹 1️⃣ Fast-Forward Merge

### Example

```
A --- B --- C  (main)
               \
                D --- E  (feature)
```

If `main` didn’t change after branching:

```bash
git merge feature
```

Result:

```
A --- B --- C --- D --- E  (main)
```

✔ No merge commit
✔ Just moves branch pointer

Force merge commit:

```bash
git merge --no-ff feature
```

---

# 🔹 2️⃣ Three-Way Merge (Diverged Branches)

### Example

```
        C --- F (main)
       /
A --- B
       \
        D --- E (feature)
```

Now both branches changed.

```bash
git merge feature
```

Result:

```
        C --- F
       /       \
A --- B         M (merge commit)
       \       /
        D --- E
```

✔ Creates **merge commit (M)**
✔ Has **two parents**

---

# 🔹 3️⃣ Merge Conflict

If both branches change same line:

```
<<<<<<< HEAD
main change
=======
feature change
>>>>>>> feature
```

Steps:

```bash
# Fix manually
git add file.txt
git commit
```

---

# 🔹 4️⃣ `--allow-unrelated-histories`

### When is it needed?

When branches have **completely different root commits**.

Example:

Repo A:

```
A --- B
```

Repo B:

```
X --- Y
```

Trying to merge:

```bash
git merge other-branch
```

Error:

```
fatal: refusing to merge unrelated histories
```

Fix:

```bash
git merge other-branch --allow-unrelated-histories
```

👉 Forces Git to merge even though there is **no common ancestor**.

Common use cases:

* Merging two separate repositories
* Pulling into repo initialized separately

---

# 🔹 Other Important Options

### Squash merge

```bash
git merge --squash feature
```

✔ Combines changes
❌ No merge commit
❌ No branch history preserved

---

### Abort merge

```bash
git merge --abort
```

---

# 🔹 Internally (Object Level)

A merge creates:

* New tree object
* New commit object
* Two parent pointers
* New blobs if files changed

---

# ✅ Final Summary

* `git merge` integrates branches
* Fast-forward if no divergence
* 3-way merge if diverged
* Conflicts must be resolved manually
* `--allow-unrelated-histories` merges branches with no common ancestor
* Merge preserves full history

---

If you want, I can also give a merge vs rebase comparison with diagrams.
