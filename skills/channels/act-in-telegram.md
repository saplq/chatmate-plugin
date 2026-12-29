# Plan, test, publish and change published posts

The rules of the main skill file apply here too: every action below needs the owner's own request for that post.

## Contents

- Requests before publishing
- Plan and queue
- Tests and rights
- Requests on published posts
- Change, pin, close, delete
- Later, by itself
- Posts the owner wrote in Telegram
- Reactions

## Requests before publishing

- «Пришли мне тест»: `post_test` with the open post's `postId` and `version`.
- «Опубликуй сейчас, без звука»: `post_publish` with the open post's `postId`, `version`, `at: "now"` and `silent: true`.
- «Поставь на завтра в 10»: `post_publish` with `at` as the local time.
- «Перенеси его на среду, на десять утра»: `post_publish` with the scheduled post, its version and the new `at`.
- «Поставь эти в очередь, тихо»: one `post_publish` with `items` for the picked posts, each `at: "next_slot"`, and `silent: true`.
- «Разложи черновики на неделю»: `posts` with `status: ["draft"]`, then `post_plan` with `items` at local times or `next_slot`, then ask once «Подтвердить?».
- «Да» after a plan: `post_publish` with the same posts, their new versions and `at: "planned"`.
- «Сними его с расписания, пусть ждёт в плане»: `post_plan` with that post in `items` and `unschedule: true`.
- «Отмени публикацию» of a scheduled post: `post_publish` with that `postId`, its version and `at: null`.
- «Слоты по будням в 9 и 18»: `post_plan` with `queue` for the channel, one slot entry with days 1 to 5 and the times 9 and 18 o'clock.
- «Когда лучше публиковать?»: `channels` with view `channel` and tab `queue`; offer `bestTime` once as its `note` says, else the free slots.
- «Удали этот черновик»: `post_delete` with that post.

## Plan and queue

- **Plan is not a schedule.** A time the owner names for a post («завтра в 10», «в очередь») is `post_publish`. «Разложи», «предложи», «прикинь» is `post_plan`: say the plan in one line, ask once whether to confirm, and on yes publish the same posts with `at: "planned"`. Never publish a plan the owner did not confirm or a post they did not name.
- **Batches.** For «перенеси все эти» or «сдвинь неделю», find them with `posts`, then one `post_publish` with up to 20 `items`, not one call each. If any post changed or cannot go out, nothing changes and the result names each one.
- **Quiet.** «Без звука», «тихо», «ночью» is `silent: true`.
- **Slots.** `post_plan` with `queue` sets a channel's weekly slots (days from 1 for Monday to 7, times as hours and minutes, up to 42 a week, an empty list for none) and whether they go out silently. `next_slot` takes the next free one.
- **Best time.** When a channel's reactions clearly favour one hour, the queue tab and the slots result carry `bestTime` with a `note`. Offer that hour once, in plain words and without the numbers, when the owner picks a time or sets slots. Telegram shows bots no views, so it is a weak hint: never move posts on it by yourself. Without `bestTime`, offer the free slots.

## Tests and rights

- **Test.** «Тест только мне» is `post_test`, only when asked. It goes to the owner's personal bot chat and is removed about 30 minutes after delivery. It returns a short delivery status rather than another draft card. `statusOnly: true` reads its progress. If the bot cannot write, ask the owner to open it and press Start. Never publish or resend an uncertain test as a fallback.
- **Rights.** When a post cannot go out because the bot lacks a right, say so in one sentence with the link the result gives.

## Requests on published posts

