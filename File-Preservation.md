## NFy.js's installer

NFy.js has an installer that will remove and override all the files in the C:\users\you\appdata\roaming\NFY (Or nfyjs) directory.
When upgrading, make sure you back up all your songs before updating.

## NFy Mono's installer

NFy Mono's installer overrides the given executables.

- `njmono.exe`
- `njmono.pck`
- `.vsign`
- `NFy Mono (Shortcut)`
- `discord_game_sdk.(dll|so|dylib)`
- `discord-game-sdk-godot.(dll|so|dylib)`

Which means it will NOT remove your songs, if you put them in there once, you will be able to listen to them over many different versions