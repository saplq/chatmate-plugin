# Formats, photos and files

How a channel post is laid out and how files get into it. The rules of the main skill file apply here too.

## Contents

- Choose the format
- Requests
- Rich posts
- Polls and quizzes
- How a post looks
- A post that answers another
- Photos, videos and files
- A new image

## Choose the format

- **Classic**: text, or one file or an album with one caption. Buttons stand one per row under the post, up to 6; an album cannot have buttons. Telegram caps a caption at 1024 characters.
- **Rich** (`format: "rich"`, the owner calls it «Rich-разметка», up to 32,768 characters where classic text ends at 4096): ordered `richBlocks` for headings, lists, media or buttons between paragraphs, buttons side by side and buttons inside a sentence. Choose it from ordinary words such as «вставь фото между абзацами» or «кнопки в ряд».
- **Poll** (`format: "poll"`): a question with answers to vote on, or a quiz.

When changing formats, carry across the other content and files.

**Button colour** (`style`, any format): `primary` is blue for the main action, `success` green for signing up or buying, `danger` red only for a warning. Leave it out for the usual look; colour a button when the owner asks or one action should stand out.

## Requests

Each is `post_draft` in the format named here.

- «Поставь фото между абзацами»: Rich, with the text and photo blocks in reading order.
- «Сделай таблицу с ценами», «Чек-лист с заголовком, который раскрывается»: Rich, in a text block.
- «Сверни длинную цитату»: classic or Rich, a folded quote.
- «Собери эти фото в коллаж»: Rich, with a collage block holding them.
- «Сделай карусель из фото»: Rich, with a slideshow block.
- «Кнопки по центру»: that buttons block with `align: "center"`.
- «Сделай опрос, когда удобнее стрим»: a poll, the question as `body` and the answers in the poll's `options`.
- «Убери превью ссылки»: `linkPreview: "off"`. «Подпись над фото»: `captionAbove: true`. «Спрячь фото под спойлер»: `spoiler: true`.
- «Ответь этим постом на вчерашний», «Сделай ответ на этот пост» with a link: `replyTo`, see A post that answers another.
- «Сделай викторину, правильный второй»: a poll of the quiz type whose `correctOptionIds` holds 1, since answers count from 0.

## Rich posts

- For a table, put a Markdown header, separator and rows in one text block, with no more cells in a row than in the header (at most 20). A caption, merged cells and vertical alignment need the `table` tag. Inline links and pills stay inside the text. A separate buttons block with one primary link button makes the wide button inside the message, not under it.
- Text blocks also take lists inside lists, checklists, quotes with a list or a table inside and the author's name at the end, dividing lines, notes, formulas, highlighted words, small digits, a pull quote, small print and a block with a title that opens. The `post_draft` description shows how each is written. Captions take the marks of a line, such as bold and links.
- One buttons block is one row of up to 8 side by side; several blocks make several rows. `align` (`left`, `center`, `right`) only when the owner asks where a row stands.
- A button inside a sentence is Telegram's `tg-button` tag in a text block, with its address, an optional `style` and the words of the button between the tags, as the `post_draft` description shows. A post holds up to 24 buttons.
- A collage block lays out 2 to 10 photos and videos of the draft as an album; a slideshow block shows them one at a time with dots to swipe. Its `items` are the files in order, each with its kind and `fileId`, and the block takes one optional `caption`. A collage fits «альбом с кнопками», «фото рядом» or a gallery between paragraphs; a slideshow fits «карусель» or «листать».

## Polls and quizzes

The question is plain `body` text, up to 300 characters without Markdown, and `poll` holds 1 to 12 `options`. A quiz also names its type, its `correctOptionIds` and, if useful, an `explanation`.

Set Telegram's switches only when the owner asks: `anonymous: false`, `multipleAnswers`, `revoting: false`, `shuffle`, `hideResultsUntilCloses`, `membersOnly`, `openPeriod` in seconds. Link buttons may go under a poll; files and Rich blocks may not. Once published it cannot change, only close.

## How a post looks

Three switches of `post_draft`, only when the owner asks. Sent alone with the `postId` and `version`, they change nothing else.

- `linkPreview`, for a classic text post with a link: `off`, `large`, `above` the text, `large_above`, or `auto` for the usual one.
- `captionAbove`: the words stand above the photo, video or GIF of a classic post.
- `spoiler`: photos and videos open on a tap.

In a classic or Rich text a quote whose first line starts with two asterisks and the sign `>` stays folded until a tap. Classic text takes bold, italic, underline, strikethrough, spoilers, code, links, headings, lists, checklists and quotes. A table or a block with a title that opens exists only in a Rich post, so choose Rich for it from the start. A backslash before a sign keeps the sign itself, such as a plain star.

## A post that answers another

`replyTo` in `post_draft` makes the post an answer in Telegram, with the other post shown above it. Name that post in one of three ways:

- one made in ChatMate: `postId`;
- a post of this channel that the owner wrote in Telegram: `messageId`, its number in `channel_history`;
- any post the owner sends as a link, of this channel or another one: `link`.

`quote` shows chosen words of that post; copy them from it letter for letter, up to 1024 characters. `replyTo: null` takes the answer off a draft. Once a post is out, what it answers cannot change.

The bot must be able to see the other post: a private channel without the bot in it is refused. When the other channel forbids copying, Telegram publishes the post without the answer, and the result says so: tell the owner.

## Photos, videos and files

A post takes up to 10 photos, MP4 videos or documents, 50 MB together and 10 MB per photo. Photos and videos share an album; documents go in their own, and so does music. A GIF or a voice message goes alone, with its text. A file needs a saved draft, so save it with `post_draft` first; if the owner forbids even an intermediate save, explain that and stop. Never invent file references, ids or links.

`post_attach_media` takes the files from wherever they are and places them, in one call, and its result shows the post with them in its card. Its description lists the sources and what each needs. Act like a person asked «добавь ту картинку выше»: take the picture without asking the owner to give it again or find a link.

Try in this order:

1. A file or picture of this chat. When this app offers `post_attach_chat_files`, use it for the files of the chat, with the draft's id and version. Its result gives the draft's new version and the ids of the files; the card does not open by itself, so show the draft with `posts` and its `postId`.
2. The place the owner named, another connector included.
3. Their Telegram message: the last file they sent, for example to their ChatMate bot, or the one they mean in a connected chat. A file from a connected chat may be anyone's.
4. A file already on another draft.
5. A new image.

Ask the owner to add a file by hand only when none of this reaches it: open the draft with `channels` and its `postId`, where its editor takes drops, pastes and «Фото». Never ask them to put a file on a hosting site for a link.

**Placing.** In a Rich post pass `richBlocks`, the complete layout, where a new file is named by its source, its place in the list of sources counted from 0; a collage or slideshow item names its file the same way. Files the layout leaves out go at its end. Without `richBlocks`, `at` puts the new files at that position among the post's files or blocks, by default at the end.

**Refused files.** ChatMate checks each file itself. A picture is kept as a JPEG without metadata, so no location leaves the owner's phone. HEIC and MOV are refused with what to send instead (JPEG or PNG, MP4, or the owner sends it to their bot). A refusal names the source and what to try next; nothing is added until every source works.

## A new image

Generate it in the same turn with the image tool this app has, or with an image generator the owner connected and asked for. If the generator returns a job, wait for the finished image in this turn. Then add the actual image with `post_attach_media`. For several new images, generate each, then add them together.

If generating or adding fails, say what is missing and whether a draft without the file exists. Save a text-only draft only if the owner asked for one. Keep the generator's links out of the reply.
