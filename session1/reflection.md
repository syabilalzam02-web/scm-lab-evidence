# Session 1 Reflection — Git Fundamentals and Repository Operations

## Reflection Questions

### Q1. Why is a commit history useful when maintaining software?
A commit history provides a chronological record of every change made to a project, including who made it, when it happened, and why. During software maintenance, this allows developers to quickly trace when a regression or bug was introduced by inspecting past snapshots and diffs rather than guessing across the entire codebase. For example, in my `scm-lab-evidence` repository, if an application started tracking sensitive environment variables or stopped ignoring build artifacts, I could inspect commits like `0c032a9` (`Add .gitignore`) or `9e57953` (`Add student name to README`) to verify the exact state of the files at each milestone and safely revert or patch the issue.

### Q2. Explain the difference between Git and GitHub using your two repositories as examples.
Git is the local distributed version control software installed on my MacBook Air that tracks file changes, manages branches, and stores commit snapshots inside my local `scm-lab-evidence` folder without needing an internet connection. GitHub, on the other hand, is a cloud-based hosting and collaboration platform that stores remote copies of Git repositories and adds web-based workflows such as pull requests and automated checks. For instance, `skills-introduction-to-github` was hosted on GitHub to run automated GitHub Actions bot reviews on my pull request, while `scm-lab-evidence` began as a purely local Git repository before being linked to GitHub as a remote (`origin`) to synchronize work with a simulated teammate.

### Q3. In the GitHub Skills exercise you worked on a branch and used a pull request instead of changing `main` directly. What risk does this reduce?
Working on a separate feature branch (`my-first-branch`) and opening a pull request reduces the risk of introducing untested, incomplete, or breaking changes directly into the stable `main` branch. By isolating changes on a branch first, developers can verify their work and run automated checks or peer code reviews inside the pull request before anything is merged into production. This prevents a single mistake from corrupting the shared codebase that other team members rely on.

### Q4. State which of your commands changed only your computer and which changed GitHub.
Commands such as `git init`, `git add`, `git commit`, `git switch`, `git merge`, `git branch -d`, and `git restore` operated strictly on my local computer, modifying only my working tree, staging area, and local `.git` repository history. In contrast, `git push` uploaded my local commits to the remote `scm-lab-evidence` repository on GitHub, while `git clone` and `git pull` communicated with GitHub over the network to download remote repository data and integrate new commits onto my machine.

---

## Part 1 Concept Table

| Term | One-Sentence Definition |
| :--- | :--- |
| **Repository** | The project folder together with its full commit history and version-tracking metadata. |
| **Working tree (working directory)** | The actual project files and folders currently checked out on your computer that you view and edit. |
| **Staging area (index)** | The list of modified or new changes selected with `git add` to be included in the next commit. |
| **Commit** | A saved snapshot of staged files at a point in time, recorded with a message, author, and date. |
| **Branch** | A movable pointer to a line of commits that allows parallel work without affecting other branches. |
| **Merge** | The process of combining the commit history and changes of two branches together. |
| **Remote** | A copy of the repository hosted on another server, such as `origin` on GitHub. |
| **Push / Pull / Clone** | **Push** uploads commits to a remote; **Pull** downloads and integrates new commits from a remote; **Clone** copies a remote repository to your computer for the first time. |
