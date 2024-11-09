Maybe you see this warning when you want pull a repository:       

```
hint: Pulling without specifying how to reconcile divergent branches is
hint: discouraged. You can squelch this message by running one of the following
hint: commands sometime before your next pull:
hint: 
hint:   git config pull.rebase false  # merge (the default strategy)
hint:   git config pull.rebase true   # rebase
hint:   git config pull.ff only       # fast-forward only
hint: 
hint: You can replace "git config" with "git config --global" to set a default
hint: preference for all repositories. You can also pass --rebase, --no-rebase,
hint: or --ff-only on the command line to override the configured default per
hint: invocation.
```
This message is from Git, reminding you to specify how you want to handle merging changes when pulling from a remote branch. You have a few options for configuring this behavior:

1. **Merge (default strategy)**:
   - This merges the changes from the remote branch into your local branch with a merge commit.
   ```bash
   git config pull.rebase false
   ```
   
2. **Rebase**:
   - This applies your local changes on top of the pulled changes, creating a cleaner, linear history without a merge commit.
   ```bash
   git config pull.rebase true
   ```

3. **Fast-Forward Only**:
   - This only pulls if there are no local commits that would cause a merge. If your branch is behind but has no unique commits, it will just fast-forward. Otherwise, it will fail.
   ```bash
   git config pull.ff only
   ```

To apply the setting globally for all repositories, add `--global`:

```bash
git config --global pull.rebase false    # for merge
git config --global pull.rebase true     # for rebase
git config --global pull.ff only         # for fast-forward only
```

Alternatively, you can specify the pull strategy for a single pull command by appending one of the options:

- **Merge**:
  ```bash
  git pull --no-rebase
  ```
- **Rebase**:
  ```bash
  git pull --rebase
  ```
- **Fast-Forward Only**:
  ```bash
  git pull --ff-only
  ``` 

Choose the strategy that fits your workflow best.
