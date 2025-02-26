Over time, your local Git repository can become cluttered with branches that have been deleted from the remote repository. Cleaning up these branches can help maintain a tidy and organized development environment. In this post, I’ll show you how to identify and delete these outdated branches using both PowerShell and Bash.

**Step 1: Update remote references**
First, make sure your local Git references are up-to-date with the remote repository. This command will fetch updates and prune any branches that no longer exist on the remote:
**Using Bash**

`git fetch --prune`

**Step 2: Identify and delete local branches**
Next, you can identify and delete local branches that no longer exist on the remote in a single pipeline. This command filters out branches marked as gone and deletes them:
**Using Bash**

`git branch -vv | grep 'gone]' | awk '{print }' | xargs git branch -D`