# vim-cheatsheet

Vim motions operators and text objects

A small dependency-free git cheatsheet with **20 entries** — one page each, plus a
searchable index.

## Contents

- [git status](entries/01-git-status.html)
- [git log --oneline --graph](entries/02-git-log-oneline-graph.html)
- [git branch -a](entries/03-git-branch-a.html)
- [git switch -c feature](entries/04-git-switch-c-feature.html)
- [git switch -](entries/05-git-switch.html)
- [git add -p](entries/06-git-add-p.html)
- [git commit --amend](entries/07-git-commit-amend.html)
- [git stash push -m wip](entries/08-git-stash-push-m-wip.html)
- [git stash pop](entries/09-git-stash-pop.html)
- [git fetch --prune](entries/10-git-fetch-prune.html)
- [git pull --rebase](entries/11-git-pull-rebase.html)
- [git merge --no-ff topic](entries/12-git-merge-no-ff-topic.html)
- [git rebase -i HEAD~3](entries/13-git-rebase-i-head-3.html)
- [git revert &lt;sha&gt;](entries/14-git-revert-sha.html)
- [git reset --hard HEAD~1](entries/15-git-reset-hard-head-1.html)
- [git cherry-pick &lt;sha&gt;](entries/16-git-cherry-pick-sha.html)
- [git tag -a v1.0 -m release](entries/17-git-tag-a-v1-0-m-release.html)
- [git push -u origin main](entries/18-git-push-u-origin-main.html)
- [git blame -L 10,20 file](entries/19-git-blame-l-10-20-file.html)
- [git worktree add ../wt hotfix](entries/20-git-worktree-add-wt-hotfix.html)

## Run it

```
open index.html        # no build step, no server
```

Or serve it: `python3 -m http.server 8000`

## Layout

```
index.html          index with live search
entries/            one page per entry
data/entries.json   the data behind the pages
assets/style.css    dark theme
assets/app.js       search filter
tests/              smoke checks
```

## License

MIT — see [LICENSE](LICENSE).
