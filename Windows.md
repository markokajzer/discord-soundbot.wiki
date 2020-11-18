### Note

The installation on Windows is a little bit more involved compared to the other platforms. I myself encountered some errors on my test machine and could not continue. However, the described guide should work and bring the bot online on your Windows PC. 

If you have a machine that runs Linux, or macOS, or you have a Raspberry Pi lying around, I personally **highly recommend** using that instead.


### Guide

1. Download [Node.js](https://nodejs.org). Go to the website and click on the left button to download the "LTS" version which is recommended for most users.

    <img src="https://i.imgur.com/aa8EUTp.png" alt="Step 1" width="600">

2. Install Node.js from the Installer. **!!!** Make sure to choose the `Add to PATH` option. **!!!**

    <img src="https://i.imgur.com/Ss0fwF9.png" alt="Step 2" width="350">

3. Download the newest version of the Soundbot as a `.zip` from [here](https://github.com/markokajzer/discord-soundbot/releases/latest). Unpack the archive, for example onto your Desktop.

    <img src="https://i.imgur.com/zvdZkaJ.png" alt="Step 3" width="500">

4. Take a look at the `config.example.json` file inside the `config` folder. Copy it to `config.json`, change the configuration to your liking and enter your `Client ID` and `Token` as described [[ here | Setting-up-a-Discord-Application ]].

5. Since the bot is using voice functionality, you will need to install [FFmpeg](https://www.ffmpeg.org/). Follow [this link](https://github.com/ShareX/FFmpeg/releases/latest) and download the `win64` build.

    <img src="https://i.imgur.com/7oazjAM.png" alt="Step 5" width="500">

6. The downloaded archive will have a `bin` folder a single file in it. Copy that files **into the root of the soundbot folder** as depicted below.

    <img src="https://i.imgur.com/0TkdYuI.png" alt="Step 6" width="350">  
    <img src="https://i.imgur.com/NYvqBih.png" alt="Step 6" width="350">  
    <img src="https://i.imgur.com/TEXDq3g.png" alt="Step 6" width="350">  

7. Open the Command Prompt as an Administrator. From you Windows Start Menu, just type `cmd`, right click on the `Command Prompt` entry and select `Run as administrator`.

    <img src="https://i.imgur.com/eFh2ugl.png" alt="Step 7" width="300">

8. You should see a window that looks similar to the left picture below with the path `C:\WINDOWS\system32`. Install the `windows-build-tools` by typing in `npm install --global --production --vs2015 --add-python-to-path windows-build-tools` as shown in the screenshot.  
**!** This step will take some time. **!**  
In the end, it should look like the second picture below.

    <img src="https://i.imgur.com/EirnoVK.png" alt="Step 8" width="350"><img src="https://i.imgur.com/oYMO1xI.png" alt="Step 8" width="350">

9. Inside the command prompt, navigate to the folder where you unpacked the archive. This is done by using the `cd` command. In the screenshot below, the archive was unpacked on the desktop, so the correct command is `cd \Users\Marko\Desktop\discord-soundbot-{VERSION}`.

    <img src="https://i.imgur.com/9vIl3SL.png" alt="Step 9" width="500">

10. Install `yarn` with `npm install -g yarn`. Install the remaining dependencies by executing the command `yarn install`. You can ignore messages that some "peer dependencies" are missing, since they are optional.

    <img src="https://i.imgur.com/qUTnFko.png" alt="Step 10" width="500">

11. Finally, start the bot with `yarn start`. The bot should print a message similar to this.

```
Use the following URL to let the bot join your server!
https://discordapp.com/oauth2/authorize?client_id={YOUR_CLIENT_ID}&scope=bot
```

12. Follow the link and add the bot to your server.

13. Start adding sounds and have fun!
