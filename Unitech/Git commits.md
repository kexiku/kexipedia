- Create a commit:

```bash
git commit -m "<message>"
```

- modify the most recent commit:

```bash
git commit --amend
git commit --amend --no-edit # If you don't need to edit the commit message
```

- Change author name:

```bash
git commit --amend --author="username <user@email.com>" --no-edit
```

- Show commit history:

```bash
git log
```

- Show full commit info (both author and committer metadata):

```bash
git log --pretty=fuller
```

- See changes made in last commit:

```bash
git show
git show --name-only # Show only the changed file names
```

- Edit the date of upcoming commit:

```bash
d="2022-10-13 $(date +%H:%M:%S)" # Preserve the current time
export GIT_AUTHOR_DATE="$d"
export GIT_COMMITTER_DATE="$d"

git commit -m "message"
```