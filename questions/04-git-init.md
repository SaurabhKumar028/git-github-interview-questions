# What is `git init` and What Does It Do?

`git init` is a Git command used to **initialize an existing directory as a Git repository**.

When we run `git init` inside a project folder, Git creates a hidden **`.git` directory**. This directory contains the information Git needs to track the project's changes, commits, branches, and configuration.

After running `git init`, the folder becomes a **local Git repository**.

## Syntax

```bash
git init
```

You can also initialize a specific directory:

```bash
git init project-name
```

## Example

Suppose we have a normal project:

```text
my-project/
├── index.html
├── style.css
└── script.js
```

If we open the terminal inside `my-project` and run:

```bash
git init
```

Git creates a hidden `.git` directory:

```text
my-project/
├── .git/
├── index.html
├── style.css
└── script.js
```

Now `my-project` is a Git repository.

## What Happens After `git init`?

When `git init` is executed:

1. Git creates a hidden `.git` directory.
2. The directory becomes a local Git repository.
3. Git starts managing the repository's history and configuration.
4. The existing files are **not automatically committed**.
5. We can use `git add` and `git commit` to save changes.

For example:

```bash
git init
git add .
git commit -m "Initial commit"
```

## Important Point

`git init` **does not create a GitHub repository**.

It only creates a **local Git repository on your computer**.

If you want to connect the local repository to GitHub, you can add a remote:

```bash
git remote add origin <repository-url>
```

Then you can push your commits to GitHub:

```bash
git push -u origin main
```

## `git init` vs GitHub Repository

| `git init`                     | GitHub Repository                                    |
| ------------------------------ | ---------------------------------------------------- |
| Creates a local Git repository | Stores a repository remotely                         |
| Creates a `.git` directory     | Hosted on GitHub                                     |
| Works on your computer         | Accessible online                                    |
| Does not require GitHub        | Requires a GitHub account to create/manage on GitHub |

## Important Interview Points

* `git init` initializes a directory as a **Git repository**.
* It creates a hidden **`.git` directory**.
* It does **not automatically commit existing files**.
* It does **not create a GitHub repository**.
* It is generally used when starting Git tracking for an existing local project.
* An already initialized Git repository usually does **not need `git init` again**.

## Simple Way to Remember

> **`git init` = Start Git tracking for a local project.**

## Conclusion

`git init` is the command used to create a **new local Git repository**. It creates the `.git` directory, which stores the information required by Git to manage the project's version history.
