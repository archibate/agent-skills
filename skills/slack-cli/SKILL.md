---
name: slack-cli
description: >
  Official Slack CLI (`slack`). Use when the user asks to read Slack channels, DMs or messages, call a Slack Web API method, create, run or deploy a Slack app, or search the Slack developer docs.
---

# Slack CLI Skill

Official Slack CLI: `~/.slack/bin/slack`

## Workflow

Before start, run these two commands:

```bash
echo "=== Auth status ==="
~/.slack/bin/slack auth list  # authorized teams and their team IDs
echo "=== Embedded skill ==="
~/.slack/bin/slack skill      # version-matched agent guidance: login, api, docs, run, deploy, manifest
```

The CLI embeds version-matched agent guidance — follow it, and read the help before choosing flags:

```bash
~/.slack/bin/slack api --help
```

Search the Slack developer docs on demand, and print a result page with `docs get`:

```bash
~/.slack/bin/slack docs search "chat.postMessage" --category=reference --limit=5
```

## Read messages

`slack api` reads as the user when `SLACK_USER_TOKEN` is set. The token needs the scopes `channels:read`, `groups:read`, `im:read`, `mpim:read`, `users:read` and the four `*:history` scopes.

```bash
slack=~/.slack/bin/slack
$slack api users.conversations types=public_channel,private_channel,mpim,im exclude_archived=true limit=200  # the user's channels and DMs
$slack api conversations.history channel=C0123456789 oldest=1700000000 limit=100  # messages after a Unix time, newest first
$slack api conversations.replies channel=C0123456789 ts=1700000000.000100         # one thread
$slack api users.list limit=200                                                    # user IDs to names
```

A DM in `users.conversations` has the other person's ID in `user`. Follow `response_metadata.next_cursor` with `cursor=` when a list is not complete.

## Pitfalls

- If `~/.slack/bin/slack` is not available, install it with `curl -fsSL https://downloads.slack-edge.com/slack-cli/install.sh | bash`.
- `slack api` does not use the account from `slack login`. It returns `not_authed` unless a token comes from `--token`, `SLACK_BOT_TOKEN`, `SLACK_USER_TOKEN`, or an installed app in the project directory (`--app`).
- Parse stdout only. It is one JSON object; stderr has notices.
- Call the CLI by its full path. A bare `slack` can be the Slack desktop app.
