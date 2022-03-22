# Commands
All commands require an admin role which you can set by using `/admin add` (requires administrator permissions on the server). The bot will reply with missing permissions otherwise. Executing a command without any argument will prompt the bot to provide you with instructions on how to use the command effectively.

- `/help` shows this set of commands along with a link to the repository.
- `/message new` starts the creation process for a new reaction role message. Check [below](#example) for an example.
- `/message edit` edits the text and embed of an existing reaction role message.
- `/message reaction` adds or removes a reaction from an existing reaction role message.
- `/settings notify` toggles sending messages to users when they get/lose a role (default off) for the current server (the command affects only the server it was used in).
- `/settings colour` changes the colour of the embeds of new and newly edited reaction role messages.
- `/settings activity` adds or removes an activity for the bot to loop through and show as status.
- `/settings systemchannel` updates the main or server system channel where the bot sends errors and update notifications.
- `/settings language` sets a new language for the bot. Currently available languages are: `en-gb` (English), `it-it` (Italian).
- `/admin` adds or removes the mentioned role or role id to/from the admin list. Requires administrator permissions on the server.
- `/bot kill` shuts down the bot.
- `/bot restart` restarts the bot.
- `/bot update` updates the bot and restarts it. Only works on `git clone` installations. Check the [setup](#setup) section to learn how to install with git.
- `/bot version` reports the bot's current version and the latest available one from GitHub.