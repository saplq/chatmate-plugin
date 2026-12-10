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
