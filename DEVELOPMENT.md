# Development Setup Guide

This guide sets up your computer to work on the GitHub Actions workflows and composite actions in `.github/` that build **QLDSK**.

Setup takes a few minutes. After that, every `git commit` checks your files and fixes what it can, so you catch mistakes on your machine instead of in a failed GitHub Actions run.

---

## The Toolbox

| Tool | What it does | Configuration |
| --- | --- | --- |
| [`pre-commit`](https://pre-commit.com) | Runs the other tools on every commit | `.pre-commit-config.yaml` |
| [`pinact`](https://github.com/suzuki-shunsuke/pinact) | Pins third-party GitHub Actions to exact commit SHAs, so a moved or hijacked tag can't change what runs | `.pinact.yaml` |
| [`yamlfmt`](https://github.com/google/yamlfmt) | Formats `YAML` files (indentation, line endings, whitespace) | `.yamlfmt` |
| [`yamllint`](https://github.com/adrienverge/yamllint) | Reports `YAML` errors and bad practices that formatting can't fix | `.pre-commit-config.yaml` |

> [!NOTE]
> You don't install `yamllint` yourself. `pre-commit` downloads it the first time it runs.

---

## Before You Start

Check that these work:

- [x] **Git**: `git --version` prints a version
- [x] **GitHub CLI**: `gh --version` prints a version ([install guide](https://github.com/cli/cli#installation))
- [x] **GitHub CLI login**: `gh auth status` shows you're logged in. If not, run `gh auth login`.

> [!TIP]
> `pinact` uses your GitHub CLI login for its GitHub API calls. Without it, you'll quickly hit the API rate limit.

---

## Step 1: Install the Tools

Follow the section for your operating system.

### Linux (Ubuntu)

```bash
# 1. Create a folder for personal programs
mkdir -p ~/.local/bin

# 2. Install pre-commit
sudo apt install pre-commit

# 3. Install yamlfmt (same version as in .pre-commit-config.yaml)
mkdir -p /tmp/yamlfmt && cd /tmp/yamlfmt
gh release download v0.21.0 -R google/yamlfmt -p 'yamlfmt_0.21.0_Linux_x86_64.tar.gz' -p '*checksums.txt' --clobber
sha256sum --ignore-missing -c ./*checksums.txt
tar -xzf yamlfmt_0.21.0_Linux_x86_64.tar.gz -C ~/.local/bin yamlfmt
cd -

# 4. Install pinact (latest version)
mkdir -p /tmp/pinact && cd /tmp/pinact
gh release download -R suzuki-shunsuke/pinact -p 'pinact_linux_amd64.tar.gz' -p '*checksums.txt' --clobber
sha256sum --ignore-missing -c ./*checksums.txt
tar -xzf pinact_linux_amd64.tar.gz -C ~/.local/bin pinact
cd -
```

Each `sha256sum` line must print `OK`. If one doesn't, the file is corrupted or has been tampered with. Delete it and download it again.

Then add `~/.local/bin` to your shell's `PATH`:

```bash
# For zsh (use ~/.bashrc instead if you use bash)
grep -q 'HOME/.local/bin' ~/.zshrc || echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.zshrc
source ~/.zshrc
```

> [!NOTE]
> On ARM machines, replace `Linux_x86_64` with `Linux_arm64`, and `linux_amd64` with `linux_arm64`.

### macOS

```bash
brew install pre-commit yamlfmt suzuki-shunsuke/pinact/pinact
```

### Windows

Run this in **PowerShell**:

```powershell
# 1. Install pre-commit
pip install pre-commit

# 2. Create a folder for personal programs
New-Item -ItemType Directory -Force "$HOME\bin" | Out-Null

# 3. Install yamlfmt (same version as in .pre-commit-config.yaml)
gh release download v0.21.0 -R google/yamlfmt -p 'yamlfmt_0.21.0_Windows_x86_64.*' -D $env:TEMP --clobber
tar -xf (Get-ChildItem "$env:TEMP\yamlfmt_0.21.0_Windows_x86_64.*").FullName -C "$HOME\bin" yamlfmt.exe

# 4. Install pinact (latest version)
gh release download -R suzuki-shunsuke/pinact -p 'pinact_windows_amd64.*' -D $env:TEMP --clobber
tar -xf (Get-ChildItem "$env:TEMP\pinact_windows_amd64.*").FullName -C "$HOME\bin" pinact.exe

# 5. Add the folder to your user PATH (permanently)
$userPath = [Environment]::GetEnvironmentVariable('Path', 'User')
[Environment]::SetEnvironmentVariable('Path', "$userPath;$HOME\bin", 'User')
```

Close and reopen your terminal so it picks up the new `PATH`.

> [!IMPORTANT]
> The `pinact` hook runs through `bash`, so commit from **Git Bash** or any terminal where `bash` is available. [Git for Windows](https://gitforwindows.org) includes it.

---

## Step 2: Check the Installation

Each of these commands should print a version number:

```bash
pre-commit --version
yamlfmt -version
pinact --version
```

If one prints `command not found`, see **Troubleshooting**.

---

## Step 3: Turn On the Hooks

From the root of the repository, run this **once**:

```bash
pre-commit install
```

Then run every check on the whole repository:

```bash
pre-commit run --all-files
```

The first run is slower because `pre-commit` downloads what it needs. Later runs take a few seconds.

---

## Everyday Use

Commit as usual:

```bash
git add .
git commit -m "Describe your change"
```

The hooks run in this order:

1. Basic checks confirm that the `YAML` syntax is valid, no merge conflict markers are left, files end with a newline, and lines have no trailing whitespace and use LF endings.
2. `pinact` pins any new third-party action to its commit SHA.
3. `yamlfmt` formats the files.
4. `yamllint` reports any remaining problems.

### When a Commit Is Stopped

A stopped commit usually means a tool changed something in your files. To finish the commit:

1. Read the output to see which hook changed or reported something.
2. Review the changes with `git diff`.
3. Stage them and commit again:

   ```bash
   git add .
   git commit -m "Describe your change"
   ```

`yamllint` only reports problems. Fix the line it points to, then commit again.

---

## Common Tasks

### Run the checks without committing

```bash
# On every file
pre-commit run --all-files

# On specific files
pre-commit run --files .github/workflows/*.yml

# Only one tool
pre-commit run yamllint --all-files
```

### Add a new third-party action

Use the version tag from the action's documentation:

```yaml
- uses: actions/checkout@v7
```

When you commit, `pinact` replaces the tag with its commit SHA and keeps the version as a comment:

```yaml
- uses: actions/checkout@<40-character-sha> # v7.0.1
```

> [!IMPORTANT]
> Keep the `# vX.Y.Z` comments. Dependabot reads them for its weekly update pull requests (see `.github/dependabot.yml`), and `pinact` uses them to check that each SHA matches its version.

### Check that every pin is correct

```bash
GITHUB_TOKEN="$(gh auth token)" pinact run --check --verify
```

If it prints nothing, every pin is correct.

### Skip one hook for a single commit

```bash
SKIP=pinact git commit -m "Describe your change"
```

### Skip all hooks (emergencies only)

```bash
git commit --no-verify -m "Describe your change"
```

> [!WARNING]
> No CI job runs these checks, so anything you skip stays unchecked. Run `pre-commit run --all-files` as soon as you can.

---

## Keeping the Tools Up to Date

- `pre-commit` hooks: run `pre-commit autoupdate`, then review the changes to `.pre-commit-config.yaml`.
- `yamlfmt`: when `autoupdate` changes its `rev:`, install that version using **Step 1** so your binary matches the configuration.
- `pinact`: repeat its part of **Step 1** to get the latest version.
- Pinned actions: review and merge Dependabot's weekly pull requests.

---

## Troubleshooting

| Problem | Solution |
| --- | --- |
| `command not found: yamlfmt` or `pinact` | The install folder isn't on your `PATH`. Repeat the `PATH` part of **Step 1**, then open a new terminal. |
| `pip install` fails with `externally-managed-environment` (Ubuntu) | Use `sudo apt install pre-commit` or `pipx install pre-commit`. |
| `pinact` fails with `API rate limit exceeded` | Log in with `gh auth login`. |
| `bash: command not found` when committing (Windows) | Commit from **Git Bash**, or add Git's `bin` folder to your `PATH`. |
| Hooks don't run on commit | Run `pre-commit install` again from the repository root. |
| A hook fails for no clear reason | Clear the `pre-commit` cache with `pre-commit clean`, then run `pre-commit run --all-files`. |
