Each of Xavier's core components require installation of third party dependencies.

# The Mouth - Installing Mimic TTS
Installation instructions pulled from https://github.com/MycroftAI/mimic1

# Step 1 - Installing Depencies for building Mimic
## On Linux
Commands will vary based on the built-in package manager in your distribution.
### Debian/Ubuntu
`$ sudo apt-get install gcc make pkg-config automake libtool libasound2-dev`
### Fedora
`$ sudo dnf install gcc make pkgconfig automake libtool alsa-lib-devel`
### Arch Linux
`$ sudo pacman -S --needed install gcc make pkg-config automake libtool alsa-lib`
## Mac OSx
* Install Brew
` $ /usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"`
* Install dependencies
` $ brew install pkg-config automake libtool portaudio pcre2`

# Step 2 - Build Mimic
### Clone GitHub repository
` $ git clone https://github.com/MycroftAI/mimic1.git`
### Navigate to mimic directory
` $ cd mimic1`
### Build and install any missing dependencies
` # ./dependencies.sh --prefix="/usr/local"`
### Generate mimic build scripts
` $ ./autogen.sh`
### Configure
` $ ./configure --prefix="/usr/local"`
### Build
` $ make`
### Confirm the build process ran properly
` $ make check`

# Step 3 - Test it out
` $ ./mimic -t TEXT`
### Example
` $ ./mimic -t "Hello there, my name is Xavier, how are you doing today?"`






