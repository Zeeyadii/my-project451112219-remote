# Git & GitHub Workflow

![Git Logo](https://git-scm.com/images/logos/downloads/Git-Logo-2Color.png)

## Basic Commands
| Command | Purpose |
|---------|---------|
| `git init` | Create a new repository |
| `git add <file>` | Stage changes |
| `git commit -m "msg"` | Save a snapshot |
| `git branch <name>` | Create a branch |
| `git switch <name>` | Switch branch |
| `git merge <name>` | Merge a branch |
| `git remote add origin <url>` | Link remote repo |
| `git push -u origin master` | Upload to GitHub |

## Workflow
1. Create a repository
2. Edit files and **stage** them
3. **Commit** with a clear message
4. Work in **branches**, then **merge**
5. **Push** to GitHub

## Resolving Conflicts
- Open the conflicted file
- Remove `<<<<<<<`, `=======`, `>>>>>>>`
- `git add` then `git commit`
