## Electron Rebuild

If you see an error like:

```
[ELECTRON] Error occurred in handler for 'getAllEntries': Error: The module '/Stage-Whisper/electron/node_modules/better-sqlite3/build/Release/better_sqlite3.node'
[ELECTRON] was compiled against a different Node.js version using
[ELECTRON] NODE_MODULE_VERSION 108. This version of Node.js requires
[ELECTRON] NODE_MODULE_VERSION 101. Please try re-compiling or re-installing
[ELECTRON] the module (for instance, using `npm rebuild` or `npm install`).
```

Run:

```sh
yarn electron-rebuild
```