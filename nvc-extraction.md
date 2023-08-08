1. make sure jh executable and the nvc file are in the same directory.
2. run "jh --extract FILENAME.nvc" where filename will be **core.nvc** for the lua files that define the game and **assets.nvc** for the sound, textures and models

WARNING : at the moment it's better to copy jh.exe and the two nvc files outside of the game folder and extract them somewhere else

cpiod: You can for example create a new directory "extract" in that base directory, go in it and then run `../jh --extract ../core.nvc`