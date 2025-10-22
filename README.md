# Personal Scripts

A collection of utility scripts for development and system administration.

## Scripts

### git-cleanup-branches

Automatically cleans up merged and deleted Git branches, both locally and remotely.

**Features:**
- Detects and removes local branches that have been merged into the main branch
- Identifies branches with merged PRs using GitHub CLI (if available)
- Detects and optionally removes remote branches that have been merged
- Handles squashed and rebased merges via PR detection
- Prunes stale remote-tracking branches
- Safe: prompts for confirmation before deleting branches

**Usage:**
```bash
git-cleanup-branches
```

**Requirements:**
- Git
- GitHub CLI (`gh`) - optional but recommended for better PR detection

## Installation

Add this directory to your PATH or symlink individual scripts to a directory in your PATH:

```bash
# Add to PATH (add to your ~/.bashrc or ~/.zshrc)
export PATH="$PATH:/path/to/bin"

# Or symlink to a directory already in PATH
ln -s /path/to/bin/git-cleanup-branches /usr/local/bin/
```

## License

MIT
