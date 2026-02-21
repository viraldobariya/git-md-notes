## `git cat-file` (Very Short)

Used to **inspect Git objects** (blob, tree, commit).

### 🔹 Common Usage

```bash
git cat-file -t <hash>   # shows object type
git cat-file -p <hash>   # pretty prints content
git cat-file -s <hash>   # shows object size
```

---

### ✅ Purpose

View internal objects stored in `.git/objects/`
(Blob, Tree, Commit)
