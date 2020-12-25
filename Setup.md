Here are some instructions to get esmBot up and running from source. This guide assumes that you are using some sort of Linux distribution, such as Debian, Arch, or Alpine.

**WINDOWS IS NOT AN OFFICIALLY SUPPORTED PLATFORM! IF YOU WANT TO RUN THE BOT ON WINDOWS, [USE WINDOWS SUBSYSTEM FOR LINUX](https://docs.microsoft.com/en-us/windows/wsl/install-win10)!**

Alpine Linux is recommended due to its usage of [musl libc](https://musl.libc.org/), which seems to eliminate a memory bug related to Magick++ and memory allocation found on [glibc](https://www.gnu.org/software/libc/)-based distributions.

If you have any questions regarding setup, feel free to ask in the #self-hosting channel on the [esmBot Support server](https://projectlounge.pw/support).

## Docker
You can run the bot as well as its dependencies as a series of Docker containers. To start, install Docker on your system via the instructions here: https://docs.docker.com/engine/install/#server

Once you've installed Docker, you should clone the esmBot repo:
```sh
cd ~
git clone https://github.com/esmBot/esmBot
cd esmBot
```
Modify the `.env` file as described in step 5 of the manual setup. Make sure to change the `DB` option to this, however:
```
DB=mongodb://mongo:27017/esmBot
```
You should then modify the `servers.json` file to change the IP addresses of the servers to match the Docker containers. Example:
```json
{
  "lava": [
    { "id": "1", "host": "lavalink", "port": 2333, "password": "youshallnotpass" }
  ],
  "image": [
    "api"
  ]
}
```
Finally, start the bot by running `docker-compose up -d`.

## Manual Setup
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

esmBot supports two database systems: MongoDB and PostgreSQL. MongoDB is easier to set up, while PostgreSQL is better for larger environments.

### MongoDB
#### Alpine
```sh
sudo apk add mongodb
```
#### Debian/Ubuntu
As is the case with Node.js, MongoDB seems to be very old in the Debian repos. Follow the guide [https://docs.mongodb.com/manual/administration/install-on-linux](here) to add the MongoDB repos and come back here once you're finished.
```sh
sudo apt-get install mongodb-org
```

#### Arch/Manjaro
```sh
sudo pacman -S mongodb
```

### PostgreSQL
See [PostgreSQL](https://github.com/esmBot/esmBot/wiki/PostgreSQL).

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