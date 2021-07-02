Here are some instructions to get esmBot up and running from source. This guide assumes that you are using some sort of Linux distribution, such as Debian, Arch, or Alpine.

**WINDOWS IS NOT AN OFFICIALLY SUPPORTED PLATFORM! IF YOU WANT TO RUN THE BOT ON WINDOWS, [USE WINDOWS SUBSYSTEM FOR LINUX](https://docs.microsoft.com/en-us/windows/wsl/install-win10)!**

~~Alpine Linux is recommended due to its usage of [musl libc](https://musl.libc.org/), which seems to eliminate a bug related to Magick++ and memory allocation found on [glibc](https://www.gnu.org/software/libc/)-based distributions.~~ **New findings have revealed that this issue also occurs on musl. Please use a glibc-based distribution like Debian instead. See [#116](https://github.com/esmBot/esmBot/issues/116).**

If you have any questions regarding setup, feel free to ask in the #self-hosting channel on the [esmBot Support server](https://projectlounge.pw/support).

## Docker
Moved to [Docker](https://github.com/esmBot/esmBot/wiki/Docker).

## Manual Setup
esmBot requires Node.js v15 or above.

**1. Install the required native dependencies.**
#### Alpine
```sh
sudo apk add git msttcorefonts-installer python3 alpine-sdk ffmpeg zlib-dev libpng-dev libjpeg-turbo-dev freetype-dev fontconfig-dev libtool libwebp-dev pango-dev freetype fontconfig
```
Due to the version of ImageMagick in the Alpine repos not containing some needed libraries, you will need to build it from source using the instructions [here](https://imagemagick.org/script/install-source.php).

#### Debian/Ubuntu
The versions of Node.js available in most Debian-based distros tend to be very old, so you will most likely need to add the Nodesource repo using the instructions [here](https://github.com/nodesource/distributions#installation-instructions). After you've done that, run the command below:
```sh
sudo apt-get install git build-essential ffmpeg nodejs ttf-mscorefonts-installer libjpeg-dev libwebp-dev libpango1.0 libpango1.0-dev
```
You will also need to build ImageMagick from source using the instructions [here](https://imagemagick.org/script/install-source.php).

#### Arch/Manjaro
```sh
sudo pacman -S git pango ffmpeg nodejs npm imagemagick
```
You might also need to install [`ttf-ms-fonts`](https://aur.archlinux.org/packages/ttf-ms-fonts/) from the AUR.

***

**2. Set up the database.**

esmBot officially supports two database systems: SQLite and PostgreSQL. While SQLite is smaller and requires no initial setup, PostgreSQL has better performance (especially in large environments).

If you would like to use the PostgreSQL database, view the setup instructions [here](https://github.com/esmBot/esmBot/wiki/PostgreSQL) and come back here when you're finished.

***

**3. Clone the repo and install the required Node modules.**
```sh
cd ~
git clone https://github.com/esmBot/esmBot
cd esmBot
npm install
```

***

**4. (Optional) Set up Lavalink.**

Lavalink is the audio server used by esmBot for soundboard commands and music playback. If you do not plan on using these features, you can safely skip this step.
#### Docker
You can use the included script with esmBot to run Lavalink inside a Docker container.
```sh
npm run docker:run-lava
```
#### Manual
Lavalink requires a Java virtual machine to run. You can follow the guide [here](https://adoptopenjdk.net/installation.html#linux-pkg) to install a prebuilt version of OpenJDK.

Initial setup is like this:
```sh
cd ~
mkdir Lavalink
cd Lavalink
wget https://github.com/Cog-Creators/Lavalink-Jars/releases/latest/download/Lavalink.jar
cp ~/esmBot/application.yml .
ln -s ~/esmBot/assets assets
```
To run Lavalink, you can use this command:
```sh
java -jar Lavalink.jar
```

***

**5. Configure the bot.**

Configuration is done via environment variables which can be specified through a `.env` file. Make sure you copy/rename `.env.example`, however:
```sh
cp .env.example .env
```
An overview of each of the variables in the `.env` file can be found [here](https://github.com/esmBot/esmBot/wiki/Config).

***

**6. Run the bot.**

Once everything else is set up, you can start the bot like so:
```sh
npm start
```
If the bot starts successfully, you're done!

***

If you have any questions regarding setup, feel free to ask in the #self-hosting channel on the [esmBot Support server](https://projectlounge.pw/support).