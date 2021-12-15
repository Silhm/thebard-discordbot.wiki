# Install and use on Windows

## Prerequisite :

- nvm-windows : https://github.com/coreybutler/nvm-windows
- icecast: https://icecast.org/
- butt : https://danielnoethen.de/butt/
- ffmpeg : https://ffmpeg.zeranoe.com/builds/
- VLC or MusicBee or any player able to redirect sound easily to any output interface.
- VoiceMeeter banana (optional): https://www.vb-audio.com/Voicemeeter/banana.htm

## Steps :
1. Install Node with nvm-windows
2. Install iceCast
3. Change icecast.xml configuration file:
* * admin (optional)
* * hostname (optional)
* * source-password (mandatory)
* * admin-passwond (mandatory)
* * port (optional)
4. Launch icecast server, should be able to access to http://<hostname>:<port> in a browser.
5. Install ffmpeg and put the installation directory into the PATH environment variable.
6. Install butt
7. Configure butt :
* * In main tab → server settings section → server : click on add. Put a name of your choice, type
should be set to “iceCast”, address to match the icecast host, port to match the icecast port,
password to match the “source-password” in the icecast config. Note the name in “IceCast
mountpoint”.
* * In Audio tab → In Main Audio Device section: Select an audio device from your computer
(you can create a fake one and manage any redirection with VoiceMeeter banana). In
Streaming section : set the codec to “OGG/VORBIS”.
8. Click white “play button” on butt, it should connect to iceCast.
9. Launch your music player and instruct it to output the sound on the same audio device set in butt
and play some music.
10. Change the “iceCastUrl” in base.json file of Bard bot to the url listed on the page
http://<hostname>:<port>/admin under the name “listenurl”. It’s formed of the host and port of the
iceCast server with the iceCast mountpoint (“stream” by default) in the butt configuration
(something like: http://<hostname>:<port>/stream).
11. Your Bard Bot should now be able to play music !


(Thanks to [@Aarhun](https://github.com/Aarhun))