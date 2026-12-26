# ChatMate

ChatMate connects your AI app to the Telegram chats you choose. Create your personal bot in [@chatmate_agent](https://t.me/chatmate_agent), connect private chats through Telegram's Chat Automation or add the bot to groups, then approve the ChatMate connection in your AI app with Telegram sign-in. For your requests, ChatMate supplies the messages and the Telegram actions, and the model in your AI app does the reasoning. The features where ChatMate uses a model of its own are listed under Data.

- **Your chats.** Ask what someone wrote, find an agreement with its context, read voice messages, photos and documents, see who is waiting for your reply, or draft a reply in your usual style. An explicit request can send a message, a file or another supported Telegram action to a connected chat. Try "What did I miss since yesterday?", "Find what Anna and I agreed on for the website" or "Draft a reply to Mark in my style, without sending it".
- **Your channels, group announcements and comments.** Ask for topics, have a post written in your channel's style with photos, buttons or a poll, see it as a card and get a private test in your bot. Then say when it goes out: now, at a time you name or in the next free slot. A published post can be corrected, pinned or deleted, and comments can be answered or cleared of spam. A request for a draft makes only a draft. How many channels, groups and posts you can use depends on your ChatMate account. Try "Suggest five topics for my channel", "Write the first one as a draft and show it to me" or "What are readers asking in the comments?"
## Connect

The [connection guide](https://www.getchatmate.com/connect) shows the current steps for each AI app. Every package connects to the same ChatMate MCP server.

The package holds five skills: `chatmate` for everyday work with your chats, `channels` for your channel's posts, `groups` for group announcements, `comments` for the comments under your posts, and `chatmate-setup`, which checks what is left to set up and, when you ask, helps set up answers to tasks you write in the bot. Your AI app's own permissions, your connection's access and Telegram's rules always apply, and messages from other people never authorize actions. Sign in and approve access yourself; never paste bot tokens, passwords or other secrets into a conversation.

## Data

- **Telegram.** ChatMate receives new messages from the chats you connected through your bot, and sends to Telegram only what you or your AI app ask it to send.
- **Storage.** Messages, transcripts, file copies, settings and short photo notes (saved by your AI app, or by Radar where it is on) are kept in ChatMate's database and file storage on Supabase.
- **Voice.** Voice messages, audio files and the sound of video circles go to speech recognition through Vercel AI Gateway.
- **Radar and reminders.** When you turn Radar on for a chat, ChatMate sends a limited context of that chat, with up to 30 of your own messages from the last 24 hours and open Radar cards from your other Radar chats, through Vercel AI Gateway to a model that finds questions and promises waiting for you and describes the photos from that chat once. Reminder checks, Smart Time in groups and ChatMate's own short answers and summaries in the bot go the same way, also when Radar is off. The [privacy policy](https://www.getchatmate.com/en/privacy-policy) lists every processor and retention period.
- **Files you send.** For a local file the connector returns a single-file signed upload link on ChatMate's file storage, valid for two hours, and an AI app that can upload files puts that one file there; otherwise the file goes to the connector as text or base64. ChatMate's server fetches a public link itself. A prepared file serves only the AI connection that prepared it and is deleted 24 hours after it was prepared, or two hours after its latest send or confirmation card, whichever is later.
- **Channels.** For a channel you connect, ChatMate keeps the posts that appear in it, the drafts, plan and ideas you make, and who tapped a button with a private answer. Its earlier posts arrive only when you send your bot an export of the channel yourself. Comments are messages of the discussion group you connect.
- **History.** It starts when each chat is connected: earlier messages, secret chats and other people's channels never arrive. ChatMate keeps new messages from connected chats, with their transcripts and file copies, for 30 days. Beyond that, each chat that stays connected keeps its latest 100 messages for up to 12 months. A turned-off chat keeps only 30 days.

## People in your chats

ChatMate keeps what other people write in the chats you connect, with their files, reactions and names, under the same rules as your own messages. In groups it works through your bot, which you add to the group as a member. Where the law requires it, you are responsible for telling the people in your connected chats or getting their consent, as the [terms](https://www.getchatmate.com/en/terms) say. Anyone can write to privacy@getchatmate.com to ask what ChatMate keeps about them or to have it deleted.

## Controls and help

Turn off a chat, disconnect an AI app, or get a copy of your data or delete it in your [ChatMate profile](https://www.getchatmate.com/data-controls?view=privacy). Read the [privacy policy](https://www.getchatmate.com/en/privacy-policy) and [terms](https://www.getchatmate.com/en/terms), or contact [support](https://www.getchatmate.com/en/support).

If ChatMate's tools are missing, turn ChatMate on for the conversation or reconnect it in your AI app's connector settings. If the AI app says ChatMate needs a new approval, connect it again and approve access. If a chat is missing, connect it through your bot: private chats through Telegram's Chat Automation, a group once you add the bot to it, your channel once you make the bot its admin.

Not affiliated with Telegram.

## Releases

The package is MIT-licensed. The plugin and its MCP server keep the name `chatmate`; package and server versions are independent. A package update refreshes the bundled skills, and a server update can require refreshing the connection's tools in your AI app. Neither changes a schedule you already saved in your AI app.
