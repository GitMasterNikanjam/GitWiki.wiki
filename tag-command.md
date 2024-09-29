Here's a guide on using Git tags, which are typically used for marking specific commits, such as releases, with version numbers.

### 1. **Creating a Tag Locally**
   Git supports lightweight and annotated tags.

   - **Annotated Tag** (preferred for storing metadata):
     ```bash
     git tag -a <tag-name> -m "Tag message"
     ```
     Example:
     ```bash
     git tag -a v1.0 -m "Release version 1.0"
     ```

   - **Lightweight Tag** (just a pointer, no metadata):
     ```bash
     git tag <tag-name>
     ```
     Example:
     ```bash
     git tag v1.0
     ```

### 2. **Listing Tags**
   To view all tags in the repository:
   ```bash
   git tag
   ```
   For detailed tag information:
   ```bash
   git show <tag-name>
   ```

### 3. **Tagging a Specific Commit**
   You can tag a specific commit (instead of the latest one) by passing the commit hash:
   ```bash
   git tag -a <tag-name> <commit-hash> -m "Tag message"
   ```
   Example:
   ```bash
   git tag -a v1.0 abc123 -m "Tagging commit abc123 as v1.0"
   ```

### 4. **Pushing Tags to a Remote**
   - To push a specific tag to a remote repository:
     ```bash
     git push origin <tag-name>
     ```
   - To push all local tags to the remote repository:
     ```bash
     git push origin --tags
     ```

### 5. **Deleting a Tag Locally**
   To delete a tag locally:
   ```bash
   git tag -d <tag-name>
   ```

### 6. **Deleting a Tag Remotely**
   To delete a tag from a remote repository:
   ```bash
   git push origin --delete <tag-name>
   ```
   Alternatively, you can use:
   ```bash
   git push origin :refs/tags/<tag-name>
   ```

### 7. **Renaming a Tag**
   Git doesn’t provide a direct command to rename tags, so you’ll have to create a new one and delete the old one.

   - Create a new tag with the desired name:
     ```bash
     git tag <new-tag-name> <old-tag-name>
     ```
   - Delete the old tag:
     ```bash
     git tag -d <old-tag-name>
     ```
   - Optionally, push the new tag and delete the old one from the remote:
     ```bash
     git push origin <new-tag-name>
     git push origin --delete <old-tag-name>
     ```

### 8. **Checking Out a Tag**
   If you want to check out a specific tag (this puts your working directory in a "detached HEAD" state, meaning you're not on a branch):
   ```bash
   git checkout <tag-name>
   ```

### 9. **Working with Signed Tags (Optional)**
   If you want to sign your tags using GPG, you can do so:
   ```bash
   git tag -s <tag-name> -m "Tag message"
   ```
   You can verify signed tags later using:
   ```bash
   git tag -v <tag-name>
   ```

### 10. **Viewing Tag Differences**
   To see the changes introduced between two tags:
   ```bash
   git diff <tag1> <tag2>
   ```

### Example Workflow for Tags:
1. **Create an annotated tag** for a release:
   ```bash
   git tag -a v1.0 -m "Release version 1.0"
   ```
2. **Push the tag** to the remote repository:
   ```bash
   git push origin v1.0
   ```
3. **Delete the tag** locally and remotely if needed:
   ```bash
   git tag -d v1.0            # Local delete
   git push origin --delete v1.0   # Remote delete
   ```

Tags are very useful for marking release points or other important commits. Let me know if you need more examples or details!