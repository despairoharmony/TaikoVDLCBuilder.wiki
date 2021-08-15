## What do you need:
* A Decrypted DLC dump from Taiko no Tatsujin V Version (to decrypt a DLC, see [this](https://github.com/TheRadziu/NoNpDRM-modding/wiki#obtaining-decrypted-game-assets-from-nonpdrm-rips-through-vitashell-decryption-on-console))
* If you are going to import songs from other Taiko games: You need to have the decrypted games files first.
* If you are going to add a custom song from a TJA: You may need a TJA -> Fumen converter (download [here](https://cdn.discordapp.com/attachments/859878630422609972/859953592463130694/converter.zip), join the [discord](https://discord.gg/HFm37aA5zr) for more info | or use [Okku](https://www.teampapafox.org/projects/okku3ds.html))
* Fumen endianess converter (needs python, available [here](https://pastebin.com/bNBQdeii))
* vgmstream (available [here](https://github.com/vgmstream/vgmstream))

In this tutorial, we are going to convert the song "Kaikai Kitan", avaible on Switch Drum'n'fun.

## Creating the folders to work

After extracting the DLC Builder, you need to create some folders, first make a "Data" folder.

![Step 1-1](https://github.com/despairoharmony/TaikoVDLCBuilder/blob/main/TaikoVDLCBuilder/Resource/step1-1.png)

Then inside this "Data" folder create a "Songs" folder

![Step 1-2](https://github.com/despairoharmony/TaikoVDLCBuilder/blob/main/TaikoVDLCBuilder/Resource/step1-2.png)

Here in "Songs" folder we are going to paste our DLC Template that we got, just a reminder: if you song has Ura dificulty, get a DLC with Ura dificulty, the same goes with custaom dancers (like Miku)

![Step 1-3](https://github.com/despairoharmony/TaikoVDLCBuilder/blob/main/TaikoVDLCBuilder/Resource/step1-3.png)

Now we rename it, usually I use the song name as the name of the folder, but it's up to you

![Step 1-4](https://github.com/despairoharmony/TaikoVDLCBuilder/blob/main/TaikoVDLCBuilder/Resource/step1-4.png)

## Grabbing the files needed

Now we are getting the files needed to make our DLC, but first we need to know what is the songID of the song we are converting, it usually contais 6 or less characters, in this case the songID we are looking for is "evekai". If you are making a song from TJA conversion, then it's up to you decide the songID.

### Fumen
In most games we can find the fumen (chart) files inside the "fumen" folder, followed by a folder with the songID name

![Step 1-5](https://github.com/despairoharmony/TaikoVDLCBuilder/blob/main/TaikoVDLCBuilder/Resource/step1-5.png)

We are going to see the fumen files

![Step 1-6](https://github.com/despairoharmony/TaikoVDLCBuilder/blob/main/TaikoVDLCBuilder/Resource/step1-6.png)

Now we select only "solo" fumens, which are the ones without _1 and _2 on their names

![Step 1-7](https://github.com/despairoharmony/TaikoVDLCBuilder/blob/main/TaikoVDLCBuilder/Resource/step1-7.png)

Copy them to some location, we are going to work more with these files on the next steps.

If you are getting your fumen files from Wii U games, or from the 3rd Generation Arcade (Namco 357), you may need to convert their endianess, because V Version only supports Little Endianess fumen. So we are going to use a python script to convert their endianess to the right one:

> py taiko_endianess_script.py bl [input].bin [output].bin

Also if you are curious how dificulties is sorted, here are some definitions:

|File Name|Difficulty|
|---|---|
|[songid]_e.bin|Easy / Kantan|
|[songid]_n.bin|Normal / Futsuu|
|[songid]_h.bin|Hard / Muzukashii|
|[songid]_m.bin|Extreme / Oni|
|[songid]\_x.bin or ex\_[songid]_m.bin|Extreme Ura / Ura Oni|

If your song has Ura difficulty and has this name template: "[songid]\_x.bin", you must rename with this template: "ex\_[songid]_m.bin"

### Audio file
In most games, audio sources are located under "sound" folder, and they inside a .nus3bank container (or .nub in Wii and 3rd Gen Arcade cases, and .naac in 3ds cases)

![Step 1-8](https://github.com/despairoharmony/TaikoVDLCBuilder/blob/main/TaikoVDLCBuilder/Resource/step1-8.png)

We are going to copy the file from the song we want

![Step 1-9](https://github.com/despairoharmony/TaikoVDLCBuilder/blob/main/TaikoVDLCBuilder/Resource/step1-9.png)

And paste it into vgmstream folder, then to extract the raw file by just running this command (or drag and drop into vgmstream executable):

> vgmstream.exe SONG_[songid].nus3bank

In most encodings you are fine to go with the .wav file provided, but there are some exeptions that need some editing:

If you get the sound from PS4 or Nijiro, then it's a BNSF sound format and have a 20ms positive delay

If you get the sound from 3DS, then it's a AAC sound format and have a 30ms negative delay

Also if you are curoius about the songs encodings by each game, here it's a table:

|Source|Format|Sample Rate|Bitrate|Delay|
|---|---|---|---|---|
|Wii U|IDSP|44,1khz|403kbps||
|PS4 / Namco BNA1|BNSF|48khz|256kbps|+20ms|
|Namco 357|AT3|44,1khz|256kbps||
|PS Vita|AT9|48khz|192kbps||
|Switch (Drum'n'fun)|OPUS|48khz|166kbps||
|iOS|M4A|44,1khz|131kbps||
|Switch (Rhythmic Adventure)|OPUS|48khz|99kbps||
|3DS|AAC|32khz|96kbps|-30ms|