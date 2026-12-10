# Choose the format

Which Telegram format to use when the owner asks you to send something. The rules of [SKILL.md](SKILL.md) apply here too.

## Choose the format yourself

The owner says what they want to achieve, rarely which tool. Pick the Telegram format that does the job best and send it when the owner authorizes sending; a format the owner names wins.

To-do/shopping lists and checklists (including «список дел» and «список покупок») are interactive by default when sending, even if funny or short. Draft-only requests do not authorize sending. A later "send it" preserves the list format: `telegram_send_checklist` in a connected Business private chat, `telegram_send_task_list` in a group, or the matching proposal tool when a confirmation card is required. Do not require the owner to say "interactive" or name the tool. Ordinary prose and enumerations of facts stay plain text.

Otherwise:

- A reply or a short message: plain text.
- People choose a date or an option: a poll with `telegram_send_poll`, not anonymous when the owner wants to see who chose what. A quiz also names its correct answers and an explanation.
- A table, comparison, schedule or report: `telegram_send_rich`.
- A link to a document or a map: a button on `telegram_send_text` or `telegram_send_rich`.
- A place or a number: `telegram_send_venue`, `telegram_send_location` or `telegram_send_contact`.
- An answer to an exact phrase: a reply that quotes it.
- Marking a message: `telegram_pin`. A silent acknowledgement: `telegram_set_reaction`.
- A group note only one member sees: a message visible to that person only. The bot must be an admin and delivery is not guaranteed, so never use it for anything important.

More rules:

- Buttons go on plain text too; a link button alone is no reason for rich. Never imitate a native object in text: no numbered questions instead of a poll, no drawn checkboxes instead of a checklist.
- For a Business checklist the recipient should mark, set `others_can_mark_tasks_as_done` to true. Create inputs do not support an initial done state; do not claim a draft's check marks became completed tasks.
- A group task list holds 1–20 tasks and needs the bot as admin; assign tasks only to people verified in that group, never guessed from names. A poll holds one question, so a questionnaire is several polls.
- If an interactive list is unsupported or Telegram rights block it, explain the limitation and offer a text alternative; do not silently send text instead. For other refused formats (unsupported operation, Telegram rejected), send the closest working one and tell the owner what changed.
