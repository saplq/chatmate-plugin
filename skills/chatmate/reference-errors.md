# Errors, limits and retrieval

Part of the ChatMate data reference: [reference.md](reference.md).

## Errors

Error codes are written here in plain words; a tool returns the same words in capitals, joined by underscores.

- invalid token: The AI connection expired or was turned off. Ask the user to reconnect ChatMate.
- consent required: Storage or writing is not allowed yet. Point the user to their ChatMate bot or the Profile page on the ChatMate site.
- unsupported operation: This action/source/media combination is unsupported. Explain the specific limit; do not bypass it through a raw recipient or file ID.
- forbidden, not found: The chat or message is not available to this connection. Use `list_chats` again; the chat may be turned off.
- cursor invalid, cursor expired: A page cursor no longer matches. Repeat the request without the cursor.
- invalid argument: Wrong input, for example an end date before the start date. Fix the input; the message names what to fix (for daily digest tools, the phase and field).
- temporary unavailable: ChatMate could not answer. Retry once, then tell the user; in a morning digest after `begin` `ready`, finish with the verified part and this limitation.
- answer claimed, answer stopped: Another execution owns the task, or it was stopped. Stop work and new delivery; do not use a different send tool to bypass it.
- file not ready: A prepared file has no content yet, or its link could not be fetched now. Repeat the identical `prepare_file` call to check it again.
- file rejected: The file did not match its name's type or its declared size, held macros, or exceeded 50 MB. Nothing was sent and the file cannot be used. Its content is deleted; its name, type and size stay until it expires. Prepare a correct file with a new `idempotency_key`.
- file quota exceeded: ChatMate's temporary file storage for this account is full. Send fewer or smaller files later; prepared files expire after 24 hours.

A failed action with a known reason returns one of these codes. Nothing was sent, and its `idempotency_key` keeps this failure: after the owner fixes the cause, retry with a new key (never after `unknown`):

- bot rights missing: The bot lacks a group admin, send, pin or reaction right. Ask the owner to grant that right to the bot.
- business reply window closed: Telegram's 24-hour reply window is closed: no recent message from the person. Explain that nothing was sent; offer the complete intended text in a separate copyable block for manual sending now. No automatic retry; another incoming message is needed only for a new bot send.
- business rights missing: Chat Automation lacks a right, for example replying or deleting sent messages. Ask the owner to allow it in Telegram's Chat Automation settings.
- business connection unavailable: Chat Automation is off or reconnected for this chat. Ask the owner to check Chat Automation; reconnect only on request.
- Telegram rejected: Telegram refused this request for another reason. Check the arguments against the limits of the tool you called; do not retry unchanged.
- answer stopped: The task was stopped before the send started. Stop; do not resend through another tool.
- approval expired: The owner did not tap the Send button of a proposal card within an hour. Propose again with a new key only if the owner still wants it.

## Limits and paging

- Up to 50 items and 64 KB per call; `next_cursor` continues the same query, `truncated: true` means there is more.
- History starts at connection. ChatMate keeps new messages from connected chats, with their transcripts and file copies, for 30 days. Beyond that, each chat that stays connected keeps its latest 100 messages for up to 12 months. A turned-off chat keeps only 30 days. Without dates, message reads and search cover all of it in bounded pages, and a date range that starts earlier is clipped to what is still kept. `catch_up`, `list_owner_asks`, `owner_voice` and `get_chat_profiles` look back at most 30 days.
- To finish a long message call `get_messages` with `message_id` and `text_cursor`.

## Conversation and participant retrieval (0.8)

- `get_messages.thread_id` filters one forum topic and requires `chat_id`. It combines with author/date filters and pagination; omit `person_id` to read both sides. Message text continuation cannot include topic or page filters.
- `get_message_context` returns a bounded window, the accessible explicit reply parent, and album members. Neighbours/album members stay in the anchor topic. Expand a truncated window with paged `get_messages` in the same chat/topic/period; ordinary groups have no reliable automatic episode boundaries.
- `reply_preview.person_id` comes only from an accessible stored parent, never an external reply snapshot. `mentions` holds at most 64 entries (`person_id`, `location`, `offset` and `length`) for complete text/caption bodies. Offsets count UTF-16 units, as Telegram does. Raw Telegram IDs are not exposed; ambiguous usernames have no resolved link.
- `list_people` matches current and earlier names/usernames from retained accessible messages and reactions, and returns the latest accessible profile. Revoked/deleted/expired sources cannot supply an alias.
- `search_messages.mode` defaults to `exact`. `expanded` requires explicit `person_id` or `chat_ids`, `from`, `to`, and 1–8 `query_variants` (complete queries, each at most 256 characters). Your AI supplies word forms; ChatMate runs the same lexical/literal search for each. Duplicate variants are collapsed. An empty variant or no distinct alternative is invalid.
- Original-query hits precede every expanded-only hit, including later pages. `expanded: true` marks an alternative-query hit; `matched_query` is its winning query and drives `snippet`/`matched_in`. Keep mode, variants, scope and period unchanged with the cursor. Matches are candidate evidence, not proof of an active agreement.

## Rich conversation context (0.9, retrieval contract 5)

- Existing contracts 1–4 retain their previous shape. In the current tool output, `reply_preview.quote_manual` is the supplied manual-quote flag and `quote_position` is Telegram's approximate UTF-16 position in the original. External/forward `origin_type` distinguishes `user`, `hidden_user`, `chat`, `channel` or a future type; a display name alone is not a person ID.
- Reply chains use existing `reply_to_id` plus repeated `get_message_context`, at most five accessible parents. Keep visited IDs and explicitly report a missing link, cycle or depth limit. There is no recursive `reply_chain` response field. Normal forum context remains within the anchor topic; an explicit stored parent can explain the reply.
- Pin/checklist service events can carry accessible `target_message_id` (canonical UUID), or `target_missing`. Read the target with `get_message_context`; a missing target reveals no source or content. `auto_delete_seconds`, including zero, is a received timer event rather than the current live setting.
- `shared.checklist.tasks` entries keep `text` and `done`, and when known id, `completed_at` and `completed_by`. An actor has a type (user or chat) and, when known, `display_name` and `person_id`; absent fields are unknown. Service events add `done_task_ids`, `undone_task_ids`, `added_tasks` and optional `partial`. IDs refer to checklist items, not messages.
- `shared.poll` can include `anonymous`, `total_voter_count`, `option_voter_counts` (aligned with options; null is unknown), `snapshot_at` and `partial`. This is Telegram's received snapshot, not a new query of current voting or proof of every voter's identity.
- An exact HTTP(S) preview URL has `links.location: "preview"`; it can differ from every text/caption link. Rich links have `location: "rich"`. The same 64-link/8192-byte budget applies; no URL fetch happens on the backend.
- Incoming rich text is searchable `text` with no inherited Telegram entity offsets. `rich.tables` holds up to four simple tables, each up to eight rows/eight cells and 120 characters per cell. `partial`/`reasons` (`unknown_block`, `malformed`, `limit`, `complex_table`) identify missing representation. Do not claim full formatting/content when partial.
