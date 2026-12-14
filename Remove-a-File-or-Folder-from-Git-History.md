# Remove a File or Folder from Git History

This guide removes a file or directory from every commit in a Git repository using [`git-filter-repo`](https://github.com/newren/git-filter-repo). Rewriting history changes commit IDs and requires a force push.

## 1. Identify the path

Use the path relative to the repository root, with forward slashes. For example:

```text
Datasheets/manual.pdf
PCB_Project/History/
```

For a folder, include the trailing slash. If a file or folder was renamed, include every old and new path with another `--path` option.

## 2. Make a backup and use a fresh clone

First, make sure your current work is committed or safely backed up. From the existing repository, you can save all refs to a bundle:

```bash
git bundle create ../repository-backup.bundle --all
```

Then clone the repository into a new, empty sibling directory. Do not reuse a directory from a previous attempt:

```bash
git clone https://github.com/OWNER/REPOSITORY.git repository-clean
cd repository-clean
```

If `repository-clean` already exists, choose another new directory name or inspect and remove that old directory only after confirming it contains nothing you need.

## 3. Remove the path from all rewritten history

Remove one file:

```bash
git filter-repo --path "Datasheets/manual.pdf" --invert-paths
```

Remove one folder:

```bash
git filter-repo --path "PCB_Project/History/" --invert-paths
```

Remove multiple paths in one run:

```bash
git filter-repo --path "Datasheets/manual.pdf" --path "old/location/manual.pdf" --invert-paths
```

`git-filter-repo` may remove the `origin` remote as a safety measure. This is expected. Check the result before pushing:

```bash
git log --all --oneline -- "PCB_Project/History/"
git remote -v
```

The first command should produce no commits mentioning that path. If it does, verify the path spelling and whether renamed paths also need to be removed.

## 4. Prevent the path from being committed again

Add the path to a file named exactly `.gitignore` at the repository root. For example:

```gitignore
PCB_Project/History/
```

Do not name it `.gitignore.txt`. Then commit the ignore rule:

```bash
git add .gitignore
git commit -m "Ignore generated history files"
```

## 5. Restore the remote and push the rewritten branch

If `git remote -v` shows no remote, add the repository URL:

```bash
git remote add origin https://github.com/OWNER/REPOSITORY.git
```

Replace `main` below with the branch you intend to update (for example, `master`). Confirm the branch and remote first:

```bash
git branch --show-current
git remote -v
```

Then push the rewritten branch:

```bash
git push --force-with-lease origin main
```

If this reports `stale info`, fetch the current remote state and inspect it before trying again:

```bash
git fetch origin
git log --oneline --graph --decorate --all -20
```

If the remote branch contains commits you need, stop and reconcile them before pushing. If you have confirmed that replacing the remote branch with your cleaned history is intended, use:

```bash
git push --force origin main
```

This overwrites the remote branch history. Do not force-push a branch that someone else updated unless you have coordinated the rewrite. If tags or additional branches also need the rewritten history, update those refs deliberately; do not blindly force-push every ref.

## After the push

- Ask collaborators to make a fresh clone, or carefully reset their local branches to the rewritten remote history.
- The old objects may still exist in other clones, forks, caches, or repository hosting backups for some time.
- If the removed file contained passwords, tokens, private keys, or other secrets, revoke or rotate them. Removing a secret from Git history does not make an exposed credential safe again.

## Common errors

**“This does not look like a fresh clone”**: run the command in a fresh clone. Use `--force` only when you have a verified backup and understand that it rewrites the current repository in place.

**“Destination path already exists”**: the clone did not happen. The following commands may still run in an already-existing directory if you continued entering commands. Check `pwd` and `git rev-parse --show-toplevel` to confirm which repository you are changing.

**“stale info” from `--force-with-lease`**: your local tracking information does not match the remote. Fetch and inspect the remote before deciding whether a force push is still appropriate.
