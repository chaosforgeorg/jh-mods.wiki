0. make sure the game recognizes your steam name (should print your steam name in the log file)
1. create a directory for your mod under "mods" in the directory your saves/score/playerdata is stored (i.e. mods/my_awesome_mod)
2. create at least an empty main.lua in that directory
3. run "jh --publish=my_awesome_mod" from the command line
4. on steam you should have your mod created in your workshop, without a name, desc or image - fix that now or later
5. upload your mod running "jh --publish=my_awesome_mod" when you're ready
6. make it public from the steam page

Once the mod is public, you may subscribe to it. The game will always prioritize running from the local copy instead of the steam workshop downloaded one. If you want to test if the downloaded one behaves properly you can temporarily remove the "local" one.
