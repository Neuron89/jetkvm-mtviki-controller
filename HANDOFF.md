# Handoff — pushing to GitHub

Local repo is at `/home/hnester/projects/jetkvm-mtviki-controller` with commits
on `main`. `gh` CLI is installed at `~/.local/bin/gh` (v2.65.0). Push is blocked
on GitHub authentication, which needs your interactive browser flow.

## One-liner when you return

```bash
cd /home/hnester/projects/jetkvm-mtviki-controller
~/.local/bin/gh auth login                                                          # github.com → HTTPS → "Login with a web browser" → paste one-time code
~/.local/bin/gh repo create jetkvm-mtviki-controller --public --source=. --remote=origin --push
```

Three prompts, ~30 seconds. The `auth login` step opens a browser with a code
to paste; the `repo create` step makes the GitHub repo, wires it as `origin`,
and pushes `main` — all in one command.

## Optional: put `gh` on your PATH permanently

```bash
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc
```

Then restart your shell and you can drop the `~/.local/bin/` prefix.

## After it's pushed

Delete this file:

```bash
git rm HANDOFF.md && git commit -m "Remove handoff notes" && git push
```
