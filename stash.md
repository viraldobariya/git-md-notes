# Git Stash — Markdown Notes (Clear + Beginner Friendly)

---

## 🔹 What is `git stash`?

`git stash` temporarily saves your **uncommitted changes** and makes your working directory clean.

Think of it as:

> 📦 "Put my current work aside, I’ll come back later."

---

## 🔹 Why We Need Stash?

Without stash:

* Uncommitted changes stay in working directory
* They follow you when switching branches (if no conflict)
* Or Git blocks checkout if conflict happens

Stash solves this by:

* Saving changes
* Cleaning working directory
* Letting you switch branches safely

---

# 🔹 What Happens Without Stash?

You modify file:

```bash
echo "hello" >> file.txt
```

Now:

* Working directory → Modified
* Not committed

If you run:

```bash
git checkout feature
```

Two possibilities:

### ✅ If no conflict

Changes move with you to `feature`

### ❌ If conflict possible

Git blocks checkout:

```
error: Your local changes would be overwritten
```

---

# 🔹 Basic Stash Command

```bash
git stash
```

What happens internally:

* Saves working directory changes
* Saves staged changes
* Resets working directory to last commit
* Moves HEAD unchanged

---

# 🔹 After Stash

Before stash:

```
Modified files
```

After stash:

```
Working directory clean
```

You can now switch branches safely.

---

# 🔹 See Stash List

```bash
git stash list
```

Example output:

```
stash@{0}
stash@{1}
```

---

# 🔹 Apply Stash

```bash
git stash apply
```

* Applies latest stash
* Keeps stash in list

---

# 🔹 Apply and Remove

```bash
git stash pop
```

* Applies latest stash
* Removes it from stash list

---

# 🔹 Stash Specific Entry

```bash
git stash apply stash@{1}
```

---

# Important Options

Stash including untracked:

```bash
git stash -u
```

Include ignored:

```bash
git stash -a
```

Stash only Unstaged

```bash
git stash --keep-index
```

Stash only Staged

```bash
git stash push --staged
```

---

# 🔹 What Happens Internally?

When you stash:

Git creates:

* A hidden commit
* Stored in special reference: `refs/stash`

It saves:

* Working directory state
* Index state

But branch pointer does NOT move.

---

# 🔹 Important Points

* Stash does NOT create normal commit in branch
* Stash is local (not pushed)
* Stash is temporary
* Can cause conflicts when applying

---

# 🔹 When To Use Stash

✅ Quick branch switch
✅ Emergency bug fix
✅ Dirty working directory
✅ Experiment temporarily

---

# 🔹 When NOT To Use

❌ Long term storage
❌ As replacement for commits
❌ On shared workflow

---

# 🔥 Final Comparison

| Without Stash           | With Stash              |
| ----------------------- | ----------------------- |
| Changes follow branch   | Clean switch            |
| Possible checkout error | No checkout error       |
| Working directory dirty | Working directory clean |

---

# 🧠 Memory Rule

> Stash = Temporary invisible commit that cleans your working directory.

---

If you want next:

* Deep internal diagram (HEAD, index, stash commit)
* Interview explanation of stash
* Difference: stash vs commit vs reset
