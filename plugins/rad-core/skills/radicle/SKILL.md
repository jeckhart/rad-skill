---
name: radicle
description: This skill should be used when the user asks to "initialize a radicle repo", "rad init", "create a patch", "open a patch", "rad patch", "clone from radicle", "rad clone", "work with radicle issues", "rad issue", "start radicle node", "rad node", "seed a repository", "sync with radicle", "push to radicle", "collaborate on radicle", or mentions RIDs, DIDs, patches, seeding, or peer-to-peer code collaboration.
---

# Radicle

Radicle is a decentralized, peer-to-peer code collaboration protocol built on Git. It enables sovereign code hosting using cryptographic identities and a gossip-based network.

## Core Concepts

- **RID** (Repository ID): Globally unique URN, e.g. `rad:z31hE1wco9132nedN3mm5qJjyotna`
- **NID** (Node ID): Device identifier on the network
- **DID** (Decentralized Identifier): Self-sovereign identity, e.g. `did:key:z6Mkhp7VU...`
- **Delegates**: Maintainers who can sign and manage repository metadata
- **Seeding**: Hosting/replicating a repository across the network
- **Patches**: Git-based collaborative objects (like pull requests) with revision history

## Quick Reference

| Task | Command |
|------|---------|
| Check identity | `rad self` |
| Current repo RID | `rad .` |
| Node status | `rad node status` |
| Initialize repo | `rad init --name "name" --description "desc" --public --no-confirm` |
| Clone | `rad clone rad:<RID>` |
| Create patch | `git push rad HEAD:refs/patches` (title/body via `-o patch.message="..."`) |
| Update patch | `git push --force` (on patch branch) |
| List patches | `rad patch list` (also `--all`/`--merged`/`--draft`/`--archived`) |
| Show patch | `rad patch show <PATCH_ID>` (`--patch` to include diff) |
| Checkout patch | `rad patch checkout <PATCH_ID>` |
| Review patch | `rad patch review <PATCH_ID> --accept` / `--reject` |
| Merge patch | `git checkout main && git merge <branch> && git push rad main` |
| List issues | `rad issue list` (also `--all`/`--closed`/`--solved`/`--assigned`) |
| Open issue | `rad issue open --title "title" --description "desc" --labels "bug ux"` |
| Show issue | `rad issue show <ISSUE_ID>` |
| Comment on issue | `rad issue comment <ISSUE_ID> --message "text"` |
| Close issue | `rad issue state <ISSUE_ID> --closed` (also `--open`/`--solved`) |
| Label issue | `rad issue label <ISSUE_ID> --add <label>` / `--delete <label>` |
| Start node | `rad node start` |
| Sync | `rad sync --announce` |
| Fetch updates | `rad sync --fetch` |
| Add remote | `rad remote add <NID> --name <alias>` |
| Seed repo | `rad seed rad:<RID>` |

## Multiline descriptions and messages

Any prose flag (`--description`, `--message`, `--title`) takes a multiline value via a quoted heredoc — no need to open an editor:

```bash
rad issue open --title "Issue title" --description "$(cat <<'EOF'
First paragraph.

- point one
- point two
EOF
)" --labels discussion
```

For patches, commit and push as usual (write the commit message however you
like — that's the user's choice), then set the patch description explicitly with
`rad patch edit`. Its `-m` is a normal CLI arg, so a heredoc with newlines,
backticks, and quotes works (git push options can't carry newlines):

```bash
git commit                               # commit message is up to the user
git push rad HEAD:refs/patches           # opens the patch
rad patch edit <PATCH_ID> -m "$(cat <<'EOF'
Patch title

Body paragraph with `backticks` and "quotes". First line is the title,
the rest is the description.
EOF
)"
```

What matters is that the patch description gets set; the commit message is
independent of it. The same `-m "$(heredoc)"` works for `rad patch update`,
`rad patch comment`, and `rad patch review -m`.

Alternatives: if you'd rather the commit message *be* the description, write it
with `git commit -F- <<'EOF' … EOF` and the patch derives its title (first line)
and body (rest) on push. If you must set the message via git push options, each
`-o patch.message="..."` is ONE line (no newlines) and they join top-to-bottom —
usable but formats each option as its own paragraph.

Flag gotchas (don't guess — these are the real flags):
- List filters are boolean flags, not `--state`: `rad issue list --closed`, `rad patch list --merged`.
- Add/remove uses `--add`/`--delete` (not `--remove`) for `issue label`, `issue assign`, `patch label`, `patch assign`.
- `rad issue open` accepts `--labels` and `--assignees` (space-separated) at creation time.
- `rad patch comment` takes a REVISION_ID, not a patch ID.

The full, verified flag list is in `references/commands.md` — consult it instead of running `rad <cmd> --help`.

## Key Workflows

### Contribute to a Project
1. `rad clone rad:<RID>`
2. `git checkout -b feature-branch`
3. Make changes, commit
4. `git push rad HEAD:refs/patches`
5. Address feedback: `git push --force`

### Review and Merge
1. `rad patch list` to see open patches
2. `rad patch show <ID>` or `rad patch checkout <ID>`
3. `git checkout main && git merge <branch>`
4. `git push rad main` (marks patch as merged)

### Private Repository
1. `rad init --private`
2. `rad id update --allow <DID>` to grant access
3. `rad id update --disallow <DID>` to revoke

### Mirror to GitHub
If the repo has a GitHub remote, push to both: `git push rad main && git push github main`. See `references/github-mirror.md` for automation setup.

## Troubleshooting

**Node not running**: Run `rad node start`, then `rad node status` to verify.

**Sync issues**: Run `rad sync --fetch` then `rad sync status`.

**Identity problems**: Run `rad self` to check, `rad auth` to re-authenticate.

**Node status symbols**: `✓` connected, `!` attempted, `✗` disconnected, `↗` outbound, `↘` inbound.

**NAT/firewall**: "Not configured to listen for inbound connections" is normal. The node still connects outbound and participates fully. Configure port forwarding for inbound.

## Prerequisites

```bash
rad --version          # Check installation
rad self               # Check identity
rad node status        # Check node
```

If `rad` is not installed: https://radicle.xyz/install or `curl -sSLf https://radicle.xyz/install | sh`

If no identity: `rad auth` (or non-interactive: `echo "" | rad auth --alias "name" --stdin`)

## Reference

For complete command reference with all flags and options, read `references/commands.md`.
