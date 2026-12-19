---
name: agent-collab-kit
description: Coordinate multiple local AI coding agents on a single trusted machine using an explicit SQLite mailbox, idempotent messages, acknowledgements, and cooperative resource leases. Use when workers share a local repository and need message handoffs or exact-resource claims. Do not use across network filesystems, untrusted hosts, or as a security boundary.
license: MIT
compatibility: Requires Python 3.10+ (standard library only, no network access). Local disk only.
triggers:
  - "coordinate multiple local AI agents with SQLite"
  - "claim or release cooperative file leases"
  - "send idempotent handoff messages between local workers"
---

# Local agent collaboration kit (`agent-collab-kit`)

Use a single local SQLite file (`--db`) to pass durable idempotent messages, record explicit acknowledgements, and hold cooperative leases on exact resource names across multiple AI coding sessions on one trusted machine.

## When to use

Trigger this skill when the user asks to:
- Initialize a shared local coordination database (`--db`) for two or more local agent sessions.
- Send, list (`inbox`), or acknowledge (`ack`) idempotent handoff messages between named participants.
- Claim, renew, inspect (`leases`), or release cooperative TTL leases for exact resource names before editing files or integrating commits (e.g. `__commit__`).

## Procedure

1. Keep the SQLite database file on a **local disk outside the Git repository** (never on a network filesystem or across separate hosts). Remember that participant names and generation UUIDs are cooperative tokens, not authenticated identities.
2. Run commands with explicit `--db` and exact case-sensitive resource names:
   ```sh
   python agent_collab.py --db "$DB" init
   python agent_collab.py --db "$DB" send --sender worker-a --recipient integrator --key handoff-1 --body "Ready"
   python agent_collab.py --db "$DB" inbox --recipient integrator
   python agent_collab.py --db "$DB" ack --recipient integrator --id MESSAGE_ID
   python agent_collab.py --db "$DB" claim --resource src/app.py --owner worker-a --ttl 300
   python agent_collab.py --db "$DB" renew --resource src/app.py --owner worker-a --generation GENERATION --ttl 300
   python agent_collab.py --db "$DB" leases
   python agent_collab.py --db "$DB" release --resource src/app.py --owner worker-a --generation GENERATION
   ```
   (Or `agent-collab ...` when installed via pip.)
   Exit codes: `0` JSON output on success, `1` operational/SQLite error on stderr, `2` invalid CLI syntax.
3. Never put secrets in message bodies. Treat resource names as opaque and exact (`src`, `src/a.py`, and `src/A.py` are distinct).
4. After a crash, reopen the database, inspect pending messages and active leases, verify actual running processes and edits, and coordinate takeover explicitly — lease expiry does not fence filesystems or stop a paused worker.

No background service, watcher, automatic renewal, or orchestration is provided. Acknowledgement only records receipt; it does not prove work was delivered or tested.
