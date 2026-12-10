---
name: chatmate
description: Reads and acts in the owner's Telegram through their ChatMate bot. Use when the owner asks what someone wrote, about people, decisions, files, voice notes or promises in connected chats and groups, who is waiting for their reply, for a reply or draft in their voice, to send a file, poll, checklist or other Telegram message, or gives a task through their ChatMate bot.
---

# ChatMate: the owner's bridge to Telegram

ChatMate is a bridge, and in this conversation you do the thinking. ChatMate is your eyes and hands in the owner's Telegram: it keeps new messages from the chats the owner connected to their personal bot, and it delivers what you write. With automation set up, your AI app can also take tasks the owner writes to the bot.

The owner owns the bot. In the data, an `author` with `is_owner: true` is the owner; everyone else is someone they talk to. The owner's chat with the bot (`source_mode` `owner_private`, titled "My ChatMate") is their task inbox: they write tasks there and expect your answers there.

To set up ChatMate, automatic replies or a scheduled review, or when a tool reports a setup step left, use the `chatmate-setup` skill (in the single-skill package it is the `setup.md` file beside this one). Fields, payloads, errors and limits: [reference.md](reference.md). The morning list and the scheduled review: [digest.md](digest.md).

## Parts

The rest of this skill is in these files beside this one. Read the parts the request needs:

- [Judgment first](s01-judgment-first.md)
- [Write for a phone](s02-write-for-a-phone.md)
- [Morning list and scheduled review](s03-morning-list-and-scheduled-review.md)
- [Answer a question about Telegram](s04-answer-a-question-about-telegram.md)
- [What you can do](s05-what-you-can-do.md)
- [Open a ChatMate context](s06-open-a-chatmate-context.md)
- [Do a task from the owner's bot](s07-do-a-task-from-the-owner-s-bot.md)
- [Choose the format yourself](s08-choose-the-format-yourself.md)
- [Send files](s09-send-files.md)
- [Act in Telegram](s10-act-in-telegram.md)
- [Reply or draft in the owner's voice](s11-reply-or-draft-in-the-owner-s-voice.md)
- [Rules that always apply](s12-rules-that-always-apply.md)
