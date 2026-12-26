# Plan, test, publish and change published posts

The rules of the main skill file apply here too: every action below needs the owner's own request for that post.

## Contents

- Requests before publishing
- Plan and queue
- Tests and rights
- Requests on published posts
- Change, pin, close, delete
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
- «Закрепи этот пост»: `post_pin` with the post and `pin: true`. «Открепи его»: the same with `pin: false`.
- «Опубликуй и закрепи»: `post_publish` with `at: "now"` and `post_pin` with `pin: true`; the pin follows the publication.
- «Закрой опрос»: `post_close_poll` with that post, then the final results in words.
- «Что зашло читателям?»: `channels` with view `channel` (`popular`) or `channel_history`, then the posts with the most reactions in words.
- «Удали этот пост из канала»: `post_delete` with `deletePublishedMedia: true`, for a published post of any kind; no version needed. Say it is deleted when the result says so, that it is being deleted while it is on its way, or why it stays.

## Change, pin, close, delete

- **Change.** `post_edit_published` changes a published post's text and link buttons in the channel. Read it with `posts` (`postId` alone) and send the whole new post at its current version: `body` for classic (its buttons stay unless given), or the complete `richBlocks` for Rich. Telegram marks it edited; nobody is notified again. The format, files and private-answer buttons stay. A Rich post with files and a poll cannot change here: offer a corrected copy.
- **Pin.** `post_pin` pins a post at the top of its channel or group, or unpins it: a FAQ, rules, an announcement to keep in view. A draft or scheduled post is pinned once it goes out. Pinning is quiet unless the owner wants it announced (`notify: true`); the chat's other pins stay. The bot needs the right to edit messages in a channel, to pin in a group.
- **Close a poll.** `post_close_poll` ends the voting; it cannot be undone and returns the final results. To ask again differently, copy it into a new draft.
- **Delete.** `post_delete` removes a draft, scheduled or failed post from ChatMate. A published post of any kind (text, Rich, files, poll) leaves Telegram with `deletePublishedMedia: true`. Telegram lets the bot delete it within 48 hours of its publication; past that, or without the bot's right to delete in the channel, the result says why it stays and the owner deletes it in Telegram.

## Reactions

Posts carry `reactions`: the anonymous total under the post, from Telegram since the channel was connected or from the imported export, with `reactionCounts` per emoji. The channel page lists the most reacted in `popular`. They are a weak sign of what readers liked: what liked posts share is a direction, not a rule, and a post without reactions may just be new. Reactions name nobody; never guess who reacted.
