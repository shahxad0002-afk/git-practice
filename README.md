# git-practice

A hands-on sandbox repository for practicing Git commands, commits, branches, merge conflict resolution, `.gitignore` rules, and GitHub workflows. Designed as a low-risk workspace to build muscle memory before applying the same habits to production or client codebases.

## Overview

This repository tracks practical exercises from local version control through remote synchronization with [GitHub](https://github.com) using [Git](https://git-scm.com/doc). Rather than focusing on a single finished application, it emphasizes repeatable command-line workflows, clean commit history, and troubleshooting real-world setup or sync issues.

## What You Will Practice

- **Initialization & Status:** Inspecting working tree state, untracked files, and branch tracking (`git status`, `git log`).
- **Staging & Commits:** Crafting focused snapshots (`git add`, `git commit -m "..."`) and reviewing diffs.
- **Branching & Switching:** Creating feature or experiment branches, renaming default branches (`git branch -M main`), and keeping `main` clean.
- **Merging & Conflict Resolution:** Integrating divergent histories (`git pull`, `git merge`), inspecting conflict markers, resolving files like `.gitignore`, and completing merges.
- **Remotes & Authentication:** Connecting local repositories to GitHub via SSH (`git remote add origin`, `git remote -v`), verifying connectivity (`ssh -T git@github.com`), and pushing/pulling changes.
- **Ignoring Noise:** Maintaining `.gitignore` patterns so build artifacts, OS files, and local secrets stay out of version control.

## Repository Structure

```text
git-practice/
├── .gitignore
├── README.md
└── notes/
