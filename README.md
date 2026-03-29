# Where's Your HEAD At? exploit repo

This repository is meant to be pushed to a public Git host and then supplied to the challenge service.

## Files
- `headlocation/HEAD` : points to a missing object ID, forcing Git to try a promisor fetch.
- `headlocation/config` : allows `ext::` and sets the promisor remote URL to run `/flagout > HEAD.txt`.
- `headlocation/objects/info/.keep` and `headlocation/refs/heads/.keep` : ensure the required directories exist after clone.

## Usage
Create a fresh repo with these files, commit, push to GitHub/GitLab, then submit the `.git` URL to the challenge.

Example:
```bash
cd exploit_repo
git init
git add .
git -c user.name=x -c user.email=x@x commit -m init
git branch -M main
git remote add origin https://github.com/USER/REPO.git
git push -u origin main
```
