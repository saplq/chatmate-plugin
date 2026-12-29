---
name: chatmate-setup
description: Use when the owner asks to set up, check or finish ChatMate, or a ChatMate tool reports a setup step left; also when the owner asks for automatic replies or a scheduled review. Not for questions about chat content.
---

# ChatMate setup check

Find the one step the owner has left, say it plainly, then get out of the way. Write in the owner's language. The buttons below have their English names: when the status check returns the names the owner's bot shows, use those word for word; otherwise translate the name and say where the button is, because the bot's wording can differ a little. The bot speaks English, Russian, Ukrainian, Spanish, Portuguese and French; for any other language keep the English names. Never name tools, fields or numbers to the owner, never mention other AI apps or purchases, and never ask for a code, password or token: the owner signs in and taps Allow themselves.

## Check

1. Call `get_connection_status`.
2. Call `list_chats` once, first page only.
3. Give the first step below that is not done. One step per reply. When the owner says it is done, check again.

`next_action` decides:

- `connect_bot`: step 1.
- `select_sources`: the bot works, but no private chat or group is readable yet. Storage comes first (step 2); once it is allowed, give step 3, or step 4 when the owner works in groups. This check cannot see storage: if unsure, ask what the bot shows.
- `renew_access`: this AI app was approved for an old fixed list of chats. Ask the owner to reconnect ChatMate in this AI app and approve all chats. Reconnecting fixes nothing else.
- `ready`: chats are readable. If the owner asked about setup, say it is done in one line, then show what it gives them: call `catch_up` once for all chats over the last seven days and say who wrote, what they want and who waits for a reply. If nobody has written yet, say so and offer step 5 once. Otherwise say nothing about setup and do what they asked. Do not bring setup up again until they ask.

## Steps

1. **Create the bot.** In Telegram, open @chatmate_agent and tap «Create bot» («Создать бота», «Створити бота»), then finish in the new bot. If the bot exists but has not started (the bot's `status` is pending or failed), Telegram is holding it up: @chatmate_agent shows its state and offers a retry.
2. **Allow storage.** The new bot's first card shows a few lines and a picture about Chat Automation, then the storage terms and one button: «Allow and connect». ChatMate saves nothing before that tap, and the tap saves only the consent.
3. **Private chats.** Telegram hands them over through Chat Automation, with no Telegram Premium needed; once storage is allowed, the same card shows three steps. In the bot tap «Copy bot username». Then tap «Open profile settings» or open profile settings in Telegram yourself. At the bottom open Chat Automation, paste the name, choose All Private Chats Except… and save; on iPhone, going back saves. Telegram then shows a bar with the bot's name at the top of those chats; the bot writes there only when asked. A chat appears with its first new message, so the list starts empty: say they fill in as people write, never that nothing is connected.
4. **Groups.** In the bot open «Groups» and tap «Add to a group». Telegram lists the groups where the owner can add members. If theirs is missing there, the bot has a button for that, which prepares a message for the group's admin. If the bot then sends a card about the group, tap «Connect» on it. Admin rights for the bot are optional and offered later, on the card of a connected group.
5. **Radar.** One short paragraph, then one sentence: Radar is ChatMate's own watch over the chats the owner picks. It reads their new messages and sends a card to the bot when someone asks the owner something or waits for them; from the card the owner can ask their AI for help, snooze it or ignore it. Suggest turning it on in the bot: «Radar» → «Set up Radar», for all chats or with exceptions. Never say whether Radar is on now: this check cannot see it.
6. **Automatic replies and reviews.** Only when the owner asks for replies to tasks they write in the bot, or for a scheduled morning or evening review: follow the Markdown file `automation` beside this one. Never set this up unasked.

## Rules

- History starts when a chat is connected. Earlier messages, secret chats and other people's channels never arrive. The owner's own channel is connected with the `channels` skill.
- ChatMate keeps new messages from connected chats, with their transcripts and file copies, for 30 days. Beyond that, each chat that stays connected keeps its latest 100 messages for up to 12 months. A turned-off chat keeps only 30 days.
- Say a step is done only when the check shows it.
