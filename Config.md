esmBot uses environment variables for configuration. To make managing them easier, a `.env` file is included with the bot and can be used to load the variables on bot startup.

Here's an overview of the environment variables required to run the bot:
- `NODE_ENV`: Used for tuning the bot to different environments. If you don't know what to set it to, leave it as is.
- `TOKEN`: Your bot's token. You can find this at https://discord.com/developers/applications under your application's Bot tab.
- `DB_DRIVER`: The database driver you want to use. By default the `mongo` and `postgres` drivers are available, but this can be expanded by putting proper DB driver scripts into `utils/database/`.
- `DB`: The database connection string.
- `OWNER`: Your Discord user ID. This is used for granting yourself access to certain management commands.
- `PREFIX`: The bot's default command prefix. Note that servers can set their own individual prefixes via the `prefix` command.

Here's an overview of the variables that are not necessarily required for the bot to run, but can greatly enhance its functionality:
- `CAT`: An API token from [The Cat API](https://thecatapi.com/). Used for the `cat` command.
- `MASHAPE`: An API token from [RapidAPI](https://rapidapi.com/hargrimm/api/wikihow). Used for the `wikihow` command.
- `GOOGLE`: An API token from Google's [developer console](https://console.developers.google.com/). Used for the `youtube` command.
- `DBL`: An API token from [Top.gg](https://top.gg/). Unnecessary for most users since Top.gg tends to ban forks of bots like esmBot from their list.
- `TENOR`: An API token from [Tenor](https://tenor.com/gifapi). This is not required for using GIFs from Tenor; however, it can greatly reduce resource usage from converting said GIFs.
- `CHROME`: A Chromium devtools protocol IP. Used for the `screenshot` command.
- `OUTPUT`: A directory to output the help documentation in Markdown format to. It's recommended to set this to a directory being served by a web server.
- `TEMPDIR`: A directory that will store generated images larger than 8MB. It's recommended to set this to a directory being served by a web server.
- `TMP_DOMAIN`: The root domain/directory that the images larger than 8MB are stored at. Example: `https://projectlounge.pw/tmp`
- `PMTWO`: Set this to true if you are using [PM2](https://pm2.keymetrics.io/) as a process manager with the bot to enable some helper utilities.
- `API`: Set this to true if you plan on using the image API. Images will be requested from the URLs specified in the `image` block of `servers.json`.
- `TWITTER`: Set this to true if you plan on using the included Twitter bot. Tweets are sourced and generated from the included `tweets.json` file.
- `HANDLE`: The username for the Twitter account that the bot is running on.
- `TWITTER_KEY`, `CONSUMER_SECRET`, `ACCESS_TOKEN`, and `ACCESS_SECRET`: The credentials for the Twitter bot. You can get these by creating a new app at https://developer.twitter.com/en/portal/projects-and-apps.