# Ideas and the channel's past posts

The rules of the main skill file apply here too. Ideas are yours to find, in what ChatMate has and what you know. Never invent facts about the owner, their numbers or their plans.

## Contents

- Requests
- Find ideas
- Ideas that come by themselves
- Where an idea came from
- Write a post from an idea
- The channel's past posts

## Requests

- «Предложи идеи для канала»: `author_material` with `purpose: "ideas"` and `channel_history`, then `post_idea` with 3 to 5 ideas and `deliver: "ideas"`.
- «Какие идеи у меня есть?»: `posts` with `status: ["idea"]`, or `status: ["parked"]` for the ones put aside.
- «Открой идеи»: `channels` with view `channel`, the `channelId` and tab `ideas`.
- «Объедини вторую и третью»: `author_material`, `post_draft` with the `ideaId` of one, then `post_idea` with the other's `ideaId` and status `dropped`.
- «Напиши пост по второй идее»: `author_material`, then `post_draft` with the `ideaId` of `n` 2 among the ideas in view and the whole post.
- «Отложи её», «Не надо вторую», «Верни её»: `post_idea` with that `ideaId` and status `parked`, `dropped` or `new`.
- «Пришли идею в бот»: `post_idea` with one idea and `deliver: "bot"`.
- «Придумывай мне идею каждый день», «Пусть идеи приходят в бот в девять утра»: a scheduled task of yours, see Ideas that come by themselves.
- «Больше не присылай идеи»: `post_idea` with the `channelId` and `dailyAt` null, alone, then delete the task.
- «Загрузи старые посты канала»: see The channel's past posts.

## Find ideas

1. Read `author_material` with the `channelId` and `purpose: "ideas"`: the owner's own moments, the questions people ask them and what did well in the channel. Read `channel_history` so no idea repeats a post.
2. Add what this conversation and your memory of the owner hold.
3. When that is thin or the channel lives on news, offer to look the topic up with your own search, and search after a yes. ChatMate never searches the web.
4. Ask one or two short questions about the owner's own experience. An answer worth a post is an idea of its own.
5. Save 3 to 5 with `post_idea` and `deliver: "ideas"`, each with a short title, a few lines on what the post says, why it fits now (`reason`) and where it came from (the source's `kind`, listed below). Then say in one line that they are in «Идеи». Keep them in the chat only if the owner asks just to discuss. `deliver: "bot"` sends exactly one idea to the owner's bot, only when asked.

For several channels pass `channelIds`: each gets its own idea, linked as one thought.

## Ideas that come by themselves

ChatMate has no schedule and writes no idea. You think them up in a scheduled task of yours, and each one comes to the owner's personal bot as a card. Never promise an idea every day: a run that finds nothing with a point sends none.

1. Create one daily task in this app at the time the owner named, or change the one that already does this. Put the channel's name in its text, since the task runs in a chat of its own.
2. Tell ChatMate the hour: `post_idea` with the `channelId` and `dailyAt` set to that time (hours and minutes in digits, two each), alone. The owner then sees in ChatMate that ideas are on.
3. Send the first idea now, the way each run does.

Each run reads `author_material` with the `channelId` and `purpose: "ideas"`, picks one idea and saves it with `post_idea` and `deliver: "bot"`. The idea grows from something the owner lived, said or was asked, has a point of its own, and repeats no post and no earlier idea, in other words too. The run asks nothing and answers with the idea's title. When nothing has a point, it saves nothing.

Where this app has no scheduled tasks, say so and offer an idea now. When the owner no longer wants them or has switched them off, delete the task or tell them where to delete it.

## Where an idea came from

The source's `kind` is one of these:

- `chat` or `group`: the owner's chats in `author_material`.
- `comments`: the comments under the channel's posts.
- `history`: a past post.
- `owner`: the owner's answer.
- `saved`: a post the owner saved from another channel.
- `research`: your search, with the page's address as `url`, the only source that has one.
- `conversation`: this chat and your memory.

## Write a post from an idea

Read `author_material` for its channel, write the whole post in the channel's voice and save it with `post_draft` and that `ideaId`. Never copy the idea's summary as the post. A request «Напиши пост по идее «…»» from ChatMate's channel view means the idea in the context's `write`; without it, find the idea by its title with `posts`, `status: ["idea"]` and `query`. An idea with a draft can be parked or dropped, not made new again.

## The channel's past posts

Telegram gives bots no channel history: ChatMate has the posts made in it, those the bot saw since the channel was connected and the earlier ones the owner imported. Few or no posts do not mean an empty channel; never say so.

Offer the import when you first write for a channel without one, since you match its style by those posts; the channel's page shows the same steps under «Прошлые посты»:

1. In Telegram Desktop or Telegram for Mac, open the channel and choose Export chat history with photos, videos and files turned off.
2. Send the main HTML or JSON file of the export, or a zip of it, up to 20 MB, to the personal ChatMate bot.

ChatMate takes the 500 newest posts with text, for the channel's own page only. Until then, ask what the channel is about and who reads it.
