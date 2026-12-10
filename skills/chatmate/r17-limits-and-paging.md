## Limits and paging

- Up to 50 items and 64 KB per call; `next_cursor` continues the same query, `truncated: true` means there is more.
- History starts at connection. ChatMate keeps new messages from connected chats, with their transcripts and file copies, for 30 days. Beyond that, each chat that stays connected keeps its latest 100 messages for up to 12 months. A turned-off chat keeps only 30 days. Without dates, message reads and search cover all of it in bounded pages, and a date range that starts earlier is clipped to what is still kept. `catch_up`, `list_owner_asks`, `owner_voice` and `get_chat_profiles` look back at most 30 days.
- To finish a long message call `get_messages` with `message_id` and `text_cursor`.
