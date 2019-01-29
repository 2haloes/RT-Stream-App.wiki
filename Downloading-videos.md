I don't really approve of downloading videos (Moreso FIRST videos) but I'm not the police (however if the copyright police do show up then this page is gone)

I would like to point out that this program does not support downloading videos, the methods shown here require that you know the location of the RT Stream App. 

[VIDEOLINK] will refer to [Program location]/RT-Stream-App_[OS]/RT-Stream-App_[OS]/Videolink.m3u8 This file is created when a video is played so the video you would like to download will need to be opened before doing this

These are ordered by ease of use (Easiest to hardest)

## VLC Record

* Ensure that you have VLC installed and set as the default video player before starting

* When VLC is open (Doesn't matter if a video is playing or not), click from the top bar "View -> Advanced Controls" this will add 4 new buttons to the controls

* Open the video though the program or other means, from the new controls click the record button (The big red circle). This will record from when you click the button until you click it again, things like pausing are not recorded

* The video will be found in the default video folder and is likely playable on almost any device

## FFmpeg

* The commands given will assume that FFmpeg is installed (On Windows, use this guide: http://blog.gregzaal.com/how-to-install-ffmpeg-on-windows/ Linux and OSX install as normal)

* Ensure that the video you would like to download was the last played video from the program

* Enter the following command in the command line or terminal, substituting anything contained between [] with the correct locations:

* `ffmpeg -protocol_whitelist file,tcp,tls,http,https -i "[VIDEOLINK]" "[Place to save the video and name]"`

* If you would like to directly save the video then this command will be a lot faster (It doesn't reencode the video and my browser typing this out is using more CPU resources)

* `ffmpeg -protocol_whitelist file,tcp,tls,http,https -i "[VIDEOLINK]" -c copy "[Place to save the video and name]"`

* It may take while depending on a few factors but when it's completed, it result in a downloaded video