# Cross platform

## Perfect

### VLC Media player

Fully compatible with the video files, install and set it as the default media player (done by default if installed on Windows)

## Has issues

### Any video player based on Mplayer or MPV

Videos play fine, no subtitles

### SMPlayer (Windows & Linux)

Videos play fine, no subtitles

### MPV

I'm not sure if command line programs can be set to open by default
Videos play fine, no subtitles

## Not compatible

### Xine

Reports that the file cannot be located while showing the .ts URL

# Windows only

## Perfect

## Has issues

## Not compatible

### Windows Media Player (WMP)

This cannot load the videos at all and does not recognize the file format

# OSX

## Perfect

## Has issues

## Not compatible

# Linux

## Perfect

## Has issues

### GNOME Videos (AKA totem)

Can load the videos, however it requires the installation of the codec to play, the following commands on Ubuntu 18.04 will install the codec

`sudo apt install libdvdnav4 libdvdread4 gstreamer1.0-plugins-bad gstreamer1.0-plugins-ugly libdvd-pkg`

`sudo apt install ubuntu-restricted-extras`

This installs non-free codecs

This program is not compatible with subtitles

### Kylin Videos

Videos play fine, no subtitles

## Not compatible