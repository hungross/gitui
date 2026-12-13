<h1 align="center">Gitui - Keyboard-Driven Git Client for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-2b8a3e?style=flat" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2ea44f?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-8957e5?style=flat" alt="Release v1.0"></p>

<p align="center"><i>Gitui - terminal git client, keyboard git workflow, commit staging tool, branch management, Windows git UI</i></p>

<p align="center"><img src="./assets/cover.png" alt="Gitui on Windows, reference page banner" width="100%"></p>

<h2 align="center">💻 Download and Install</h2>

<p align="center">
  <a href="https://hungross.github.io/gitui/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Gitui

Gitui is a terminal-based Git client built in Rust by the Gitui project. It runs inside Windows Terminal or PowerShell and exposes staging, committing, branching, and merging through a keyboard-driven interface. All operations map to standard Git, so the resulting repository state stays identical to command-line usage.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 version 1809 | Windows 11 22H2 or later |
| CPU | 1 GHz dual-core x64 | 2 GHz quad-core x64 |
| RAM | 2 GB | 4 GB |
| Network | Any connection for fetch and push | Broadband for large clones |
| Storage | 50 MB for the binary | 500 MB free for repo cache |
| Terminal | Windows Terminal or PowerShell 5.1 | Windows Terminal with UTF-8 codepage |

## Recipes

### Recipe 1: Stage only part of a changed file
​
Commit a single hunk instead of an entire modified file.

1. Open the repo by running `gitui` in the repository root.
2. Press `2` to focus the Files panel and select the changed file.
3. Press `Enter` to open the hunk view.
4. Move to the target hunk with `j`/`k` and press `s` to stage it.

**Gotcha:** Hunk-level staging writes to the index only. The file on disk stays fully modified until you commit.

### Recipe 2: Create and push a feature branch

Branch off main, commit work, and publish the branch in one pass.

1. Press `b` to open the branch list, then `n` for a new branch.
2. Type the branch name and confirm with `Enter`.
3. Stage changes in the Files panel and press `c` to commit.
4. Press `P` to push, then confirm the upstream prompt for the new branch.

**Gotcha:** Pushing a new branch asks you to set upstream. Decline the prompt and the branch exists only locally.

### Recipe 3: Amend the last commit message

Fix a typo in the message of the most recent commit without adding a new one.

1. Press `2` to open the Log panel and select the top commit.
2. Press `a` to amend.
3. Edit the message in the input dialog and press `Enter` to save.

**Gotcha:** Amending rewrites the commit hash. Do not amend commits already pushed to a shared branch without coordinating.

### Recipe 4: Resolve a merge conflict

Complete a merge that stopped on conflicting files.

1. Start the merge from the branch panel with `m`, choosing the source branch.
2. When Gitui reports conflicts, open the Files panel and select each conflicted file.
3. Edit the file in your editor, save, then press `s` to stage the resolution.
4. Press `c` to commit the merge once all files are staged.

**Gotcha:** Gitui stages what is on disk. Save the editor buffer before staging or you stage the unresolved markers.

### Recipe 5: Discard local changes to one file

Throw away uncommitted edits and restore a file from HEAD.

1. Press `2` to focus the Files panel and select the modified file.
2. Press `d` to discard changes.
3. Confirm in the dialog that appears.

**Gotcha:** Discarding is not undoable inside Gitui. Copy the file elsewhere first if the edit might be needed.

### Recipe 6: Search commit history by message

Find the commit that introduced a change using log search.

1. Press `2` to open the Log panel.
2. Press `/` to start a search.
3. Type part of the commit message and press `Enter`.
4. Use `n` to jump to the next match.

**Gotcha:** Search matches commit messages, not diffs. For content search use `git log -S` outside Gitui.

## FAQ
​
### Does Gitui require Git to be installed separately?

Yes. Gitui is a front end and calls the system `git` binary. Install Git for Windows first and confirm `git --version` works in the same terminal.

### Can Gitui edit rebase or interactive rebase steps?

Gitui supports basic history operations such as amend and reset. Complex interactive rebase is not exposed in the interface, so run `git rebase -i` from the terminal for that.

### Where does Gitui store its configuration?

Settings live in a `key_bindings.ron` and related config files under your user profile. Paths are shown in the help panel, and key bindings can be remapped there.

### Does Gitui work over SSH with key-based authentication?

Yes. Gitui delegates transport to the system Git, so SSH keys, credential helpers, and `~/.ssh/config` entries apply exactly as they do on the command line.

## Notes

Gitui is developed by the Gitui open-source project and is not affiliated with Microsoft or Git. Git for Windows is a separate project maintained by its own contributors. Feature availability can differ between Gitui releases, so check the changelog for your installed version.

<!-- m:f2cc102bcd -->
