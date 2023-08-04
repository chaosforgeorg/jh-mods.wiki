0. make sure the game recognizes your steam name (should print your steam name in the log file)
1. in the directory containing the "jh" executable, put [this file](https://cdn.discordapp.com/attachments/976129643902029914/1136029629531037729/steam_appid.txt). It is named "steam_appid.txt" and contains "811320"
2. create a directory for your mod under "mods" in the directory your saves/score/playerdata is stored (i.e. mods/my_awesome_mod)
3. create at least an empty main.lua in that directory
4. if you want to upload a thumbnail, create a png file (pref 512x512) in the mods/ folder with the same name (my_awesome_mod.png) - NOT in the my_awesom_mod folder!
5. run "jh --publish my_awesome_mod" from the command line
6. on steam you should have your mod created in your workshop, without a name, desc or image - fix that now or later
7. make it public from the steam page

Once the mod is public, you may subscribe to it. The game will always prioritize running from the local copy instead of the steam workshop downloaded one. If you want to test if the downloaded one behaves properly you can temporarily remove the "local" one.

Anytime you want to update the mod, run "jh --publish my_awesome_mod" again.

NOTICE: as for now there is an unsolved problem with assigning workshop_id, reported currently on Linux. If the workshop_id is falsely assigned, after a failed publish you can go and manually edit (or create) a file called meta.lua in the folder and input the proper workshop_id.