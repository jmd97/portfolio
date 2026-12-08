# React + Vite

This template provides a minimal setup to get React working in Vite with HMR and some ESLint rules.

Currently, two official plugins are available:

- [@vitejs/plugin-react](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react) uses [Oxc](https://oxc.rs)
- [@vitejs/plugin-react-swc](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react-swc) uses [SWC](https://swc.rs/)

## React Compiler

The React Compiler is not enabled on this template because of its impact on dev & build performances. To add it, see [this documentation](https://react.dev/learn/react-compiler/installation).

## Expanding the ESLint configuration

If you are developing a production application, we recommend using TypeScript with type-aware lint rules enabled. Check out the [TS template](https://github.com/vitejs/vite/tree/main/packages/create-vite/template-react-ts) for information on how to integrate TypeScript and [`typescript-eslint`](https://typescript-eslint.io) in your project.


# GitHub Setup & Troubleshooting
## 1. Find out your GitHub Email
Copy the exact GitHub-provided `noreply` address. It may look like `12345678+USERNAME@users.noreply.github.com`.

## 2. Initialize and Configure Repo 
```bash
git init
git config --local user.name "YOUR NAME"
git config --local user.email "NOREPLY_EMAIL"
git remote add origin https://USERNAME@github.com/USERNAME/REPOSITORY.git
```

## 3.  Create a GitHub Personal Access Token (PAT)
[Create a token](https://github.com/settings/personal-access-tokens) for the selected repo, add 
| Setting | Recommended value |
|---|---|
| Token name | Project name - Mac |
| Expiration | 90 days, or your preferred permitted duration |
| Resource owner | Repository owner |
| Repository access | Only select repositories |
| Selected repositories | The project you are setting up |
| Repository permissions: Contents | Read and write |
| Repository permissions: Metadata | Read-only (automatic) |

Copy it! You will never see it again.

## 4. Configure macOS Keychain for this repository
```bash
git config --local --replace-all credential.helper ""
git config --local --add credential.helper osxkeychain
git config --local credential.useHttpPath true
```

## 5. Make the initial Commit
Make sure the ```.gitignore``` includes the nodes_modules then

```bash
git status
git add .
git diff --cached --stat
git commit -m "Initial commit"
```

When prompted for a password, paste your personal access token you created in step 3.

## Troubleshooting
### Repo not found

- Confirm the repo exists and you are using the correct GitHub account.
- Check that your token has access to this repository 
- Check or correct the remote URL

### Invalid username or token / Authentication failed

- Use your PAT, not your GitHub password.
- Verify the token is unexpired, belongs to the correct account, includes this repository, and has Contents: Read and write.
- Manage or replace tokens at https://github.com/settings/personal-access-tokens.

```bash
git remote set-url origin https://USERNAME@github.com/USERNAME/portfolio.git
git config --local credential.username USERNAME
git config --local credential.useHttpPath true
git -c credential.helper= push -u origin main
```
Paste the valid PAT at the password prompt. 

If that works then save the credentials
```bash
git config --local --replace-all credential.helper ""
git config --local --add credential.helper osxkeychain
git push -u origin main
```
### GH007: Your push would publish a private email address

Use your GitHub no-reply email.

```bash
git config --local user.email "NOREPLY_EMAIL"
git status
git commit --amend --reset-author --no-edit
git push -u origin main
```

Only amend if the latest commit is unpublished, is the only affected commit, and no unintended changes are staged. Multiple affected commits require additional history corrections. Keep email privacy enabled.

### Source refspec main does not match any

```bash
git status
git branch --show-current
git log -1 --oneline
```

Make an initial commit if none exists. Use your actual branch name if it is not `main`.

### Non-fast-forward / remote contains work

```bash
git fetch origin
git status
git log --oneline --graph --all -20
```

Review and integrate the remote changes before pushing. Do not blindly force-push.```

# GitHub Setup & Troubleshooting
## 1. Find out your GitHub Email
Copy the exact GitHub-provided `noreply` address. It may look like `12345678+USERNAME@users.noreply.github.com`.

## 2. Initialize and Configure Repo 
```bash
git init
git config --local user.name "YOUR NAME"
git config --local user.email "NOREPLY_EMAIL"
git remote add origin https://USERNAME@github.com/USERNAME/REPOSITORY.git
```

## 3.  Create a GitHub Personal Access Token (PAT)
Create a token for the selected repo, add 
| Setting | Recommended value |
|---|---|
| Token name | Project name - Mac |
| Expiration | 90 days, or your preferred permitted duration |
| Resource owner | Repository owner |
| Repository access | Only select repositories |
| Selected repositories | The project you are setting up |
| Repository permissions: Contents | Read and write |
| Repository permissions: Metadata | Read-only (automatic) |

Copy it! You will never see it again.

## 4. Configure macOS Keychain for this repository
```bash
git config --local --replace-all credential.helper ""
git config --local --add credential.helper osxkeychain
git config --local credential.useHttpPath true
```

## 5. Make the initial Commit
Make sure the ```.gitignore``` includes the nodes_modules then

```bash
git status
git add .
git diff --cached --stat
git commit -m "Initial commit"
```

When prompted for a password, paste your personal access token you created in step 3.

## Troubleshooting
### Repo not found

- Confirm the repo exists and you are using the correct GitHub account.
- Check that your token has access to this repository 
- Check or correct the remote URL

### Invalid username or token / Authentication failed

- Use your PAT, not your GitHub password.
- Verify the token is unexpired, belongs to the correct account, includes this repository, and has Contents: Read and write.
- Manage or replace tokens at https://github.com/settings/personal-access-tokens.
- If Git is using an old token, configure Keychain, then clear the cached credential for this repository:

```bash
printf 'protocol=https\nhost=github.com\nusername=USERNAME\npath=USERNAME/REPOSITORY.git\n\n' | git credential reject
git push -u origin main
```

Paste the valid PAT at the password prompt. Use the actual repository owner in the `path` field. For organization repositories, check token approval if needed.

### GH007: Your push would publish a private email address

Use your GitHub no-reply email.

```bash
git config --local user.email "NOREPLY_EMAIL"
git status
git commit --amend --reset-author --no-edit
git push -u origin main
```

Only amend if the latest commit is unpublished, is the only affected commit, and no unintended changes are staged. Multiple affected commits require additional history corrections. Keep email privacy enabled.

### Source refspec main does not match any

```bash
git status
git branch --show-current
git log -1 --oneline
```

Make an initial commit if none exists. Use your actual branch name if it is not `main`.

### Non-fast-forward / remote contains work

```bash
git fetch origin
git status
git log --oneline --graph --all -20
```

Review and integrate the remote changes before pushing. Do not blindly force-push.