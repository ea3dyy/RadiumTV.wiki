Welcome to the RadiumTV wiki!

This project is born from the passion I have always had for old radios and the possibility of incorporating contemporary elements that can make the style of the time coexist with the advances that we now enjoy.

Imagine a vintage radio cabinet with a touch screen that allows us to listen to stations from around the world on the Internet.
 
Up to here nothing is new, but we can also add TV trough internet and why not a new challeng  adding an SDR receiver to be able to tune in to any broadcasting frequency, HAM, air bands, etc.

![](https://github.com/ea3dyy/RadiumTV/blob/main/caratula.jpg)
[Wach video clic here](https://youtu.be/B39s45QAH24)

So here we are:

Our project will be based on a 4GB Raspberry py B and a program developed in python that uses the possibilities of the interface that makes the TKinter library possible. Then we will incorporate an RTL-SDR to access the desired frequencies and we will assemble all in an old style wooden furniture.

Of course, the end of is part of everyone's imagination and creativity, but in this article we will only refer to the part, leaving the final finish for a close one.

### MPD i MPC
The Raspberry Pi will initially behaves like a player of local mp3 audio files or from the internet using the MPD daemon.

**MPD (music player daemon)** acts as an audio streaming source server that will send the transmissions to the sound amplifier. On the other hand, **MPC (music player command)** will be the interface from which we will send the commands that manage play, stop, playlists, etc. Acting on your own local mp3 files or on your own internet URLs.

![](https://github.com/ea3dyy/RadiumTV/blob/main/mpcmpd.jpg)
So let's start by installing the two daemons and also the Alsa Mixer sound control utility, but first let's take a look at the Music Player Daemon manual to learn more about its possibilities.

[https://www.musicpd.org/](https://www.musicpd.org/)

[https://linux.die.net/man/1/mpc](https://linux.die.net/man/1/mpc)

So let’s open a terminal window and continue with the following commands:

`sudo apt-get install –y mpd mpc alsa utils`

Once installed we will configure the server from its conf file.

`sudo nano /etc/mpd.conf`

![](https://github.com/ea3dyy/RadiumTV/blob/main/conf1.JPG)

By default, these directories mark us to locate the audio files, but in our case we will only play streaming from the internet and the playlist will be linked from our Python program.. So we'll leave it liket that, removing the # symbol from the beginning of these two lines:

> `music_directory		“/var/lib/mpd/music”` | |  
> `playlist_directory		“/var/lib/mpd/playlists”`

We pay special attention to the configuration of the output device through the ALSA program that will have to act on the external sound card that we will connect to one of the USB ports

![](https://github.com/ea3dyy/RadiumTV/blob/main/soundcard.jpg)

![](https://github.com/ea3dyy/RadiumTV/blob/main/alsa.JPG)

You can download this file and modify it according to your purpose.

[mpd.conf](https://drive.google.com/file/d/1yt5OiRTCJlKwRoFDD6RQ5362Fz5jkySf/view?usp=sharing)

## List of orders that we can use from MPC

> _mpc clear ->Clean list_

> _mpc playlist -> Show the list_

> _mpc add http://mp3.webpage.com:80  -> d dan URL tho the list_

> _mpc play -> Play_ 

> _mpc stop -> Stop playing_

> _mpc save Chillout -> Save a created list_

_mpc load News -> Upload a new list_

## Software description
The software is quite simple. It features a first screen with a group of buttons that play the 10 favorite stations. Below are the international stations grouped by countries that we will select from the buttons on the right.

The names of each broadcast station are written in [broadcast.txt](https://github.com/ea3dyy/RadiumTV/blob/main/broadcast.txt) and its URLs are generatet through `an mpc command:`
> _mpc add http://mp3.webpage.com:80

Let’s show the most basic sections of the program:

1.- Let's start by importing the necessary libràries

> _# -*- coding:utf-8 -*-_

> _import Tkinter			# Per crear la finestra gràfica_

> _from Tkinter import Canvas_

> _from Tkinter import *_

> _from io import open		# obre un fitxer de text on es troba la llista de reproducció_

> _import sys_

> _import subprocess	# permet executar programes o instruccions externes a python_

> _import unicodedata		# codi de caràcters emprats en les etiquetes i comentaris_

> _import time			# importa data i hora per al rellotge_

> _import datetime			_

> _from datetime import date_

> _import webbrowser		# obre navegador per mostrar una URL_

2.- We define initial and global variables

We place inside the variable ‘variable_linies’ the content of the file “broadcast.txt” that contains the playlist from which it will select lines sequentially with the counter “n”:

`arxiu_text=open("broadcast.txt","r")`

3.- Functions with the commands that execute each button to play the selected broadcasting station.

> `def mem01():`

>     `subprocess.call("mpc stop", shell=True)   	# Stop playing actual .Atura la reproducció anterior`
>     `subprocess.call("mpc play 1", shell=True)  	# Play URL in the position  1 in the list`


4.- Buttons positioning in the window and function command that executes

> `memoria1=Tkinter.Button(finestra, text="Mem 1", font=("Verdana",15), width=8, height=2, bg="#999900", fg="#FFFFFF", command = mem01).place(x=10,y=65)`

5.- TV stations.
Each TKinter button opens the Chromium browser at the URL set to the corresponding variable.

> `def mem01():`

>            `tv1='https://www.rtve.es/play/videos/directo/la-1/'
>            `webbrowser.open(tv1,0,False)`

6.- Run the **OppenWebSDR** program located on another Raspberry and play the user interface in a Chromium window






