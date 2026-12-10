# Automatic replies and digests in Claude

Set this up only when the owner asks: replies to tasks they write in their ChatMate bot, or digests on a schedule. Start from `get_connection_status` and keep one active executor. `automation.status` `ready`: keep it and report the bot and executor. `needs_test`: keep its setup and test one new owner task. `attention`: find out what failed before replacing anything. Never switch a working executor silently or promise an automatic fallback.

## Where the owner sets it up

Both work in the owner's Claude account on the web, with a paid Claude plan and the ChatMate connector there. This plugin alone does not set them up, and an ordinary Claude chat handles manual requests only. The owner sets them up on the ChatMate site after signing in with Telegram: replies on its Claude page, digests in the Digests step of its connection page. The site shows each step and the text to save in Claude, and for replies it keeps what Claude gives the owner to paste back. Point the owner there, one step at a time. Never ask the owner to paste any of it into a conversation, and never type it yourself. If their Claude plan lacks what the site asks for, name that limit: it is not a finished setup.

## Test it

Replies: ask the owner to send one short task to their bot. Setup is complete only after its automatic answer arrives there and `get_connection_status` returns `automation.status` `ready`. A manual answer or a sign-in is not proof. After an unknown outcome, check the bot before anything is tried again. Digests: the setup works only when the first digest arrives in the owner's bot. Then tell the owner what is set up and what, if anything, is left for them to do.

## What a request asks

- A task with `message_id` from the owner's bot: follow the bot-task steps of the `chatmate` skill: `begin_answer` with that canonical message UUID before any work, `finish_answer` once.
- A request with `review_since`: a quiet scheduled review of promises and payments, not an owner task: no `begin_answer` and no final answer. Follow the scheduled review in [the chatmate skill's digest guide](../chatmate/digest.md).
- A morning or evening digest: build it as [the digest guide](../chatmate/digest.md) says. A complete run sends only changes and finishes quietly when nothing changed. An error after `begin` is `ready` never ends the run silently: it still finishes with the verified part and one plain sentence naming the chat to open, and if `begin` fails twice the owner gets one short notice. Sends to other chats go only through `propose_send_text` cards the owner taps.

An existing schedule in the owner's Claude account keeps its saved text: updating ChatMate does not update that schedule. When fixing an existing digest, update that same schedule with the owner; do not create a duplicate or switch the active executor.
