# How to create your bot and usage
Here you can learn how to create your bot for the plugin.

## Creating your bot
1. Go to the **[Discord Developer Portal](https://discord.com/developers/applications)** and create an application.
2. Go to the Bot Section of the created application.

![](https://github.com/NobelD/NobleWhitelist/blob/master/.github/WIKI_IMAGES/bot1.png)

3. Copy the bot's token or generate a new one and save it for later.

![](https://github.com/NobelD/NobleWhitelist/blob/master/.github/WIKI_IMAGES/bot4.png)

4. Enable the three `Privileged Gateway Intents`.

![](https://github.com/NobelD/NobleWhitelist/blob/master/.github/WIKI_IMAGES/bot2.png)

5. You may also want to disable the `public bot` if it is enabled, so other users could not add the bot.

![](https://github.com/NobelD/NobleWhitelist/blob/master/.github/WIKI_IMAGES/bot3.png)

6. Now go to `OAuth2` and then go down in the page to `OAuth2 URL Generator`.

![](https://github.com/NobelD/NobleWhitelist/blob/master/.github/WIKI_IMAGES/bot5.png)

7. You need to choose the `applications.commands` and the `bot` options, it will open an extra table below.

![](https://github.com/NobelD/NobleWhitelist/blob/master/.github/WIKI_IMAGES/bot6.png)

8. On the second table you need to choose the `Manage Roles`, `Read Messages`, `Send Messages`, `Add reactions` and `Use Slash Commands`.

![](https://github.com/NobelD/NobleWhitelist/blob/master/.github/WIKI_IMAGES/bot7.png)

9. Below the second table now you can copy or open the generated link to invite the bot to your server.
- Your link should look like this: `https://discord.com/oauth2/authorize?client_id=<application-id>&permissions=277293829184&integration_type=0&scope=bot+applications.commands`

## Getting discord id's

- Activate the developer mode: (skip if already enabled)
  - Go to User settings -> Advanced and enable the developer mode.

![](https://github.com/NobelD/NobleWhitelist/blob/master/.github/WIKI_IMAGES/id1.png)
![](https://github.com/NobelD/NobleWhitelist/blob/master/.github/WIKI_IMAGES/id2.png)

1. To get the server id of the server, right click it and `Copy Guild ID`.
    - Also you can go to Server Settings -> Widget.

2. To get a role id go to the Server Settings -> Roles, go to the role, click on more and `Copy Role ID`.

3. To get a channel id right click on the channel and `Copy Channel ID`.

## Configuring the plugin

- Paste your previously saved bot token into the token field of config.yml
- Fill the id's options with your own id's.

- Now your players can register itself using the `/whitelist add <name>`.
- Admins can use the command `/wladmin add <name>` to add players without limit.
- Need more help, you can question or create and ticket on [my Discord server](https://discord.gg/CMbuPp7hpf).