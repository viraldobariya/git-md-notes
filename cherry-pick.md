## Git `cherry-pick` — Short & Clear Notes

### 🔹 What is Cherry-Pick?

`git cherry-pick` copies a specific commit from one place and applies it to your current branch.

It does **not** merge the whole branch — only selected commit(s).

---

## 🔹 Basic Syntax

```bash
git cherry-pick <commit-hash>
```

---

## 🔹 Example

History:

```
main:     A --- B
feature:  A --- B --- C
```

If you are on `main` and run:

```bash
git cherry-pick C
```

Result:

```
main: A --- B --- C'
```

👉 `C'` is a new commit (new hash)
👉 Same changes as `C`

---

## 🔹 Cherry-Pick Multiple Commits

```bash
git cherry-pick <hash1> <hash2>
```

Or range:

```bash
git cherry-pick A^..D
```

---

## 🔹 If Conflict Happens

Resolve conflict, then:

```bash
git add .
git cherry-pick --continue
```

Abort:

```bash
git cherry-pick --abort
```

---

## 🔹 Important Points

* Creates new commit (new hash)
* Useful for hotfixes
* Does not bring full branch history
* Can cause duplicate commits if misused

---

## 🔥 One-Line Definition

> `git cherry-pick` applies a specific commit’s changes onto your current branch.
