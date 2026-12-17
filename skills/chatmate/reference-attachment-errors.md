# Attachment errors and limits

Part of the ChatMate data reference: [reference.md](reference.md).

## Attachment errors and limits

- media unavailable: the file could not be read just now (a Telegram fault or a broken file); try once more in a minute, then say you could not open it. A text result whose `limitations` begin with the word Pending means Telegram did not hand the file over yet: read it again in about a minute and do not ask anyone to send it again.
- media too large: the file exceeds 18 MiB (below the hosted Telegram API limit); ask for a smaller copy/link.
- original too large: the original is larger than the 2 MiB a tool result can carry; use `auto` for supported pages and text.
- media too complex: file exceeds parser, pixel, page or time limits; ask for a smaller/simpler document.
- unsupported media: no reader for this format. document locked: encrypted/password-protected copy.
- `get_attachment`: `attachment_id`, `version`, optional `representation` (`auto`, `text`, `image`, `original`), PDF `page` (1–2000), text `offset`. Follow returned `next_offset` before `next_page`; never assume one call reads a whole document. For `voice`, `audio` and `video_note`, `auto`/`text` return the full stored transcript in parts (text only; `image` is refused) and, when none exists, a short placeholder with the clip's length and the reason, such as monthly transcription minutes used up. `get_messages` prepares at most one new clip per call; `get_message_context` prepares only the anchor clip. Read each remaining attachment with `transcript_next_action` separately.
- `describe_attachment`: `attachment_id`, `version` of a photo or sticker preview, `description` (1–500 characters, in the owner's language: who or what, place, amounts, dates, purpose) and optional `text_in_image` (up to 4000, verbatim: all the words you read). Call it after inspecting the image from `get_attachment`, for a photo with no note yet or when the owner asks; a new call replaces the note. Search finds its words (`matched_in: image_description`). It needs the owner's write consent; other media return unsupported media.
- JPEG/PNG/WebP are returned as JPEG at up to 2400 pixels on the long edge and 2 MiB; `image_scaled` indicates reduced dimensions. Each PDF `auto` page includes its text and visual rendition. PDF `text` explicitly omits visuals.
- Static stickers can be read as images; animated/video stickers use an available static thumbnail where Telegram supplied one. This does not inspect animation or sound. Without a supported preview, explain that the media is unsupported or the preview is missing rather than inventing what the sticker depicts. Reusing its attachment for sending does not require image decoding.
- DOCX paragraphs, tables, headers and notes and XLSX sheet names, cell references and stored values are read; embedded pictures/charts/layout are excluded. CSV, TXT, TSV, MD and JSON files must be UTF-8, or UTF-16 with a byte order mark. Text is delivered in parts of at most 12000 UTF-16 units.
- Office files: at most 2048 entries, 8 MiB per selected part and 24 MiB in all; outside links and macros in them are never followed or run, and reading stops after 20 seconds.
- A file is accessible only while the source message is retained and this connection has current access. Telegram IDs belong to the original bot. Replacing/deleting the bot can make a file unavailable; no independent archive is promised.
