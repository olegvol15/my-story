---
title: "tipun"
description: "A deterministic terminal coach for zsh and bash that suggests simpler, equivalent shell commands. No AI."
status: live
started: 2026-10-13
logo: "./tipun-logo.svg"
stack: [Rust, clap, zsh, bash]
links:
  - label: GitHub
    href: https://github.com/olegvol15/tipun
  - label: v0.1.6 release
    href: https://github.com/olegvol15/tipun/releases/tag/v0.1.6
key: TIP
tickets:
  - title: "Shell lexer and parser: words, quotes, pipes, redirections and pipeline stages"
    status: done
    done: 2026-10-18
    href: https://github.com/olegvol15/tipun/pull/8
  - title: "First rewrite rule: drop the useless cat in front of grep, head, tail, sort and uniq"
    status: done
    done: 2026-10-28
    href: https://github.com/olegvol15/tipun/pull/11
  - title: "sort | uniq to sort -u, grep | wc -l to grep -c, and the analyze command"
    status: done
    done: 2026-11-01
    href: https://github.com/olegvol15/tipun/pull/15
  - title: "Release v0.1.0: zsh hook, prebuilt binaries for macOS and Linux, redirects kept in suggestions"
    status: done
    done: 2026-11-07
    href: https://github.com/olegvol15/tipun/releases/tag/v0.1.0
  - title: "One-line install script that downloads the right binary and checks its SHA-256"
    status: done
    done: 2026-11-07
    href: https://github.com/olegvol15/tipun/pull/19
  - title: "Keep tips working with harmless grep aliases, like the one oh-my-zsh defines"
    status: done
    done: 2026-11-07
    href: https://github.com/olegvol15/tipun/pull/20
  - title: "Flag bundling: ls -l -a to ls -la, rm -r -f to rm -rf"
    status: done
    done: 2026-11-07
    href: https://github.com/olegvol15/tipun/pull/21
  - title: "Modern git: checkout -b to switch -c, checkout -- file to restore, stash save to stash push -m"
    status: done
    done: 2026-11-08
    href: https://github.com/olegvol15/tipun/pull/25
  - title: "Understand && chains, so tips can span more than one command"
    status: done
    done: 2026-11-10
    href: https://github.com/olegvol15/tipun/pull/31
  - title: "Merge repeated commands: touch a && touch b to touch a b, repeated git add into one"
    status: done
    done: 2026-11-10
    href: https://github.com/olegvol15/tipun/pull/33
  - title: "cd .. && cd .. to cd ../.."
    status: done
    done: 2026-11-11
    href: https://github.com/olegvol15/tipun/pull/34
  - title: "git branch x && git checkout x to git switch -c x"
    status: done
    done: 2026-11-11
    href: https://github.com/olegvol15/tipun/pull/35
  - title: "Update itself once a day in the background"
    status: done
    done: 2026-11-07
    href: https://github.com/olegvol15/tipun/pull/23
  - title: "Bash integration"
    status: done
    done: 2026-11-12
    href: https://github.com/olegvol15/tipun/pull/38
  - title: "mkdir a && mkdir a/b to mkdir -p a/b"
    status: done
    done: 2026-11-18
    href: https://github.com/olegvol15/tipun/pull/40
  - title: "git stash apply && git stash drop to git stash pop"
    status: done
    done: 2026-11-29
    href: https://github.com/olegvol15/tipun/pull/47
  - title: "git log --pretty=oneline --abbrev-commit to git log --oneline"
    status: done
    done: 2026-12-01
    href: https://github.com/olegvol15/tipun/pull/48
  - title: "egrep and fgrep to grep -E and grep -F"
    status: done
    done: 2026-12-05
    href: https://github.com/olegvol15/tipun/pull/52
  - title: "Drop the useless cat in front of awk, jq, shasum and other tools that read a file"
    status: done
    done: 2026-12-13
    href: https://github.com/olegvol15/tipun/pull/55
  - title: "Release v0.1.6"
    status: done
    done: 2026-12-13
    href: https://github.com/olegvol15/tipun/releases/tag/v0.1.6
---

tipun watches the commands you run in zsh or bash and occasionally suggests a simpler way to write the same one:
`cat app.log | grep ERROR` becomes `grep ERROR app.log`.

It uses no AI, and nothing leaves your machine. Every suggestion comes from a hand-written rule. A custom fail-closed parser reads each command, and tipun stays silent on anything it doesn't fully understand.

A tip only appears if the rewrite gives the same output, the same file changes and the same exit status. Each rule is checked by tests that run both commands on real files and compare the results, on macOS and Linux. A missed tip is fine; a wrong one is not.

There are around twenty rewrites so far:

- Text pipelines: unneeded `cat` (into grep, wc, sort, awk, jq, shasum and more), `sort | uniq` to `sort -u`, `grep | wc -l` to `grep -c`, `egrep` to `grep -E`.
- Git: `checkout -b` to `switch -c`, `checkout --` to `restore`, `stash apply && stash drop` to `stash pop`, `log --pretty=oneline --abbrev-commit` to `log --oneline`.
- Shell habits: `ls -l -a` to `ls -la`, `mkdir a && mkdir a/b` to `mkdir -p a/b`, `cd .. && cd ..` to `cd ../..`.

It runs before every prompt with no startup work and has a single dependency. There are prebuilt binaries for macOS and Linux, and it updates itself once a day in the background. Install it with one line:

```
curl -fsSL https://raw.githubusercontent.com/olegvol15/tipun/main/install.sh | sh
```
