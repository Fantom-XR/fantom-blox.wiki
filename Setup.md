👋 Welcome! These instructions include setup + hosting for Fantom Blox on repl.it.

## 🌵 Create a repl.it account.
First step is to create an account at [https://repl.it](https://repl.it). To do this, head to [https://repl.it/signup](https://repl.it/signup) and sign up.

## ➕ Create the Fantom Blox repl and download Fantom Blox on it.
Once you've created an account at repl.it signed in to it, head to the home page at [https://repl.it/~](https://repl.it/~) and select "new repl" at the top right.

![Example](https://media.discordapp.net/attachments/817822882213789746/817824221631086652/unknown.png?width=1025&height=49)

Then set the language to "Nodejs" and click on "Create Repl".

![Example](https://media.discordapp.net/attachments/817822882213789746/817824325843288145/68747470733a2f2f692e6779617a6f2e636f6d2f303434363330666238643334366263346165326134383634333065376530.gif?width=591&height=422)

Right click in the editor and click on "Command Palette". Then search and select "Open Shell".

![Example](https://cdn.discordapp.com/attachments/817822882213789746/817824474681704498/68747470733a2f2f692e6779617a6f2e636f6d2f626466356638666335313233376230316466396662636137366563663463.gif)

Next, download Fantom Blox to your project in the shell (the bottom right of the screen) with `git clone https://github.com/Fantom-XR/fantom-blox.git`.

Move the Fantom Blox files out of the Fantom Blox folder and instead into the main app directory with `mv ./fantom-blox/* ./`.

Finally, delete the unnecessary fantom-blox folder by clicking the 3 dots to the right of the fantom-blox folder under "Files" and selecting "Delete". When prompted, confirm deleting the folder by clicking "Yes, delete this folder".

Congratulations! You have officially installed Fantom Blox onto your repl. Continue with the instructions below to set it up.

## 🚀 Start editing the config.
To do this, create the `.env` file by clicking the "Add file" icon to the right of "Files".

Then, paste the text below into the file:

```
token=
prefix=
cookie=
groupId=
maximumRank=
logchannelid=
shoutchannelid=
```

Then fill out the fields. There are instructions below for what to put for each field.

### 🔑 token
To find this, head to https://discordapp.com/developers and login with Discord (if prompted to). Then click New Application at the top right. 

Pick an application name. This can be anything, like "(group name) Ranking Bot". 

Click "Create" after you picked the name.

Now you are on your application's setting page. Click Bot on the side. 

At the top right, click Add Bot.

![Example](https://media.discordapp.net/attachments/817822882213789746/817824512631636019/unknown.png)

Then click Yes, do it. 

![Example](https://media.discordapp.net/attachments/817822882213789746/817824535910809651/unknown.png)

You now have a bot account! Now make sure you **disable** Public Bot so only you can add the bot to a server.

![Example](https://media.discordapp.net/attachments/817822882213789746/817824558735818752/unknown.png?width=1025&height=131)

The next step you have to do is copy the token. To do this, click Copy under Click to Reveal Token.

Please note that by sharing this with Fantom Blox, you are giving the Fantom Blox code full access to the bot account you just created. Never share your token with anyone! It gives them full access to your bot account. 

### 🏷️ prefix
What do you want to be the prefix for your commands? It can be anything.

### 🍪 cookie
To find this, you need to create a bot account at https://roblox.com in an incognito tab (because logging out invalidates the cookie) and give it a rank that can manage roles in your group. Then, right click anywhere and click Inspect Element or Inspect. At the top of the code that popped u you will see some tabs like Elements and Console. For this, you will need to go to Application. If you don't see it, click the >> and then Application. Then, on the left side of the Inspect Element popup, click the arrow by Cookies. Then, select https://roblox.com - you will then see some information. Next, copy the value of .ROBLOSECURITY.

Please note that by sharing this with Fantom Blox, you are giving the Fantom Blox code full access to the bot account you just created. Next, do not log out of Roblox. Simply close the tab. Once you start Fantom Blox, you will be automatically logged out of the bot account. Never share your cookie with anyone! It gives them full access to your bot account.

### 🍭 groupId
To find this, go to your group page and copy the small string of numbers in the link.
### 🔢 maximumRank
What do you want the maximum rank number that Fantom Blox can rank to, to be? It can't be above the Roblox bot's rank number.
### 📜 logchannelid
If you don't want a log channel, type "false". Otherwise, follow the following instructions to set a log channel.  
To do this you will need to first enable Developer Mode if it isn't already by first going into User Settings.

Then go to Appearance on the left sidebar.

![Example](https://media.discordapp.net/attachments/817822882213789746/817824584518467604/unknown.png)

Next, enable "Developer Mode" at the bottom.

![Example](https://media.discordapp.net/attachments/817822882213789746/817825433570508830/unknown.png)

Next, exit out of settings right click on the channel you'd like Fantom Blox to log ranking actions in and click Copy ID.

![Example](https://media.discordapp.net/attachments/817822882213789746/817824608274612224/unknown.png)
### 📣 shoutchannelid
Follow the same instructions as the previous step "What is the Discord log channel ID?", but instead of right clicking the ranking log channel, right click the channel you'd like Fantom Blox to log shout messages in.

## 🚪 Invite your bot.
Inviting the bot is easy. Just head back to the application page on [https://discord.com/developers](https://discord.com/developers) and click OAuth2 on the side. 

Then, if you scroll down you will see Scopes and a ton of check boxes. Check the "bot" box so there is a check mark in the box.

![Example](https://media.discordapp.net/attachments/817822882213789746/817824634698858496/unknown.png?width=1025&height=262)

Then scroll down to "Bot Permissions" and select the permissions you would like the bot to have. Note that if you don't give the bot the "Administrator" permission, you will need to make sure the bot has access to the channel that it has to respond to commands in.

![Example](https://media.discordapp.net/attachments/817822882213789746/817824656513040384/unknown.png?width=914&height=422)

Next, you can look at the bottom of scopes and head to the link it shows to invite the bot.

![Example](https://media.discordapp.net/attachments/817822882213789746/817824679535312946/unknown.png?width=1025&height=326)

Once you head to that link, you will be prompted to choose what Discord server you would like to add your bot to.

Click "Continue" once you choose the server:

Confirm the permissions you are giving the bot and click "Authorize" to add the bot to your server.

The bot is now in your server!

## 🌅 Launch the bot
You can launch the bot by clicking "Run" at the top middle of the repl but it will go offline soon if you don't do the next step.

![Example](https://cdn.discordapp.com/attachments/817822882213789746/817824745437397032/68747470733a2f2f692e6779617a6f2e636f6d2f306236333163353931333630313866653335316536626433333730356164.gif)

## 🛏️ Setting up UptimeRobot
To set up UptimeRobot, head to [https://uptimerobot.com/](https://uptimerobot.com/) and create an account or sign in. Then head to the dashboard. Select "Add New Monitor" at the top left and set "Monitor Type" to "HTTP(s)". You can set the "Friendly Name" to anything, although to be more organized, we recommend setting it to your bot's name.

Set the "URL (or IP)" to this: `https://PROJECT_NAME--USERNAME.repl.co`. Replace the `PROJECT_NAME` in the URL with your repl's name (can be located at the near top left of the page). Replace the `USERNAME` in the URL with your repl.it username (chosen when you signed up).

On the right, under "Select Alert Contacts To Notify", you can optionally choose a way for UptimeRobot to notify you if the bot goes offline. Then, click "Create Monitor".

## 🎉 Congratulations! Fantom Blox has been setup!
Congratulations! You just set up an instance of Fantom Blox for yourself. Now, go test it out! If you encounter any issues, please do not hesitate to join our support server and ask for support. We will be happy to help you resolve the issue.  
Support Server: https://discord.gg/YAMhsdW7mr

## 🎮 Optional: Change your bot's activity.
You can change your bot's activity by editing the `bot-status.json` file. First replace the `false` to `true` on the second line to enable the activity feature under the `activity` option. Then you can replace the `PLAYING` on the third line under the `activitytype` option to either `PLAYING`, `STREAMING`, `LISTENING`, or `WATCHING`. Then change the `Roblox` on the fourth line under the `activitytext` option to the activity text (playing ...). Finally, (only if you set `activitytype` to `STREAMING`) change the `https://twitch.tv/roblox` on the fifth line under the `activityurl` option to the URL of the Twitch stream.

## 🔨 Discord API TOS
Please note that Discord has a TOS for its API: [https://discord.com/developers/docs/legal](https://discord.com/developers/docs/legal)

This TOS is being updated August 15th, 2020 and will require all bots to have a privacy policy (even if it just says you don't collect personal information and has a way to contact you with any privacy concerns). Fantom Blox does not have this built in so you will need to add this yourself. 

More info can be found on the [Discord Developers](https://discord.gg/discord-developers) server in [this](https://discord.com/channels/613425648685547541/697489244649816084/728031320625905794) message.

## 📚 Thanks for reading!
If you need any help with Fantom Blox, feel free to join my Discord server.   
Discord: [https://discord.gg/YAMhsdW7mr](https://discord.gg/YAMhsdW7mr)   
If you need any help, there are a ton of helpful people on my Discord that can help you out.
