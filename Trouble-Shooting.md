# UniTAS menu isn't loading!
Make sure you press F1 to open the tool bar

If pressing F1 doesn't work, means UniTAS isn't loading

## Check the following

### Is BepInEx installed and loading?
Remove any plugins or patchers in the `BepInEx/plugins`, `BepInEx/patchers` folders, and also remove the log file in `BepInEx/LogOutput.log` and try running the game

---

If the game loads and you see `BepInEx/LogOutput.log` in the game folder, then BepInEx is working, which means UniTAS is probably the problem

---

If not, read their [installation guide](https://docs.bepinex.dev/articles/user_guide/installation/index.html) and follow the instructions there which will probably fix your problem

### Is UniTAS loading?
If you see `BepInEx/UniTAS.log` then that means UniTAS is at least trying to load

---

If you don't see `BepInEx/UniTAS.log` then its probably a problem with BepInEx, so check the previous section

---

In UniTAS.log, search for `[error]`, `[fatal]` and "The following assemblies have been loaded too early". If any of this is present, then its an actual problem with UniTAS so you should report it in the [issues](https://github.com/Eddio0141/UniTAS/issues/new/choose)

---

If no errors seem to be present, then its probably UniTAS loading too early. In this case you should modify the config `BepInEx/config/BepInEx.cfg` and modify `[Preloader.Entrypoint]` to be targetting some different method. If you don't know what to change it to, [this BepInEx guide](https://docs.bepinex.dev/articles/user_guide/troubleshooting.html#unity-2017-and-newer) should help you target the correct method

# On wine, can't see any text!
Should be able to be fixed by installing `corefonts` with winetricks

If you're on a default wine prefix, you can run `winetricks corefonts` to install it