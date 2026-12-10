# People, search and coverage

Part of the ChatMate data reference: [reference.md](reference.md).

## People

`list_people` returns people who wrote or reacted in the stored history of the connected chats, most recently active first: `person_id`, `display_name`, `username`, `is_owner`, `is_bot`, `messages` and `reactions` counts, `first_seen`, `last_seen`, and up to 20 `chats` with their own counts. `query` matches part of a name or @username. Names are what Telegram showed at the time and can repeat; telling people apart by `username` and `chats` is more reliable. Chat events such as joins are not counted as messages. `next_cursor` continues a people list: pass it as `cursor` and repeat the same `query` and `chat_ids`; you can omit `limit` on continuation.

## People, replies and search

- Follow a person across chats: `author.person_id` is the same person in every connected chat, private or group. For "what did Ivan write to me and in the group", call `list_people` with "Ivan", pick the right person (names can repeat: compare `username` and `chats`), then `get_messages` with that `person_id` and no `chat_id`. The user's own `person_id` has `is_owner: true`. Anonymous chat senders have no human `person_id`; do not join them by name. Search also matches earlier names/usernames from available source history and returns the latest accessible name.
- An author filter shows only that person's messages, not the other side. `person_scope: "involved"` (with `person_id`, in `get_messages` and `search_messages`) adds their private chat with the user, replies to them and mentions of them; the other people's lines around those still come from context reads. For promises, requests, decisions and payment discussions, read `get_message_context` around the relevant messages and distinguish each author. If its bounded window is truncated, page `get_messages` without `person_id`, in the same `chat_id`, `thread_id` when present, and relevant period.
- Follow up to five accessible stored `reply_to_id` parents with `get_message_context`, keeping visited IDs. Stop at a missing parent, cycle or depth limit and mark the reply chain partial; the tool does not return an automatic recursive chain. Forum neighbours stay in the anchor topic; ordinary groups cannot reliably separate simultaneous conversations automatically.
- `reply_preview.person_id` identifies an accessible stored parent author. `mentions` holds explicit text/caption participant links with UTF-16 offsets. A `text_mention` links Telegram's named user; a normal `@username` links only when accessible sources confirm one person. Unresolved/ambiguous usernames are not identity evidence. Co-presence in a group alone proves no relationship.
- Search defaults to `mode: "exact"`: the words as typed rank first, then the same stems (Russian, English: «оплата» finds «оплатили»), then similar words (Ukrainian forms, typos). It is not semantic: for synonyms or other phrasings, explicitly use `mode: "expanded"` with up to eight complete `query_variants` containing alternative word forms, plus `person_id` or `chat_ids` and explicit `from`/`to`. The original query's matches come first across pages; `expanded` and `matched_query` explain each hit. Keep mode, variants and filters identical with `next_cursor`. Read originals and later replies before describing a current agreement: an older match does not establish its present state.
- History starts at connection. ChatMate keeps new messages from connected chats, with their transcripts and file copies, for 30 days. Beyond that, each chat that stays connected keeps its latest 100 messages for up to 12 months. A turned-off chat keeps only 30 days. `get_messages`, `get_message_context`, `search_messages` and `list_people` read all of that history, in pages. `catch_up`, `list_owner_asks`, `owner_voice` and `get_chat_profiles` look back at most 30 days. Check `coverage`. If the period asked about starts before `observed_from` or overlaps a `known_gaps` entry, say which part is missing instead of guessing. Few or no messages can simply mean a quiet chat or a recent connection.

## Coverage and gap reasons

- `observed_from` and `observed_through`: the period ChatMate has messages for in the scope.
- The `reason` of each `known_gaps` entry:
  - `content_denied`: the chat was not allowed when the message came (for example before a group was connected, or after the user turned the chat off);
  - `source_revoked`, `consent_revoked`, `privacy_revoke`, `access_closed`: the user turned off the chat, storage or access;
  - `business_reconnect`, `generation_closed`: the bot or Chat Automation was reconnected;
  - `raw_expired`, `retries_exhausted`: ChatMate could not process the message in time.
- `unprocessed_media_count`: photos, videos, voice messages and files without retained derivative text. On-demand reads of photos and documents are not cached and do not decrease this count; a transcribed voice message, audio file or video circle is, and does, and so does a photo with a saved note.
- Known deleted messages stay in place as `deleted: true`. Telegram does not tell bots about deletions made outside ChatMate in groups, so those messages can keep their last text. A successful registered `telegram_delete_message` action also clears its group message in ChatMate.
- Reactions arrive from groups where the bot is an administrator and, in the user's bot chat, only the user's own. Business chats have none: Telegram does not send them to bots.
