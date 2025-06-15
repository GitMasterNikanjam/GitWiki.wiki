`git clone` is a Git command used to copy an existing Git repository from a remote source to your local machine. It creates a local copy of the repository, including all its files, branches, and commit history.

### Basic Syntax:
```bash
git clone <repository-url>
```

### Key Features of `git clone`:
1. **Clone the repository**: Copies all the files, branches, tags, and commit history from a remote repository (like GitHub, GitLab, or Bitbucket) to your local system.
   
2. **Create a working directory**: It initializes a working directory that contains the cloned repository’s files.

3. **Default to master/main branch**: By default, it checks out the `main` or `master` branch, but you can specify a branch if you want a different one.

4. **Cloning into a specific directory**:
   ```bash
   git clone <repository-url> <directory>
   ```
   If you want to clone the repository into a specific folder name, you can provide the folder name after the URL.

5. **Cloning with specific branch**:
   You can clone only a specific branch by using:
   ```bash
   git clone -b <branch-name> <repository-url>
   ```

6. **Shallow clone**:
   To save space or reduce download time, you can use a shallow clone to download only the most recent history:
   ```bash
   git clone --depth 1 <repository-url>
   ```

### Example:
```bash
git clone https://github.com/username/repository.git
```

This will create a local copy of the `repository` under a new directory with the same name.

Let me know if you'd like more details or help with specific scenarios!  

---------------

When you run `git clone -b <branch-name> <repository-url>`, it checks out the specified branch after cloning the repository, but it still clones all branches by default. The command only sets the checked-out branch to the one you specified; it doesn't limit the cloning process to that branch alone.

### How to Clone Only One Branch

If you want to clone only a single branch without downloading the others, you can combine the `--single-branch` option with the branch specification:
```bash
git clone --single-branch -b <branch-name> <repository-url>
```

This will clone only the specified branch, and you won't have access to the other branches locally.

### Example:
```bash
git clone --single-branch -b feature-branch https://github.com/username/repository.git
```

This command ensures that only `feature-branch` is cloned and checked out, and other branches are ignored.  

-------------

When you use `git clone --depth 1 <repository-url>`, it performs a **shallow clone**, meaning it only fetches the most recent commit for the default branch (typically `main` or `master`). By default, **only the default branch is cloned** with this option, and **other branches are not included**.

### Key Points:
- **Shallow clone**: Limits the history to just the latest commit, reducing the size of the cloned repository.
- **Branches**: Only the default branch is cloned; other branches do not exist locally.
- **Commit history**: Only the latest commit is available, meaning you cannot see the full commit history.

If you want to clone a specific branch with a shallow clone, you can combine `--depth 1` with `-b <branch-name>`:
```bash
git clone --depth 1 -b <branch-name> <repository-url>
```

### Example:
```bash
git clone --depth 1 -b feature-branch https://github.com/username/repository.git
```

This will shallow clone the `feature-branch` only, with just the most recent commit.

### Summary:
- **`git clone --depth 1`**: Only the default branch and its latest commit are cloned.
- To shallow clone a **specific branch**, use `--depth 1 -b <branch-name>`. 
- **Other branches** will not be included unless explicitly cloned later.  

-------------

## Post-Cloning Commands

After cloning, there are several common actions you may want to take:

- **Check remote repository information**:
  ```bash
  git remote -v
  ```
  This shows the URL of the cloned remote repository.
  
- **List branches**:
  ```bash
  git branch -a
  ```
  This will display all local and remote branches of the cloned repository.

- **Create a new branch**:
  ```bash
  git checkout -b <new-branch-name>
  ```
  After cloning, you can create new branches to work on separate features.

### Summary Table of `git clone` Options:
| Option                       | Description                                                   |
|-------------------------------|---------------------------------------------------------------|
| `git clone <url>`              | Clone the entire repository.                                  |
| `-b <branch>`                  | Clone and checkout a specific branch.                         |
| `--depth <number>`             | Perform a shallow clone with limited history.                 |
| `--single-branch`              | Clone only the specified branch.                              |
| `--bare`                       | Create a bare repository (for use as a remote).               |
| `--mirror`                     | Mirror the entire repository (for replication purposes).      |
| `--recurse-submodules`         | Clone the repository and its submodules.                      |

Let me know if you need help with specific Git clone scenarios or further explanations!   

------------

After cloning a repository that contains **submodules**, you need to initialize and update those submodules to pull in their respective contents. By default, submodules are not automatically cloned when you clone the main repository. Here's what you can do:

### Steps After Cloning a Repository with Submodules

1. **Initialize and Update Submodules**

If you've cloned the repository but haven't initialized the submodules yet, run the following commands:
```bash
git submodule init
git submodule update
```
- **`git submodule init`**: Initializes the submodules, meaning it registers the submodule configurations found in the `.gitmodules` file.
- **`git submodule update`**: Fetches the actual content of the submodules, checking out the correct commit based on the main repository.

