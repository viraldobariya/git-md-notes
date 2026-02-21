# Git Rebase — Clear, In-Depth (Compact)

---

## 🔹 What is `git rebase`?

Rebase **moves (replays) your commits onto another base commit**, creating new commits.

```bash
git switch feature
git rebase main
```

---

## 🔹 Example

Initial state:

```
A --- B --- C   (main)
       \
        D --- E (feature)
```

`feature` branched from **B**.

Run:

```bash
git rebase main
```

### What Git does:

1. Finds merge base = **B**
2. Temporarily removes D, E
3. Moves `feature` to C
4. Replays D, E on top of C

Result:

```
A --- B --- C --- D' --- E'  (feature)
```

⚠ D' and E' are **new commits (new hashes)**
Old D, E are no longer referenced.

---

## 🔹 Key Concept

Rebase =
“Take my changes and pretend I started from the latest main.”

Creates **linear history**.

---

## 🔹 Rebase vs Merge (Core Difference)

### Merge

```
Creates merge commit
History shows branches
Safe for shared branches
```

### Rebase

```
No merge commit
History becomes straight line
Rewrites commit hashes
```

---

## 🔹 Conflict During Rebase

If conflict occurs:

```bash
# Fix conflict
git add .
git rebase --continue
```

Abort:

```bash
git rebase --abort
```

Rebase stops at each conflicting commit.

---

## 🔹 Interactive Rebase (History Editing)

```bash
git rebase -i HEAD~3
```

Used to:

* squash commits
* edit commit messages
* drop commits
* reorder commits

Great before merging feature branch.

---

## 🔹 Important Rule ⚠

❌ Do NOT rebase shared/public branch
✔ Safe for local feature branches

Because rebase changes commit hashes → requires force push.

---

## ✅ Final Understanding

Rebase:

* Replays commits onto new base
* Creates new commit objects
* Makes history linear
* Powerful but rewrites history
