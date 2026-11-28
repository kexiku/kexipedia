Rewriting commit history in [[Git]] can be done with `git filter-branch` command.
However, it is not recommended to use due to security vulnerabilities and high risk of unintended changes.

[git-filter-repo](https://github.com/newren/git-filter-repo) is a fast and reliable [[Python]]-based utility officially recommended by the Git project as a modern `git filter-branch` replacement.
It allows users to remove files from commit history, rewrite commit messages, and restructure their repositories.

Unlike `git rebase` or `git commit --amend`, it never changes the `CommitDate` value unless it specified explicitly.

> [!warning]
> Rewriting history changes commit hashes permanently.
> 
> That breaks existing clones, forks, open PRs, tags, and any links or references to specific commits.

## 🛠️ Installation

Download `git-filter-repo` with your [package manager](https://github.com/newren/git-filter-repo/blob/main/INSTALL.md#installation-via-package-manager) or put the [Python script](https://github.com/newren/git-filter-repo/blob/main/git-filter-repo) anywhere in your [[PATH|$PATH]] to run it without installation.

## 🪶 Usage

> [!info]
> `git filter-repo` can be run on freshly cloned repositories only.
> 
> To avoid failing the fresh clone safety check, It's recommended to clone local repositories with `--no-local` flag:
> 
> ```bash
> git clone --no-local repo cloned-repo 
> ```

- Change author information:

```bash
# In ./mailmap:
<new@email.com> <old1@email.com>
New Name <new@email.com> Old Name <old3@email.com>

git-filter-repo --mailmap ./mailmap
```

- Limit history rewriting to the specified commit range:

```bash
git-filter-repo --refs <commit_hash>^..HEAD
```

- Remove a single file from history:

```bash
git-filter-repo --path large-file.zip --invert-paths
```

- Remove many files from history:

```bash
# In ./files-to-remove.txt
./path/to/removed/file1
./path/to/removed/file2
./path/to/removed/file3

git-filter-repo --invert-paths --paths-from-file files-to-remove.txt
```

- Replace text across files (supports [[Regular expressions|regex]]):

```bash
# In ./remove.txt:
SOME_SECRET_KEY==>PUBLIC_KEY
# If you leave the right side of '==>' empty,
# it defaults to replacing the text with '***REMOVED***'

git-filter-repo --replace-text remove.txt
```

- Splitting repo to multiple repositories:

```bash
git-filter-repo --subdirectory-filter new_project/
```

- Apply changes to all branches:

```bash
git-filter-repo -all
```

> [!tip]
> Since `git-filter-repo` removes remotes as a safety measure, you might need to set a [[Git remotes|remote]] URL before pushing:
> 
> ```bash
> git remote set-url origin https://github.com/your-name/your-repo.git
> ```





---

<small>Sources:</small>
<small>• https://www.git-tower.com/learn/git/faq/git-filter-repo</small>
<small>• https://htmlpreview.github.io/?https://github.com/newren/git-filter-repo/blob/docs/html/git-filter-repo.html</small>

