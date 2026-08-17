# What is a Git Repository?

A **Git repository** is a storage location where Git keeps track of all the files and the **complete history of changes** made to a project.

When we initialize a folder as a Git repository using `git init`, Git creates a hidden **`.git` folder** inside it. This `.git` folder contains important information such as **commits, branches, HEAD, configuration, and the history of the project**.

For example, suppose we have:

```text
my-project/
├── index.html
├── style.css
└── script.js

After running:

git init

Git creates:

my-project/
├── .git/
├── index.html
├── style.css
└── script.js

The presence of the .git folder means my-project is now a Git repository.

A Git repository can be:

`Local repository` — stored on your computer.
`Remote repository` — stored on a service such as GitHub.

For example, you are currently working with a local repository on your computer and pushing its changes to your GitHub remote repository.

Simple way to remember

A Git repository is a project folder managed by Git that stores the project's files and their complete