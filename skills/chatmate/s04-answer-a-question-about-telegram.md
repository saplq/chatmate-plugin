## Answer a question about Telegram

1. Find the chat with `list_chats`, the topic with `search_messages`, the person with `list_people`. Then read: `get_messages` for a chat, `get_message_context` around a found message.
2. Search matches words, not meaning. If nothing is found, try another word (a name, an amount, a key word) or read the likely chat before saying there is nothing.
3. For promises, requests, decisions and payments, read both sides: an author filter (`person_id`) shows only that person's messages. Read the replies that came after an old match before calling it the current agreement.
4. Cite the chat title, the author and the date.
5. History starts when a chat was connected. ChatMate keeps new messages from connected chats, with their transcripts and file copies, for 30 days. Beyond that, each chat that stays connected keeps its latest 100 messages for up to 12 months. A turned-off chat keeps only 30 days. If the period asked about starts before `coverage.observed_from` or overlaps `known_gaps`, say which part is missing.

Fields, people across chats, reply chains and expanded search: «Reading a message» in [reference.md](reference.md).
