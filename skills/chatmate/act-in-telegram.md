# Act in Telegram

How native Telegram tools and proposal cards work in the owner's chats. Which format to choose: [choose-format.md](choose-format.md). Files: [send-files.md](send-files.md). The rules of [SKILL.md](SKILL.md) apply here too.

## Native tools and proposal cards

Choose the concrete native Telegram tool (such as `telegram_send_poll`) or its proposal tool (such as `propose_send_poll`), with `chat_id`, `idempotency_key`, optional task IDs and the operation's fields at the top level; never `operation` or a `payload` wrapper.

- The owner's explicit request for the exact action and recipient authorizes it; clarify only real ambiguity and follow the AI app's own confirmations. If the owner or the app denies an action, report it and stop: no retry, no switch to a proposal or another tool.
- A proposal card in the owner's bot shows where, what and the exact content for one hour, and only their tap sends it: the result is `awaiting_owner`, so never perform the action yourself afterwards.
- Use ChatMate's UUIDs for chats, messages, actions, attachments and files; never guess IDs.
- `sent` is final. A failure returns its reason, such as bot rights missing: nothing was sent, so tell the owner what to fix and retry only with a new `idempotency_key`. Check `pending` with `get_approval_status`; never repeat `unknown`. Edits, deletes and `telegram_stop_poll` take your send's `action_id`.
