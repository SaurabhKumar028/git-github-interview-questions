# 2. What is a Git Repository?

## Answer

A Git repository is a directory that contains a project's files
along with Git's metadata and complete history of changes.

A repository allows Git to track changes, store commits, manage
branches, and maintain the history of a project.

## Types of Git Repositories

### 1. Local Repository

A repository stored on your computer.

For example:

```text
MyProject/
├── README.md
├── src/
└── .git/


2. Remote Repository

A remote repository is hosted on a server or platform such as
GitHub. It allows developers to store their code online and
collaborate with other developers.

Example:

Local Repository  →  GitHub Repository
       ↑                    ↑
     Git                  Remote
What is the .git Directory?

When we run:

git init

Git creates a hidden .git directory inside the project.

The .git directory contains important information such as:

Commit history
Branch information
Configuration
References
Git's internal objects

The .git directory is what makes a normal project directory
a Git repository.

How to Create a Git Repository?

For a new local project, use:

git init

This initializes Git in the current directory.

To create a local copy of an existing remote repository, use:

git clone <repository-url>
Example

Suppose we have a project:

my-project/
├── README.md
├── src/
├── questions/
└── .git/

Because the .git directory exists, Git can track changes in
this project.

We can check the repository status using:

git status
Local Repository vs Remote Repository
Local Repository	Remote Repository
Stored on your computer	Stored on a remote server
Can work without internet	Usually accessed through internet
Created using git init	Can be hosted on GitHub
Contains Git history	Used for sharing and collaboration