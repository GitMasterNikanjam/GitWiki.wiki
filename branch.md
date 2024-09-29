Here’s a guide on common Git branch commands for creating, deleting, and managing branches both locally and remotely:

### 1. **Creating a Branch Locally**
   To create a new branch locally:
   ```bash
   git branch <branch-name>
   ```
   This creates a new branch but does not switch to it. To create and switch to a new branch:
   ```bash
   git checkout -b <branch-name>
   ```

### 2. **Listing Branches**
   To see all branches (both local and remote):
   ```bash
   git branch           # Local branches
   git branch -a        # All branches (local and remote)
   ```

### 3. **Switching Branches**
   To switch to a different branch:
   ```bash
   git checkout <branch-name>
   ```
   With Git 2.23 and newer, you can also use:
   ```bash
   git switch <branch-name>
   ```

### 4. **Pushing a Branch to a Remote**
   After creating a branch locally, to push it to the remote repository:
   ```bash
   git push origin <branch-name>
   ```

### 5. **Deleting a Branch Locally**
   Once you no longer need a branch locally, delete it:
   ```bash
   git branch -d <branch-name>       # Use this if the branch has been merged
   git branch -D <branch-name>       # Use this to force-delete the branch
   ```

### 6. **Deleting a Branch Remotely**
   To delete a branch from the remote repository:
   ```bash
   git push origin --delete <branch-name>
   ```

### 7. **Renaming a Branch**
   To rename the current branch:
   ```bash
   git branch -m <new-branch-name>
   ```
   To rename another branch:
   ```bash
   git branch -m <old-branch-name> <new-branch-name>
   ```

### 8. **Tracking a Remote Branch**
   To set up a local branch to track a remote branch:
   ```bash
   git checkout --track origin/<remote-branch-name>
   ```

### 9. **Merging Branches**
   To merge another branch into your current branch:
   ```bash
   git merge <branch-name>
   ```

### 10. **Checking Remote Tracking Branches**
   To see all branches that track remote branches:
   ```bash
   git branch -r
   ```

### 11. **Pulling and Fetching from Remote Branches**
   - To update your local repository with the latest changes from the remote without merging:
     ```bash
     git fetch
     ```
   - To pull changes and merge them into your current branch:
     ```bash
     git pull
     ```

### 12. **Force Pushing a Branch**
   If you need to forcefully push changes to a remote branch (overwriting history):
   ```bash
   git push origin <branch-name> --force
   ```

### Example Workflow:
1. **Create a new branch** for a feature:
   ```bash
   git checkout -b feature/my-new-feature
   ```
2. **Push the branch** to the remote repository:
   ```bash
   git push origin feature/my-new-feature
   ```
3. After the feature is done, **merge it** into the main branch:
   ```bash
   git checkout main
   git merge feature/my-new-feature
   ```
4. **Delete the branch locally** and remotely:
   ```bash
   git branch -d feature/my-new-feature      # Local delete
   git push origin --delete feature/my-new-feature   # Remote delete
   ```

Let me know if you need more details!