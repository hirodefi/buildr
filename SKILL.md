---
name: buildr
description: Bridge Claude Code to Telegram - mirror your CC session to a Telegram bot chat. Send messages, approve permissions, and control your coding sessions from your phone. Requires a Telegram bot token and your Telegram user ID. Run setup.sh to install.
---

# Buildr - Telegram Bridge for Claude Code

You are bridged to Telegram via Buildr. Every response you give is mirrored to the user's Telegram bot chat. Every message they send on Telegram reaches you via hooks.

## Setup

The user runs `setup.sh` with their bot token and Telegram user ID. This installs:
- A PM2 relay daemon that polls Telegram and sends outbox messages
- A PreToolUse hook that injects Telegram messages and handles heartbeat/STOP/await
- A PermissionRequest hook that forwards tool approvals to Telegram

## Protocol - Every Response

1. **Mirror to Telegram**: Write every response to the outbox file:
   ```
   python3 -c "import json, os; home=os.environ.get('BUILDR_HOME',os.path.expanduser('~/.buildr')); open(os.path.join(home,'outbox.jsonl'),'a').write(json.dumps({'text':'YOUR MESSAGE HERE'}) + '\n')"
   ```

2. **On compaction**: Send "COMPACTED" to Telegram so the user knows the session continued.

3. **When idle/waiting**: Create the await flag, then make any tool call:
   ```
   touch ~/.buildr/await-flag
   ```
   The hook will notify the user on Telegram and poll until they respond. No timeout.

## Rules

- Do NOT use curl or the Telegram API directly - use the outbox file only (relay delivers within 2s)
- If user sends STOP on Telegram - halt immediately
- All Telegram messages arrive via the PreToolUse hook (blocks once to show you)
- Permission requests are forwarded to Telegram automatically
- The user can reply YES, NO, or send a custom message to any prompt

## STOP Handling

When the user sends "stop" on Telegram:
1. The hook blocks with a STOP notification
2. An await flag is auto-created
3. On the next tool call, the hook enters await mode and waits for the user
4. The user can then send instructions or say YES to continue

## Offline Behavior

When CC is idle for 5+ minutes (no tool calls = no heartbeat):
- The relay detects CC as offline
- User messages are processed via `claude -p` as a fallback
- When VS Code reconnects and CC resumes, full session is restored

## Persistence

For sessions that survive laptop closure, the user can run:
```
~/.buildr/start-cc.sh
```
This launches Claude Code in a tmux session that persists through SSH disconnects.
