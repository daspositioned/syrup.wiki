**tl;dr the bot does not permanently retain any private data.**

---

For each guild, the following data is stored:
- The level and XP of each user, who is identified by their ID.
- A list of level roles, which are identified by their IDs.
- A list of blocked users & channels, both of which are identified by their IDs.
- Generic guild-specific settings (e.g., settings affecting level role behavior).

This information can be deleted by guild administrators, and data removal requests should be redirected to them.

For each user, the following data is stored:
- Reminders, including the ID of the channel they were created in and an optional text.

Reminders are erased from storage when they expire, but they can also be deleted via `/reminder remove` or `/reminder nuke`.