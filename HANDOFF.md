# Handoff — pushing to GitHub

Local repo is at `/home/hnester/projects/jetkvm-mtviki-controller` with one
commit on `main`. I couldn't push to GitHub myself because no `gh` CLI is
installed and no GitHub token was available in the environment.

## Option A — `gh` CLI (recommended, ~1 min)

```bash
# Install gh (Debian/Ubuntu — adapt for your distro)
type -p curl >/dev/null || sudo apt install curl -y
curl -fsSL https://cli.github.com/packages/githubcli-archive-keyring.gpg \
  | sudo dd of=/usr/share/keyrings/githubcli-archive-keyring.gpg
sudo chmod go+r /usr/share/keyrings/githubcli-archive-keyring.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/githubcli-archive-keyring.gpg] https://cli.github.com/packages stable main" \
  | sudo tee /etc/apt/sources.list.d/github-cli.list > /dev/null
sudo apt update && sudo apt install gh -y

# Auth + create + push (run from inside the repo)
cd /home/hnester/projects/jetkvm-mtviki-controller
gh auth login                           # interactive: github.com → HTTPS → browser
gh repo create jetkvm-mtviki-controller --public --source=. --remote=origin --push
```

## Option B — manual (browser + git, ~2 min)

1. Go to https://github.com/new
2. Repo name: `jetkvm-mtviki-controller`
3. Public, no README/license/gitignore (we already have those)
4. Click "Create repository"
5. Then run:

```bash
cd /home/hnester/projects/jetkvm-mtviki-controller
git remote add origin https://github.com/<your-username>/jetkvm-mtviki-controller.git
git branch -M main
git push -u origin main
```

## Once pushed

This file (`HANDOFF.md`) can be deleted from the repo:

```bash
git rm HANDOFF.md && git commit -m "Remove handoff notes" && git push
```
