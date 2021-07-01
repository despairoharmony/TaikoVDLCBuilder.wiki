## What do you need:
* An LZ11 compressor (you can use [wwPacker](https://gbatemp.net/download/wwpacker.36649/))

## Compressing the fumen files
PS: This step is not necessary for fumen extracted from 3DS games (and with Rhythmic Adventure too)

Now we are going to use the fumen files (.bin) that we got in Step 1. We need to compress all of them in order to make it work on V Version. Luckly LZ11 compression is compatible and it's easier to work with.

Install wwPakcer and place the fumen files in the folder where it was installed. Now run the folowing comand for each file:

> wwcxtool.exe /c1 [input].bin [output].bin

Now we have our fumen files compressed

## Placing them into the DLC folder

Back into the Data\Songs folder we are going to open the folder we created in Step 1

![Step 2-1](https://github.com/despairoharmony/TaikoVDLCBuilder/blob/main/TaikoVDLCBuilder/Resource/step2-1.png)

Then we will go into "_data" folder, and then into "fumen" folder

![Step 2-2](https://github.com/despairoharmony/TaikoVDLCBuilder/blob/main/TaikoVDLCBuilder/Resource/step2-2.png)

![Step 2-3](https://github.com/despairoharmony/TaikoVDLCBuilder/blob/main/TaikoVDLCBuilder/Resource/step2-3.png)

Now we will delete the folder present here (from our DLC template), and create a new one with the songID as the name.

![Step 2-4](https://github.com/despairoharmony/TaikoVDLCBuilder/blob/main/TaikoVDLCBuilder/Resource/step2-4.png)

Now we open this new songID folder and create a new folder called "solo"

![Step 2-5](https://github.com/despairoharmony/TaikoVDLCBuilder/blob/main/TaikoVDLCBuilder/Resource/step2-5.png)

Now inside "solo" folder we paste the compressed fumen (.bin)

![Step 2-6](https://github.com/despairoharmony/TaikoVDLCBuilder/blob/main/TaikoVDLCBuilder/Resource/step2-6.png)