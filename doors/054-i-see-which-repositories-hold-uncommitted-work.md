# Door 54: I see which repositories hold uncommitted work: a shell script that lists repositories with uncommitted work

- **Date:** November 28, 2026
- **Built:** November 28, 2026
- **Room:** Capture (2 of 7)
- **Gift:** [dirty-repos](https://github.com/SanDiegoAIStudio/dirty-repos)

## What it is

I see which repositories hold uncommitted work. A clean or a wipe takes files that sit only in the working tree, and modified, staged and untracked files are the ones the list is for.

dirty-repos is a shell script for a POSIX shell and git 2.15 or newer. It lists repositories under the folders you name that have modified, staged or untracked files, with a count and a total, and writes nothing into the folders it scans. A repository deeper than its depth limit, a bare repository, and one inside a folder it cannot read are not scanned. Git may run a program named in config or attributes.

It does not report stashes, ignored files or commits never sent to a remote, so a repository that holds only those gets no line.

## Try it today

**The gift:**

[https://github.com/SanDiegoAIStudio/dirty-repos](https://github.com/SanDiegoAIStudio/dirty-repos)

Clone SanDiegoAIStudio/dirty-repos and run the script on the folders that hold your projects. It needs a POSIX shell and git 2.15 or newer.
100 Doors to Recursion https://github.com/LucasCooperBey/100-doors
