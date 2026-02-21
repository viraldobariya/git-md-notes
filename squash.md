# Git Squash — Clear & Beginner Friendly

## 🔹 What is Git Squash?

**Squash = Combine multiple commits into one single commit.**

Instead of this:

```
A --- B --- C --- D
```

You make it:

```
A --- E
```

Where **E = B + C + D combined**

---

# 🔹 Why Do We Squash?

When learning or working, we often make many small commits:

* added login
* fixed typo
* fixed bug
* removed console.log

Before merging to `main`, we clean them into one meaningful commit:

> "Implemented login feature with fixes"

This keeps **clean and professional history**.

---

# 🔹 Important Concept

Squashing:

* Rewrites history
* Creates a new commit hash
* Deletes old commit references
* Is safe before pushing
* Needs force push if already pushed

---

# 🔹 How To Squash (Most Common Way)

## Step 1: Squash Last 3 Commits

```bash
git rebase -i HEAD~3
```

Git opens editor like:

```
pick a1b2c3 commit1
pick d4e5f6 commit2
pick g7h8i9 commit3
```

Change to:

```
pick a1b2c3 commit1
squash d4e5f6 commit2
squash g7h8i9 commit3
```

Save & close.

Git will:

* Combine commits
* Ask for final commit message
* Create ONE new commit

Done ✅

---

# 🔹 What Does "squash" Actually Do Internally?

It:

1. Takes changes of commit2
2. Adds them on top of commit1
3. Takes changes of commit3
4. Adds them too
5. Creates new commit

Old commits become unreachable.

---

# 🔹 Squash vs Merge

### Normal Merge

Keeps all commits:

```
feature:
A-B-C

main:
A-M
```

### Squash Merge

```
feature:
A-B-C

main:
A-S
```

Only ONE commit added.

---

# 🔹 When Should You Squash?

✅ Before Pull Request
✅ Cleaning messy commit history
✅ Combining small fix commits
❌ Avoid on shared branch after others pulled

---

# 🔹 When NOT To Squash

* On public/shared branches
* If teammates already pulled
* Without understanding force push

---

# 🔹 After Squashing (If Already Pushed)

You must do:

```bash
git push --force
```

Because history changed.

Better option:

```bash
git push --force-with-lease
```

Safer version.

---

# 🔹 Real Life Example

You worked 2 hours and made:

```
added login
fix login
fix login again
fix typo
remove debug
```

Final clean history:

```
Add login feature
```

This is why squash is powerful.

---

# 🔥 Final Simple Definition

> Git squash = rewriting multiple small commits into one clean commit to maintain professional history.

---

If you want next, I can explain:

* Squash vs Fixup
* Squash with diagram (deep internal view)
* Squash interview explanation
* Visual memory trick for exams

Just tell me 👍
