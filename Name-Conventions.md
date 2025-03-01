# Repository Naming Conventions

---

## 🔄 Workflow Overview

1. You have an issue that you will work on.
2. You create a branch for that issue using the conventions outlined below.
3. You add your issue/ticket in the **Project** section found in our repository and set it as **In Progress**.
4. You work on the issue:
    - Try to commit as frequently as possible, whether you are adding, deleting, or editing.
    - **Keep commits small and clear**; avoid committing large chunks of code at once.
    - Follow the commit message conventions outlined below.
    - Feel free to push after any number of commits!
5. Once you finish working on it, merge your branch into the `main` branch:
    - Create a **Pull Request (PR)** to merge your work into `main`.
    - Follow the PR naming convention.
    - Resolve any potential merge conflicts.
    - Wait for the PR to be reviewed.
    - Once approved, the **PR owner must close it** and delete the previous branch. Each issue should have its own branch.

---

## 📌 Naming Conventions

### 🔹 Branch Naming Conventions

#### General Structure:
```
<GITHUB-TASK-ID>/<INITIALS>-<SHORT-DESCRIPTION>
```
- `<GITHUB-TASK-ID>`: The task ID from GitHub **(without the `#` symbol)**.
- `<INITIALS>`: Your initials.
- `<SHORT-DESCRIPTION>`: A concise branch description using **dashes (-) instead of spaces**.

#### Example:
```
12/YD-navbar-alignment
```

---

### 🔹 PR Title Naming Convention

#### **Type List:**
- `feat/` → For a new feature.
- `fix/` → For a bug fix.
- `chore/` → For maintenance or refactoring.

#### **General Structure:**
```
<GITHUB-TASK-ID>-<TYPE>: <DESCRIPTION>
```

#### Example:
```
#39 - feat: Adding user authentication
```

---

### 🔹 PR Description Structure

```md
### Summary
Provide a short description of what changes are introduced.

### Changes Made
- Change 1
- Change 2
- …

### Testing Instructions
Steps to verify that the changes work as expected.

### Screenshots (if applicable)
Attach screenshots showing the change (usually for frontend work).

### Additional Notes
Anything else relevant for the reviewers to know.
```

---

### 🔹 Commit Message Conventions

- **Commits should be small and focused on a specific change.**
- Use **icons** to indicate the type of change:
    - `[+]` → Added
    - `[-]` → Removed
    - `[~]` → Fixed

#### **General Structure:**
```
<GITHUB-TASK-ID> - <ICON> - Clear description of the changes.
```

#### Example:
```
#1 - [+] Added OAuth login support in Login.jsx
```
