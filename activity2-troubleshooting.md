# Activity 2: Troubleshooting — Missing `contact.html` on GitHub

## 1. Diagnosis: What Step Was Skipped?
The modified `contact.html` file was **never staged (`git add`) and committed (`git commit`)** before running `git push`.

When `git status` shows `modified: contact.html` (in the Working Directory), the changes have not yet been moved to the Staging Area or saved as a commit in the local `.git` repository. Because `git push` only uploads **committed** snapshots to GitHub, the remote repository never received the file.

## 2. Fix Using Git Commands
Stage the file, commit it to the local repository, and push to GitHub:

```bash
git add contact.html
git commit -m "Add updated contact.html"
git push origin main
```

*(You can run `git status` afterward to confirm `nothing to commit, working tree clean`.)*

## 3. Short Explanation
Git tracks changes across three stages: the **Working Directory** (where you edit files), the **Staging Area** (where `git add` prepares files for the next snapshot), and the **Local Repository** (where `git commit` permanently records the snapshot). Pushing to GitHub only transmits commits already recorded in the local repository. Skipping `git add` and `git commit` leaves `contact.html` sitting in the Working Directory only, so GitHub stays unchanged after `git push`.
