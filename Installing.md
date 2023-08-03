## Installing

**So, this is what you will need:**
* A BDS **(Bedrock Dedicated Server)**
* A site to host the bot (yeah 2 separate entities: the addon and the bot)
* Deno

### IMPORTANT
Download the file here: https://github.com/carlop3333/DiscordBDS/releases/tag/0.2.0

## Instructions

1. Go to Discord's [Developer Portal](https://discord.com/developers/applications) and create a `New Application` (put a cool name or whatever you want) 
<img src="https://i.imgur.com/CpRStnl.png" width="500"/>

2. Then go to the `Bot` tab, create a new Bot, get your token and paste it in a temporal notepad (seriously, you will need it later), and uncheck the `Public Bot` setting 
<img src="https://i.imgur.com/jkGCsfd.png" width="900"/>

   Enable the `Presence Intent` and `Message Content Intent` (If you run into issues (0.001% probability) enable `Server Members Intent`) 
<img src="https://i.imgur.com/Vyp0xfh.png" width="900"/>

3. Now that you have your token (somewhere, don't share it), go again to the `General Information` tab, copy the `Application ID` and paste it into https://scarsz.me/authorize
<img src="https://i.imgur.com/EUa7bTO.png" width="900"/>

4. Once you have pasted the `AppID`, select the server you want the bot on, and click on `Authorize`
<img src="https://i.imgur.com/DLgrvAx.png" width="600"/>

5. Go to your Discord settings > `Advanced` > `Enable Developer Mode`
<img src="https://i.imgur.com/iCpW3e2.png" width="600"/>

6. Now click on `Copy Server ID` and paste it on a notepad, do the same with the channel you want the bot read/write (Appears as `Copy Channel ID`)
<img src="https://i.imgur.com/BIQiLHY.png" width="200"/>

7. Unzip the file, you will get two files: The bot and the addon (both in folders for various reasons). Go to `DiscordBDS Bot` > `config.json`, and paste all the keys in order:
<img src="https://i.imgur.com/0l3HNfD.png" width="450"/>

- The config file explained in short:
  - `token` => Your bot token
  - From `clientID` to `chatID` => All the id's you've copied through this tutorial (in order being step `3` and `6`)
  - `Server port` (Default: 5056) => Basicaly the server port the addon will connect with
  - `useRedmean` (Default: false) => A more accurate (and "resource eater") color conversion algorithm, used for role color conversion to Minecraft.
  - `geyserEmbed` (Default: false) => Enables the skinhead pic, it uses GeyserAPI to get the skin head, it has a known issue *(Updating the skin head requires **joining a geyser server**)*, so its disabled by default
  - `serverType` (UNUSED!!) => Changes between server-net (POST requests) and WebSocket
  - `version` => Don't touch it please...
 

8. You now have 2 ways:
   - If you are executing the bot (and the server) locally, you can use the **"localhost:port"** tag as a address (example: `localhost:5056`)
   - Or if you're using a host like `bot-hosting.net` change the server like this (`de2.bot-hosting.net:56032`)
   - The files are on `DiscordBDS BehaviorPack` > `scripts` > `config.js`
<img src="https://i.imgur.com/O9hwVez.png" width="450"/>

9. Now go to the folder of the bot in your terminal (`denobot/bot`) and run `main.ts` (be sure of setting the options).
10. Enjoy!



