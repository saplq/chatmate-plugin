# Forum topics

In a group with forum topics an announcement goes to one topic. The rules of [SKILL.md](SKILL.md) apply here too.

- «Объяви в теме Расписание»: `channels` with view `group` for the topic names, then `post_draft` with the `groupId`, the text and `topic`.
- «Объяви в новой теме Анонсы»: `post_draft` with the `groupId`, the text, `topic` and `createTopic: true`.
- «Перенеси его в общую тему»: `post_draft` with its `postId`, `version` and `topic: null`.

`channels` with view `group` lists the topics ChatMate knows (`topics`, a closed one marked); pass the topic's name as `topic` to `post_draft`. Without `topic` it goes to the General topic, and `topic: null` moves a draft back there. To move a saved draft, pass its `postId`, `version` and `topic` alone. A published announcement stays in its topic, and a copy into the same group keeps it.

ChatMate learns a topic once it is created or something is written in it after the group was connected; a topic older than the connection is known after its first new message.

**A new topic.** When the owner asks for a new topic, or the one they named is not known and they want it made, pass `createTopic: true` with `topic` (up to 128 characters). The bot creates it right before the announcement goes out, so a draft never published creates nothing; a topic of that name the group already has is used instead. The bot needs the group's right to manage topics.

**Rights.** When the owner adds the bot to their own group, the link asks at once for the rights ChatMate uses: delete and restrict for comments, pin, manage topics. The same link grants the missing ones later, and every rights refusal carries it.
