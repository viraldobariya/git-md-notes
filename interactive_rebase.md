# Interactive Rebase (`git rebase -i`)

## 🔹 What is it?

Interactive rebase lets you **edit, clean, reorder, combine, or delete commits** in your branch history.

```bash
git rebase -i HEAD~3
```

👉 Opens last 3 commits in an editor.

---

## 🔹 Example

Current history:

```
A --- B --- C --- D --- E  (feature)
```

Run:

```bash
git rebase -i HEAD~3
```

Editor shows:

```
pick C Commit C
pick D Commit D
pick E Commit E
```

You can change commands:

```
pick C Commit C
squash D Commit D
reword E Commit E
```

---

## 🔹 Available Actions

* `pick` → keep commit
* `reword` → edit commit message
* `edit` → modify commit content
* `squash` → combine with previous commit
* `drop` → delete commit

---

## 🔹 After Rebase

Git rewrites commits → creates **new commit hashes**.

Example result (after squash):

```
A --- B --- C' --- E'  (feature)
```

Old commits are replaced.

---

## 🔹 Why Use It?

✔ Clean messy feature branch
✔ Combine small commits
✔ Fix commit messages
✔ Remove unwanted commits

---

## ⚠ Important Rule

Do NOT use on shared/public branches
(because it rewrites history)

---

## ✅ Final

Interactive rebase = **history editing tool**
Used to clean commits before merging 🚀
