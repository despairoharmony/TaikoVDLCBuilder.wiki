# Getting a DLC Template and files needed

## Requisites
* A Decrypted DLC dump from Taiko no Tatsujin V Version (to decrypt a DLC, see [this](https://github.com/TheRadziu/NoNpDRM-modding/wiki#obtaining-decrypted-game-assets-from-nonpdrm-rips-through-vitashell-decryption-on-console))
* If you are going to import songs from other Taiko games: You need to have the decrypted games files first.
* If you are going to add a custom song from a TJA: You may need a TJA -> Fumen converter (download [here](https://cdn.discordapp.com/attachments/859878630422609972/859953592463130694/converter.zip), join the [discord](https://discord.gg/HFm37aA5zr) for more info)
* Fumen endianess converter (needs python, avabible [here](https://pastebin.com/bNBQdeii))
* vgmstream (avaible [here](https://github.com/vgmstream/vgmstream))

In this tutorial, we are going to convert the song "Kaikai Kitan", avaible on Switch Drum'n'fun.

## Creating the folders to work

After extracting the DLC Builder, you need to create some folders, first make a "Data" folder.



Then inside this "Data" folder create a "Songs" folder



Here in "Songs" folder we are going to paste our DLC Template that we got, just a reminder: if you song has Ura dificulty, get a DLC with Ura dificulty, the same goes with custaom dancers (like Miku)



Now we rename it, usually I use the song name as the name of the folder, but it's up to you



## Grabbing the files needed

Now we are getting the files needed to make our DLC, but first we need to know what is the songID of the song we are converting, it usually contais 6 or less characters, in this case the songID we are looking for is "evekai". If you are making a song from TJA conversion, then it's up to you decide the songID.

### Fumen
In most games we can find the fumen (chart) files inside the "fumen" folder, followed by a folder with the songID name

We are going to see the fumen files

Now we select only "solo" fumens, which are the ones without _1 and _2 on their names

Copy them to some location, we are going to work more with these files on the next steps.

If you are getting your fumen files from Wii U games, or from the 3rd Generation Arcade (Namco 357), you may need to convert their endianess, because V Version only supports Little Endianess fumen. So we are going to use a python script to convert their endianess to the right one:

> py taiko_endianess_script.py bl [input].bin [output].bin

Also if you are curious how dificulties is sorted, here are some definitions:
* [songid]_e.bin - Easy/Kantan difficulty
* [songid]_n.bin - Normal/Futsuu difficulty
* [songid]_h.bin - Hard/Muzukashii difficulty
* [songid]_m.bin - Extreme/Oni difficulty
* [songid]\_x.bin or ex\_[songid]_m.bin - Extreme Ura/Ura Oni difficulty
### Audio file