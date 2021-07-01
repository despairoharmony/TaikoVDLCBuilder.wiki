## What do you need:

* taikotools (available [here](https://github.com/mariodon/taikotools) / [pre-compiled fork](https://github.com/despairoharmony/taikotools/releases/tag/1.0))
* Your favorite image editor
* Hex editor (suggestion: [HxD](https://mh-nexus.de/en/hxd/))

## Locating the title textures

Going back to the "_data" folder, we will open "system" folder

![Step 4-1](https://github.com/despairoharmony/TaikoVDLCBuilder/blob/main/TaikoVDLCBuilder/Resource/step2-2.png)

Now we open "songtitle" folder:

![Step 4-2](https://github.com/despairoharmony/TaikoVDLCBuilder/blob/main/TaikoVDLCBuilder/Resource/step4-1.png)

There we'll find the textures (.txp) and the animations (.anm) of the song

![Step 4-3](https://github.com/despairoharmony/TaikoVDLCBuilder/blob/main/TaikoVDLCBuilder/Resource/step4-2.png)

## Exporting and Importing with taikotools

Place taikotools somewhere in your PC, then copy the textures (.txp) files to the same folder.

Now run the following command to extract each texture (or drag and drop them):

> psvita-txptool.exe [texture].txp

The program will generate a folder for each texture extracted, with a .png image inside of it. Now you edit the way you want, i suggest using [this font](https://drive.google.com/file/d/1Au8BzkPLCIunt-GypA4qvkUtpwGnKisp/view?usp=sharing).

After finishing your edits, head back to taikotools folder and run the following comand:

> psvita-txptool.exe c [texture-folder] [texture].txp

Now copy and paste back into "songtitle" folder
## Hex editing the animation files

![Step 4-3](https://github.com/despairoharmony/TaikoVDLCBuilder/blob/main/TaikoVDLCBuilder/Resource/step4-2.png)

Now back into "songtitle" folder, we must edit the animation (.anm) files, so open it with a hex editor.

![Step 4-4](https://github.com/despairoharmony/TaikoVDLCBuilder/blob/main/TaikoVDLCBuilder/Resource/step4-3.png)

Our objective here is to replace the highlighted part with our songID in every animation (.anm) file. Do it for the 3 files and save them, and you are all done here.