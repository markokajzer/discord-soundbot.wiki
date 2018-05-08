0. Open the Terminal

1. Install [Homebrew](https://brew.sh)

```
/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```

2. Install [Node.js](https://nodejs.org) and [FFmpeg](https://www.ffmpeg.org)

```
brew update
brew install node ffmpeg
```

3. Clone the repository

```
cd ~
git clone https://github.com/markokajzer/discord-soundbot.git
```

4. Install the dependencies

```
cd discord-soundbot
npm install
```

_Note: You can ignore messages about missing `peer dependencies` missing as they are optional._

5. Copy the config

```
cp config/config.example.json config/config.json
```

6. Enter Client ID and Token into the config.json as described [here](https://github.com/markokajzer/discord-soundbot#configuration)

7. Start the bot.

```
npm start
```
