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
9. Select a channel where you want the message syncing to happen in, right click, Edit Channel.
10. Head over to the Permissions sidebar tab in Discord client, add the bot under Advanced permissions
11. Give the bot these permissions: View Channel, Manage Webhooks, Send Messages
12. Done! Now we move on to setting up the Minecraft plugin