# Collaborative Development and Version Control

## Version control
Tracks changes so you can review history, undo mistakes and work in parallel. **Git** is distributed: each clone has the full history. **GitHub** and **GitLab** host Git repositories.

## Contribution workflow
1. Fork the repository
2. `git clone <url>`
3. `git switch -c my-feature`
4. Make changes, then `git add .`
5. `git commit -m "Add FOSS notes"`
6. `git push -u origin my-feature`
7. Open a pull request and respond to review

## Useful commands
| Command | Purpose |
|---|---|
| `git status` | See changes |
| `git log --oneline` | View history |
| `git pull` | Fetch and integrate updates |
| `git merge <branch>` | Combine branches |

## Good practices
- Read `README.md` and `CONTRIBUTING.md` first
- Keep commits small with clear messages
- Start with issues labelled "good first issue"
- Never commit passwords or API keys