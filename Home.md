# Reaction Light - Wiki
_Easy to use self-hosted reaction role Discord bot written in Python._

[![Reaction Light Discord Server](https://img.shields.io/discord/914952998109716531?color=5865f2&logo=discord&logoColor=ffffff)](https://discord.gg/cqxZQkhhHm)

# Deployment
First, you need to create a bot user on [Discord Developer Portal](https://discord.com/developers/applications/).

Once you created a bot, you will need to activate the message content intent under the bot section, as well as saving the bot token you generated for later use in this installation guide.

Before moving onto downloading and running the bot, invite the bot user you have just created to your server with the following link (ensuring to replace **CLIENT_ID** with the ID shown in the general information tab):
```
https://discord.com/oauth2/authorize?&client_id=CLIENT_ID&scope=bot%20applications.commands&permissions=2415978560
```

On your Discord server, go to: `Server Settings > Roles` and move `Reaction Light` in a position that is above all roles that it needs to add/remove. The bot only has permission to manage the roles below its own role.

Continue below depending on your preferred deployment method ([Docker](https://github.com/eibex/reaction-light/wiki#docker), [Unraid](https://github.com/eibex/reaction-light/wiki#unraid), [Git](https://github.com/eibex/reaction-light/wiki#git)).

## Docker
Create a directory to store your configuration and database files in the location you prefer:
```shell
mkdir -p reaction-light/files
cd reaction-light
```

Inside the directory create a file named `config.ini` with the following contents:
```config
[server]
token = INSERT_YOUR_TOKEN
name = Reaction Light
system_channel =
logo = https://raw.githubusercontent.com/eibex/unraid-templates/master/logos/reactionlight.png
colour = 0xffff00
language = en-gb
```

Replace `INSERT_YOUR_TOKEN` with the token you generated beforehand. You can change the bot's name and embed's logo (not to be mistaken with the bot's avatar) by replacing the values accordingly.

You can pull the Docker image of Reaction Light from our [GitHub Packages](https://github.com/eibex/reaction-light/pkgs/container/reaction-light):
```shell
docker pull ghcr.io/eibex/reaction-light:latest
```

Once you pulled the last Docker image, you can run the container (replacing the `/path/to/reaction-light` strings with the location of your `reaction-light` directory):
```shell
docker run -d \
  --name reaction-light \
  --restart always \
  -v /path/to/reaction-light/files:/bot/files \
  -v /path/to/reaction-light/config.ini:/bot/config.ini \
  ghcr.io/eibex/reaction-light:latest
```

Now the bot should be up and running. Run `rl!admin @Role` to give users with that role permission to create reaction-role messages (even administrators need it). You need to be a server administrator to use this command.

## Unraid
Create a "config.ini" file in your Reaction Light appdata directory using the terminal and give it proper permissions (change the directory location if needed):
```shell
mkdir -p /mnt/user/appdata/reaction-light/files
nano /mnt/user/appdata/reaction-light/config.ini
```

Paste in the opened window the following content:
```config
[server]
token = INSERT_YOUR_TOKEN
name = Reaction Light
system_channel =
logo = https://raw.githubusercontent.com/eibex/unraid-templates/master/logos/reactionlight.png
colour = 0xffff00
language = en-gb
```
Replace `INSERT_YOUR_TOKEN` with the token you generated beforehand. You can change the bot's name and embed's logo (not to be mistaken with the bot's avatar) by replacing the values accordingly. Exit the editor with `CTRL+X` and save it by typing `Y` followed by `ENTER`.

Now install the bot via Unraid.

## Git
Clone the repository using:
```shell
git clone https://github.com/eibex/reaction-light.git
```

_`git` comes pre-installed on most Linux-based operating systems. On Windows, if you are not familiar with git, you can use [GitHub Desktop](https://desktop.github.com/)_

While inside the `reaction-light` directory, install requirements via pip using:
```shell
python3 -m pip install -r requirements.txt
```

Run `setup.py` and follow the instructions or create a `config.ini` file (example provided in `config.ini.sample`) or edit it manually.
```shell
python3 setup.py
```

Insert the token of your bot (found at: https://discord.com/developers/applications/). You can set most of the other values via commands later (set manually `name` and `logo`, which appear in the footer of each embed).

If you do not have or want to use `tmux` or `screen`, the bot can be run as a background task by using:
```shell
nohup python3 bot.py &
```

Now the bot should be up and running. Run `rl!admin @Role` to give users with that role permission to create reaction-role messages (even administrators need it). You need to be a server administrator to use this command.

# Updating
You can view new features in the [changelog](https://github.com/eibex/reaction-light/blob/master/CHANGELOG.md).

If you set a system channel in `config.ini`, your bot will check for new versions from this repository. If updates are available a message is sent briefly outlining the update process. This process varies depending on how you installed the bot.

## Update a git install with a command
Type `/bot update` to update the bot and restart it.

_Note: If you update a docker installation with the `/bot update` command and you need to update a dependency (i.e. disnake, python), you will need to update the Docker container manually._

## Updating a Docker installation
First, stop and delete the reaction-light container using:
```shell
docker stop reaction-light && docker rm reaction-light
```

Re-pull the Docker image using:
```shell
docker pull ghcr.io/eibex/reaction-light:latest
```

Create and start a new container using:
```shell
docker run -d \
  --name reaction-light \
  --restart always \
  -v /path/to/reaction-light/files:/bot/files \
  -v /path/to/reaction-light/config.ini:/bot/config.ini \
  ghcr.io/eibex/reaction-light:latest
```

Optionally, remove _all_ orphaned images:
```shell
docker image prune -a
```

## Manually updating a git install
- Navigate to the reaction-light directory
- Run `git pull origin master`
- Shutdown the bot by using the `/bot kill` command. You can also use `/bot restart` on Linux-based systems.
- Start the bot again