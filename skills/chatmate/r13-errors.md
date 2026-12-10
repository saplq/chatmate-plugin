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
- Telegram rejected: Telegram refused this request for another reason. Check the arguments against the limits above; do not retry unchanged.
- answer stopped: The task was stopped before the send started. Stop; do not resend through another tool.
- approval expired: The owner did not tap the Send button of a proposal card within an hour. Propose again with a new key only if the owner still wants it.
