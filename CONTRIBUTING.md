# Contributing to Organization Repositories

## Getting started

### Repository access

Clone only the repository (or repositories) required for the work you are performing. There is no need to clone every repository in the Organization unless your task spans multiple projects. If you are unsure, please ask the Team Lead.

**To clone a repository:**

1. Find the desired repository in the Organization github. Click on the "code" button. Ensure "SSH" is selected, then click the copy button on the right.

![github main](./screenshots/clone_repo_1.png)

2. Open your terminal. `cd` to your desired directory and run `git clone` and paste the copied SSH address:

![github clone](./screenshots/clone_repo_2.png)

Your repository should now be cloned to your desired directory.

## Standard task workflow

**Before** you start working on a task **every time**

```bash
git checkout main
git pull origin main
git checkout -b feature/name-of-your-task

# if dependencies have changed or on first setup
npm install
npm run dev
```

The above steps acheive the following:

- `git checkout main` ensures you're on the main branch
- `git pull origin main` ensures you have the latest repo changes
- `git checkout -b feature/name-of-your-task` creates your feature branch from the updated `main` branch.
- `npm install` does not need to be run every single time. Run it after first cloning the repo and if there are any changes in dependencies

## Branch Naming

Use standardized branch naming that follows the following naming conventions:

**Note:** branch descriptions should be in kebab-case

```
feature/<branch-description>
fix/<branch-description>
chore/<branch-description>
```

Examples:

```
feature/navigation-bar-dropdown
fix/dropdown-animation
chore/update-navbar-links
```

## Commit Messages

When you are ready to commit your work and push to main, follow these steps:

```bash
git status
git add .
git commit -m "<type>: <short description>"
git push -u origin feature/name-of-your-task
```

**Note:** you can also use the long-form `git commit` to write the commit message in your desired console text editor.

Commit messages should follow these standard conventions:

- Subject line <= 50 characters
- For `<type>` use:
  - feat
  - fix
  - chore
- Use [imperative mood](https://www.scribbr.com/verbs/imperative-mood/) for the `<short description>`
  - Example: `feat: add navigation menu links`
- Body of Commit (if using a long-form commit with `git commit`) wrapped at 72 characters
- Capitalize the first letter of the subject line. Do not end with a period.
- Commit messages should explain "What" and "Why," not "How"
- Make small commits that focus on a single distinct change.

**Note: Remember to NEVER commit directly to `main`**. You should always be working
on a feature branch and open a Pull Request to `main`

### Creating a Pull Request (PR)

When you have committed your change, follow these steps to open a PR:

1. Go to the repository GitHub page and ensure the base branch is `main`
2. Open the PR
3. Submit the PR

**Note:** A PR must have two reviews before it can be merged. The author of the PR cannot be one
of the reviewers

## Code Style Guide

This section is dedicated to code style conventions. Following these conventions
will allow styling consistency across all contributions from group members.

### Code formatting

We will use the [Prettier](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode) extension in VS Code. Prettier Formatter for Visual Studio Code. Prettier is an opinionated code formatter. It enforces a consistent style by parsing your code and re-printing it with its own rules that take the maximum line length into account, wrapping code when necessary. Please ensure this extension is installed in your VS Code instance.

### Naming Conventions

We will follow standard naming conventions for JavaScript and React. See details
below. If you do not understand these conventions, please get clarification from
the Team Lead.

#### Variables and Functions

Variables and functions will use camelCase.

Examples:

```
const iAmAVariable;
function thisIsAFunction();
```

#### React Components

React components use PascalCase. This allows React to distinguish them from regular
HTML tags. Note that the function name is capitalized.

Example:

```
function ThisIsAReactFunction();
```

#### Constants

Use SCREAMING_SNAKE_CASE for all constants

Example:

```
I_AM_A_CONSTANT = 12345
```

#### Comments

Explain the **Why** not the "what." Don't rexplain code that is self-explanitory.
Use comments to explain why a decision was made.  
If you have any unfinished work that is pushed up the repo, comment with **TODO:**
If there is a known issue, mark it with a **FIXME** comment.