You can combine both commands into one for convenience:
```bash
git submodule update --init
```

2. **Clone the Repository and Submodules at the Same Time**

To avoid the need to manually initialize and update submodules after cloning, you can use the `--recurse-submodules` option when cloning:
```bash
git clone --recurse-submodules <repository-url>
```
This command automatically initializes and updates all submodules during the clone.

3. **Update Submodules to Their Latest Commits**

Submodules are linked to specific commits in the main repository. If you want to update submodules to the latest commits from their respective repositories (instead of what the main repo points to), you can use:
```bash
git submodule update --remote
```
- This fetches the latest commits from each submodule's remote repository.

4. **Checking Submodule Status**

To check the status of your submodules and see if they are up-to-date or need to be updated, use:
```bash
git submodule status
```
- This will show the current commit of each submodule and if there are changes that need to be pulled.

5. **Pulling Changes for Submodules**

If the main repository and its submodules have new updates, you can pull updates for both the main repo and the submodules:
```bash
git pull --recurse-submodules
```
This command pulls changes for the main repository and updates the submodules accordingly.

6. **Cloning a Submodule as a Standalone Repo**

You can also treat submodules as standalone repositories. If you want to work on a submodule directly, you can `cd` into the submodule’s directory and use Git commands like it’s a regular repository:
```bash
cd path/to/submodule
git fetch
git checkout <branch>
```

7. **Working with Submodules in Different Branches**

Submodules can be tied to different branches in the main repo. If you switch branches in the main repo, you might need to update the submodules accordingly:
```bash
git checkout <branch-name>
git submodule update --init --recursive
```

### Summary of Common Commands for Submodules

| Command                                    | Description                                                                 |
|--------------------------------------------|-----------------------------------------------------------------------------|
| `git submodule init`                       | Initializes submodules after cloning.                                       |
| `git submodule update`                     | Updates submodules to the commit specified by the main repository.          |
| `git submodule update --init`              | Combines initialization and updating of submodules.                         |
| `git clone --recurse-submodules`           | Clones the repository and its submodules in one step.                       |
| `git submodule update --remote`            | Fetches the latest changes from submodule remotes.                          |
| `git pull --recurse-submodules`            | Pulls changes for both the main repository and its submodules.              |
| `git submodule status`                     | Shows the status of submodules and their respective commits.                |

Let me know if you need help with any specific submodule use cases!  

--------------------------------------

<hr>
<h1>Git Clone with HTTPS and Submodules (One-Time Authentication)</h1>
<p>This guide explains how to clone a GitHub repository <strong>with submodules</strong>, using <strong>HTTPS</strong> and <strong>Personal Access Token (PAT)</strong> so that Git asks for your username and token <strong>only once</strong>.</p>
<hr>
<h2>✅ Step 1: Generate a GitHub Personal Access Token (PAT)</h2>
<ol>
<li>
<p>Go to <a href="https://github.com/settings/tokens">https://github.com/settings/tokens</a></p>
</li>
<li>
<p>Click <strong>"Generate new token (classic)"</strong></p>
</li>
<li>
<p>Select the <code inline="">repo</code> scope ✅</p>
</li>
<li>
<p>Set an expiration date (e.g., 30 days)</p>
</li>
<li>
<p>Click <strong>Generate token</strong> and <strong>copy it</strong> immediately</p>
</li>
</ol>
<hr>
<h2>✅ Step 2: Configure Git to Store Credentials</h2>
<p>Run the following command:</p>
<p><code inline="">git config --global credential.helper store</code></p>
<p>Git will now save your credentials (username and token) in:</p>
<p><code inline="">~/.git-credentials</code></p>
<hr>
<h2>✅ Step 3: Clone Repository with Submodules</h2>
<p>Clone your repo with this command:</p>
<p><code inline="">git clone --recurse-submodules https://github.com/your-username/your-repo.git</code></p>
<p>Then:</p>
<p><code inline="">cd your-repo</code></p>
<p>Git will prompt for:</p>
<ul>
<li>
<p><strong>Username:</strong> Your GitHub username</p>
</li>
<li>
<p><strong>Password:</strong> Paste the <strong>Personal Access Token</strong></p>
</li>
</ul>
<p>Your credentials will be stored and reused for all submodules.</p>
<hr>
<h2>✅ Summary</h2>

Action | Command/Result
-- | --
Save credentials | git config --global credential.helper store
Clone with submodules | git clone --recurse-submodules <repo>
Use Personal Access Token | Paste token as password during HTTPS authentication


<hr>
<h2>🔁 Optional: Clear Saved Credentials</h2>
<p>If you want to remove the saved token later:</p>
<pre><code>git config --global --unset credential.helper
rm ~/.git-credentials
</code></pre>
<hr>
