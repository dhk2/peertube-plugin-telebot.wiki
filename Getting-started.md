## Step 1: Get a bot
From : [Telegram\(https://core.telegram.org/bots)
[BotFather](https://t.me/botfather) is the one bot to rule them all. It will help you create new bots and change settings for existing ones.

Creating a new bot
Use the /newbot command to create a new bot. The BotFather will ask you for a name and username, then generate an authentication token for your new bot.

The name of your bot is displayed in contact details and elsewhere.

The Username is a short name, to be used in mentions and t.me links. Usernames are 5-32 characters long and are case insensitive, but may only include Latin characters, numbers, and underscores. Your bot's username must end in 'bot', e.g. 'tetris_bot' or 'TetrisBot'.

The token is a string along the lines of 110201543:AAHdqTcvCH1vGWJxfSeofSAs0K5PALDsaw that is required to authorize the bot and send requests to the [Bot API](https://core.telegram.org/bots/api). Keep your token secure and store it safely, it can be used by anyone to control your bot.

Use the /setdomain command and set it to the domain of the PeerTube instance.
**optional:**
/setuserpic with a picture that represents the PeerTube instance
/setmenu with the following block currently:
`mute - choose notifications to mute`
`unmute - choose notification to enable`
`settings - view user settings`
`setname - change user name`
`setsync - configure youtube synchronization`

## Step 2: Configure plug-in
Once the telebot plugin is installed, click the settings button to setup the needed data

Create an account for the bot with administrative access. Use the credentials for that 
For Youtube importing to work supply the address of an invidious server
Provide the telegram bot name and key from step 1

optionally provide the UUID of a channel and/or playlist that will automatically alert all telegram enabled users of new videos
Checkboxes used to determine which kind of alerts are muted by default for users. 
## step 3: profit!
Users can now create accounts and receive notifications. They can configure their alerts and configure channels to synchronize with youtube