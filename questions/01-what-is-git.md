# 1. What is Git?

## Answer

Git is a **distributed version control system (DVCS)** used to track changes in source code and other files.

It allows developers to save different versions of a project, work on multiple features using branches, collaborate with other developers, and return to previous versions when required.

Unlike a centralized version control system, Git gives every developer a **complete local copy of the repository and its history**.

## Why is Git used?

Git is mainly used to:

- Track changes in a project
- Maintain the history of changes
- Create and manage branches
- Allow multiple developers to work on the same project
- Revert unwanted changes
- Work offline because the repository is available locally

## Important Git Concepts

- **Repository:** Contains project files and Git history.
- **Commit:** A snapshot of changes saved in Git history.
- **Branch:** An independent line of development.
- **Merge:** Combines changes from different branches.
- **Remote:** A Git repository hosted somewhere else, such as GitHub.

## Example

Suppose a developer is working on a login feature.

Instead of directly changing the main project, they can create a branch:

```bash
git switch -c login-feature