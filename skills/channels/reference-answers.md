# Buttons with a private answer

A button whose answer only the person who tapped sees: the rest of a story («Читать дальше»), a file, a promo code, quiz answers. The rules of [SKILL.md](SKILL.md) apply here too.

## Contents

- Requests
- How it works
- After publishing
- A gift for subscribers
- One button
- A quiz
- A funnel
- How it goes
- Set up in the app

## Requests

Offer such a button for a perk or a part worth a tap, not for what every reader needs. Save the draft with `post_draft` first, then set the answers with `post_reveal`.

- «Добавь кнопку «Читать дальше» с продолжением»: one answer with the rest of the text.
- «Дай гайд только подписчикам»: the file and the subscribe message, see A gift for subscribers.
- «Одна кнопка «Дай», проверяет подписку»: see One button.
- «Сделай квиз на три вопроса с подарком»: the questions as steps, see A quiz.
- «Сделай воронку с чек-листом»: all its steps, see A funnel.
- «Заполни «Воронка» на этом посте»: see Set up in the app.
- «Сколько людей дошло до конца?»: `post_reveal` with only `postId`, see How it goes.

## How it works

- `audience: "anyone"` answers everyone; `audience: "subscribers"` answers subscribers only. Anyone else gets `notSubscribedText` in a private window with two buttons: one opens the channel, the other checks again and gives the answer. When the owner's words do not say which, ask once.
- With a `label` it is a button under the post, up to 6. In a Rich post it can sit in the text instead: save the draft, set the answers with `post_reveal`, then put a `tg-button` tag that names the answer's key into the text with `post_draft`.
- An answer without a label is a next step: a button inside another answer opens it by its key, in the same window, and can lead back to an earlier one.
- For a button of the post `show: "below"` (the default) adds the answer under it, `show: "in_place"` replaces the post for that person. Leave `show` out of a next step: it changes the open window. `show: "popup"` answers with Telegram's alert and leaves nothing behind: a plain body up to 200 characters, no Markdown, file or buttons.
- Telegram Web does not show these answers; the ChatMate card does. In a private test they work for the owner, before the post is published.

## After publishing

Read the answers with `post_reveal` and send them back in the same order, changing only `content`, `audience`, `show`, `shortText`, `notSubscribedText` or `notSubscribedAs`. Labels, keys and order stay. `stop: true` turns the answers off and `stop: false` on again, only when the owner asks.

The read has the last 100 taps: who, which answer, how it ended. Tell the owner in words.

## A gift for subscribers

A file, a promo code or a link the reader gets for subscribing. One button under the post is enough, with no second step.

1. Save the draft: what the reader gets and why it is worth it, in the owner's voice.
2. Call `post_reveal` with one answer: a `label` that names the gift («Забрать чек-лист»), `audience: "subscribers"`, the gift as its content with a line on how to use it, and `notSubscribedText`.
3. When the gift is a file, name it in `sources`, the same way as in `post_attach_media`, and point the answer's `media` at it by its source, its place in that list counted from 0. Any file up to 20 MB works. The bot sends it to the owner's own chat once, so they see what people will get. Keep the `fileId` the read gives when sending the answers back. Use `url` only when the owner has no file, just an address.
4. `notSubscribedText` is the message someone not subscribed sees. Use the owner's words when they gave them. Otherwise write one or two short lines on what opens after subscribing, without «нажмите ещё раз»: the buttons «Подписаться» and «Готово, открыть» are added for it. It takes Markdown and up to 1000 characters. In a private channel where the bot may not see an invite link the first button is missing: ask the owner for the link and put it into this text.
5. Offer a private test. The owner is always subscribed, so the test first shows them the subscribe message, and «Готово, открыть» gives the gift.

Never say that someone subscribed or that the gift was given before the read shows it.

## One button

«Дай» in one step, when the owner wants no window with «Подписаться» and «Готово»: one answer with a short `label`, `audience: "subscribers"`, the gift and `notSubscribedAs: "popup"`. A subscriber gets the gift at once. Anyone else sees an alert, subscribes and taps the same button again.

Its words, `notSubscribedText`, are plain and up to 200 characters, say to subscribe and to tap once more; left out, the bot says it in the reader's language. An alert holds no link, so for people who come from outside the channel, such as from a forwarded copy, the window is better: it opens the channel.

## A quiz

Questions with options in one window and a result or a gift at the end, for a check of what readers know. A poll fits when the owner wants to see how everyone voted.

- Keys `q1`, `q2` and on for the questions, `no` for a wrong tap, `end` for the end. Only `q1` has a `label`. With these keys the app shows it as a quiz.
- Each question has `audience: "anyone"`, the question as `body` and 2 to 6 option buttons. The right one opens the next question, or `end` after the last; the others open `no`. Move the right option around.
- `no` has `show: "popup"`: a short «Не угадали, попробуйте ещё раз.» The question stays open for another try.
- `end` holds the result or the gift, with `audience: "subscribers"` when the owner wants a subscription for it.

Up to 12 answers fit a post, so a quiz has at most 10 questions. Take the facts from the post or the owner, and check that only one option is right.

## A funnel

A funnel, a quest, a chain of steps: private answers that open one another in one window. The channel stays clean and nobody has to write to a bot. Build two to four steps:

1. **The post**: one concrete promise and one button that names what the reader gets («Получить план»), not «Подробнее».
2. **The first answer**, `audience: "anyone"`: something useful at once, readable without scrolling, and one button that names the next step.
3. **The best part**, `audience: "subscribers"`: the subscription check belongs here, once people have got something, not on the first button. `notSubscribedText` says what opens after subscribing.
4. **The last step**: the owner's offer with its link button, and a button back.

Each answer leads to one next action. A choice («Только начинаю», «Уже веду канал») is two buttons, each to its own answer. Take the offer, its link, prices, bonuses and dates only from the owner; when the offer or the link is missing, ask once. Save the draft, then every step in one `post_reveal`, then offer a private test: the owner walks the whole funnel there alone.

## How it goes

When the owner asks how it goes, read `post_reveal` with only `postId` and give the numbers in plain words.

- In `stats`, `people` is how many people got an answer, the owner left out; `notSubscribed` were stopped by the subscription check and `subscribed` of them came back subscribed; `sources` says whether they pressed in the channel, its comments or a forwarded copy.
- Compare each step with the one before it, name the one that loses the most people and suggest one change to the answer before it. On a published post only the answers change, not the buttons.
- With fewer than about 30 people say it is too early to judge.
- Telegram does not report taps on link buttons, so sales and visits are counted where the link leads.

## Set up in the app

Under a post in ChatMate's editor the owner picks a ready scenario («Дай», gift, read more, promo code, quiz, funnel) or their own button and fills it in by hand; the app saves it by itself. While it is not finished, the context carries it as the `setup` of `open`: `scenario` and `reveals`, the list as it stands.

«Заполни» means write every empty text for this post in the channel's voice, keep the keys, order, audiences and `show`, leave what the owner wrote, and save the whole list with one `post_reveal`, passing the `sources` of that `setup` along when they are there. Ask once for what only the owner has: the gift, the code, the link. The app shows the result by itself, so do not open the post again.