- «Исправь опечатку во вчерашнем посте»: `posts` to find it, `posts` with its `postId` alone, then `post_edit_published` with the whole corrected post.
- «Добавь фото в этот пост», «Замени картинку»: `post_edit_published` with the post, its version and the picture in `sources`.
- «Закрепи этот пост»: `post_pin` with the post and `pin: true`. «Открепи его»: the same with `pin: false`.
- «Опубликуй и закрепи»: `post_publish` with `at: "now"` and `post_pin` with `pin: true`; the pin follows the publication.
- «Закрой опрос»: `post_close_poll` with that post, then the final results in words.
- «Что зашло читателям?»: `channels` with view `channel` (`popular`) or `channel_history`, then the posts with the most reactions in words.
- «Опубликуй рекламу на сутки»: `post_publish` with `deleteAfter` 1440.
- «Закрепи до воскресенья»: `post_pin` with `pin: true` and `until`.
- «Пусть этот пост удалится вечером»: `post_delete` with `after`. «Не удаляй его»: the same with `after: null`.
- «Удали этот пост из канала»: `post_delete` with `deletePublishedMedia: true`, for a published post of any kind; no version needed. Say it is deleted when the result says so, that it is being deleted while it is on its way, or why it stays.

## Change, pin, close, delete

- **Change.** `post_edit_published` changes a published post in place, in a channel or a group: its text, link buttons, photos, videos, files and look. Read it with `posts` (`postId` alone) and send the change at its current version: `body` for the whole new classic text (what you leave out stays), or the complete `richBlocks` for Rich. Telegram marks it edited, its views and reactions stay, and nobody is notified again. Never delete a post or publish a copy to change it.
- **Files of a published post.** Name a new file the way a draft takes it, in `sources`; `at` says where it goes. A Rich post takes, moves and drops files freely. A classic text post takes one, and its text becomes the caption. In a classic post with files a new one replaces the one at its place: Telegram neither removes its only file nor changes how many an album has.
- **What stays as published.** The format, the post it answers and the buttons with a private answer. A poll cannot change at all: offer a corrected copy.
- **Pin.** `post_pin` pins a post at the top of its channel or group, or unpins it: a FAQ, rules, an announcement to keep in view. A draft or scheduled post is pinned once it goes out. Pinning is quiet unless the owner wants it announced (`notify: true`); the chat's other pins stay. The bot needs the right to edit messages in a channel, to pin in a group.
- **Close a poll.** `post_close_poll` ends the voting; it cannot be undone and returns the final results. To ask again differently, copy it into a new draft.
- **Delete.** `post_delete` removes a draft, scheduled or failed post from ChatMate. A published post of any kind (text, Rich, files, poll) leaves Telegram with `deletePublishedMedia: true`. Telegram lets the bot delete it within 48 hours of its publication; past that, or without the bot's right to delete in the channel, the result says why it stays and the owner deletes it in Telegram.

## Later, by itself

ChatMate can delete a post or take its pin off at a time the owner names. Telegram has nothing like it for bots, so ChatMate keeps the time. Set it only when the owner asked for it.

- **Delete itself.** `deleteAfter` in `post_publish`, for every post of that call, or `after` in `post_delete` for a post already saved or published. At most 47 hours (2820 minutes) after the publication, as Telegram lets a bot delete only within 48. For a longer time say so and offer 47 hours.
- **Pin until.** `until` in `post_pin`, up to a year. A new pin without it stays for good.
- **The time** is a number of minutes, from the publication for a post that is not out yet and from now for one that is, or a local time. A draft with no time of its own takes minutes only.
- Say what will happen and when in one sentence. If it does not work, the bot tells the owner.

## Posts the owner wrote in Telegram

A post the owner wrote in the channel by hand changes, pins, deletes, copies and takes a time like one made in ChatMate. Find it with `channel_history`; its id opens it with `posts` and goes into the other calls as `postId`. Reading saves nothing.

- The bot needs the admin right to edit messages for a change, the right to delete them for a deletion.
- A forwarded post, a post sent through another bot and a poll cannot change. ChatMate can still pin or delete it. It copies any of them but a poll and a post without words.
- When the change is refused because formatting would be lost, such as custom emoji, tell the owner what goes away. Only after their yes repeat it with `replaceFormatting: true` and the whole text.

## Reactions

Posts carry `reactions`: the anonymous total under the post, from Telegram since the channel was connected or from the imported export, with `reactionCounts` per emoji. The channel page lists the most reacted in `popular`. They are a weak sign of what readers liked: what liked posts share is a direction, not a rule, and a post without reactions may just be new. Reactions name nobody; never guess who reacted.
