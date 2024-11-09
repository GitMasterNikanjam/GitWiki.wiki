To rename a directory in a Git repository without losing the history of the files inside, you can use the `git mv` command, which preserves the history by moving files within the Git structure. Here’s how to do it:

1. **Use `git mv` to rename the directory**:
   ```bash
   git mv old-directory-name new-directory-name
   ```

   This command moves the directory and all its contents to the new name, preserving the history of each file.

2. **Commit the changes**:
   ```bash
   git commit -m "Renamed directory from old-directory-name to new-directory-name"
   ```

3. **Push the changes to the remote repository** (if needed):
   ```bash
   git push origin branch-name
   ```

Now, all file histories are preserved in the new directory path. If you view the logs (`git log`), you’ll see the full history of each file as if they were always in the renamed directory.