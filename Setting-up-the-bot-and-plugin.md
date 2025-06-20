# Setting up the Discord bot and Minecraft plugin
## Discord Bot Setup
1. Head over to https://discord.com/developers/applications.
2. Click the "New Application" button. Use any application name you want.
3. Head over to the Installation sidebar tab, set the installation context to Guild Install only.
4. Set the Install Link to None. Save your changes with the button that will appear at the bottom of the screen.
5. Head over to the Bot sidebar tab, in Authorization Flow set Public Bot to OFF.
6. In Privileged Gateway Intents, set Server Members Intent and Message Content Intent to ON. Save your changes.
7. Head over to the OAuth2 sidebar tab, go to the OAuth2 URL Generator, click the "bot" scope, scroll down to the bottom of the page, make sure the Integration Type is Guild Install and copy the generated URL.
8. Paste the generated URL in your browser. Invite it to any servers where you want the bot to be active in.
9. Select a text channel where you want the message syncing to happen in, right click, Edit Channel.
10. Head over to the Permissions sidebar tab in Discord client, add the bot under Advanced permissions
11. Give the bot these permissions: View Channel, Manage Webhooks, Send Messages
12. Done! Now we move on to setting up the Minecraft plugin
## Minecraft Plugin Setup
1. Add the Craftcord jar file into your Spigot/Paper/PurpurMC plugins directory (For developers using automatic server setup, skip this step).
2. You will be greeted by the following warning:
```
[19:48:53 WARN]: [Craftcord] Your token is still the default placeholder token, please specify a token in config.yml
[19:48:53 WARN]: [Craftcord] This plugin will silently fail with the placeholder token.
```
3. At this point the plugin config file should have been generated. Stop the server with the `/stop` command open the `plugins/Craftcord` folder, edit the `config.yml` file.
4. Go back to https://discord.com/developers/applications, select your bot, go to the Bot sidebar tab, hit "Reset Token" and copy the token. KEEP THIS SECRET FROM ANYONE
5. Replace `yourDiscordBotTokenHere` placeholder with the token, WITHOUT removing the double quotations surrounding it.
6. Go back to the channel in the server where you added the Discoord bot. Select the text channel you previously determined to use, right click, then click Copy Channel ID.
7. Paste the Channel ID as an entry under `textChannels`
8. Optionally, you can map Minecraft usernames to Discord usernames (so that in the text channel, it appears as if a Discord user playing in the Minecraft server is sending a message with the appropriate username and profile picture). The key is the Minecraft username, the value is the Discord username (NOT display name). Please do not remove the double quotation marks.
9. Start the Minecraft server again. Nice, installation is done!