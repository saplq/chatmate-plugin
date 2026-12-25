# When a call is refused

The result's message says what happened; tell the owner in one plain sentence, without the code. Codes are written here in plain words; a tool returns the same words in capitals, joined by underscores.

A result that says pending or «waiting» is still on its way: the card shows how it ends. Never call again just to check.

- topic not found: ChatMate does not know that topic. Offer the known topics, the General topic or a new topic of that name.
- topic rights missing, on a post: The bot could not create the topic and sent nothing; the owner got a button in the bot that grants the right. Publish again after that.
- topic not forum, on a post: Topics are off in this group, so nothing was sent. Publish to the group without a topic, or the owner turns topics on.
- topic closed: The topic is closed in Telegram. Offer another, or the owner reopens it.
- group not supported: ChatMate announces only in supergroups. Say so.
- grant required, write consent required: This connection may not write to the group. The owner reconnects it and allows writing.
- channel unavailable, no rights: The bot lacks an admin right in the group. Say which, with the link the result gives.
- poll channel only: Leave `membersOnly` out for a group.
- post changed: Read the announcement again with `posts` (its `postId` alone) and apply the same change on the new version.
- schedule out of range: A time must be at least a minute ahead and within 60 days.
- codes that begin with plan: The owner's ChatMate plan does not cover this, such as another group or more announcements in a day. Say in one sentence which limit is reached and give the link the result carries, once. Do not name prices, compare plans, suggest paying or look for a way around the limit. The draft stays as it was.
