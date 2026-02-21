## Git `bisect` — Short Notes

### 🔹 What is `git bisect`?

`git bisect` is used to **find the commit that introduced a bug**
using **binary search**.

It automatically checks commits between:

* A **good commit** (working)
* A **bad commit** (broken)

---

## 🔹 How It Works

Instead of checking commits one by one:

```id="3v1sqf"
A --- B --- C --- D --- E --- F
```

Git checks middle commit first → reduces search space by half each time.

Fast 🔥

---

## 🔹 Basic Usage

Start bisect:

```bash id="mp87vl"
git bisect start
```

Mark bad commit (current HEAD usually):

```bash id="h1vyv5"
git bisect bad
```

Mark known good commit:

```bash id="mt1x7g"
git bisect good <commit-hash>
```

Git checks out a middle commit.

You test it manually, then say:

```bash id="l6y2nq"
git bisect good
```

or

```bash id="sm3af1"
git bisect bad
```

Repeat until Git finds exact bad commit.

---

## 🔹 Finish

```bash id="d2ap2g"
git bisect reset
```

Returns to original branch.

---

## 🔹 Key Points

* Uses binary search
* Very fast for large history
* Works only if you know a good and bad commit
* Automatically checks out commits

---

## 🔥 One-Line Definition

> `git bisect` finds the commit that introduced a bug using binary search.
