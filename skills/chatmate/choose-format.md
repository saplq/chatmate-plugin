# Choose the format

Which Telegram format to use when the owner asks you to send something. The rules of [SKILL.md](SKILL.md) apply here too.

## Choose the format yourself

The owner says what they want to achieve, rarely which tool. Pick the Telegram format that does the job best and send it when the owner authorizes sending; a format the owner names wins. Flat arguments: [reference-actions.md](reference-actions.md).

To-do/shopping lists and checklists (including «список дел» and «список покупок») are interactive by default when sending, even if funny or short. Draft-only requests do not authorize sending. A later "send it" preserves the list format: `telegram_send_checklist` in a connected Business private chat, `telegram_send_task_list` in a group, or the matching proposal tool when a confirmation card is required. Do not require the owner to say "interactive" or name the tool. Ordinary prose and enumerations of facts stay plain text.

Otherwise: plain text for a reply or a short message; `telegram_send_poll` for people to choose a date or an option (`is_anonymous: false` to see who chose what), with the quiz type, `correct_option_ids` and `explanation` for a quiz; `telegram_send_rich` for a table, comparison, schedule or report; `buttons` on `telegram_send_text` or `telegram_send_rich` for a link to a document or map; `telegram_send_venue`, `telegram_send_location` or `telegram_send_contact` for a place or a number; `reply_to_message_id` with `quote` to answer an exact phrase; `telegram_pin` to mark a message; `telegram_set_reaction` for a silent acknowledgement; `visible_to_person_id` for a group note only one member sees (the bot must be an admin and delivery is not guaranteed, so never for anything important).

- Buttons go on plain text too; a link button alone is no reason for rich. Never imitate a native object in text: no numbered questions instead of a poll, no drawn checkboxes instead of a checklist.
- For a Business checklist the recipient should mark, set `others_can_mark_tasks_as_done: true`. Create inputs do not support an initial done state; do not claim a draft's check marks became completed tasks.
- A group task list holds 1–20 tasks and needs the bot as admin; `assignee_person_ids` take only `person_id` values verified in that group, never guessed from names. A poll holds one question, so a questionnaire is several polls.
- If an interactive list is unsupported or Telegram rights block it, explain the limitation and offer a text alternative; do not silently send text instead. For other refused formats (unsupported operation, Telegram rejected), send the closest working one and tell the owner what changed.
