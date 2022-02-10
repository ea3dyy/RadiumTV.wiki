Welcome to the RadiumTV wiki!
This project is born from the passion I have always had for old radios and the possibility of incorporating contemporary elements that can make the style of the time coexist with the advances that we now enjoy.
Imagine a vintage radio cabinet with a touch screen that allows us to listen to stations from around the world on the Internet. 
Up to here nothing is new, but we can also add TV trough internet and why not a new challeng  adding an SDR receiver to be able to tune in to any broadcasting frequency, HAM, air bands, etc.

![](https://github.com/ea3dyy/RadiumTV/blob/main/caratula2.jpg)
![](https://github.com/ea3dyy/RadiumTV/blob/main/caratula.jpg)
[Wach video clic here](https://youtu.be/B39s45QAH24)

So here we are:
Our project will be based on a 4GB Raspberry py B and a program developed in python that uses the possibilities of the interface that makes the TKinter library possible. Then we will incorporate an RTL-SDR to access the desired frequencies and we will assemble all in an old style wooden furniture.
Of course, the end of is part of everyone's imagination and creativity, but in this article we will only refer to the part, leaving the final finish for a close one.
MPD i MPC
The Raspberry Pi will initially behave like a player of local mp3 audio files or from the internet using the MPD daemon.
MPD (music player daemon) acts as an audio or streaming source server that will send the transmissions to the sound amplifier. On the other hand, MPC (music player command) will be the interface from which we will send the commands that manage play, stop, playlists, etc. Acting on your own local mp3 files or on your own internet URLs.

