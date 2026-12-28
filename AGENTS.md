# tdarr-plugins

Custom Tdarr plugins and flow templates (JavaScript) used by the Tdarr server.

## Layout

| Path | Holds |
|---|---|
| `Plugins/Local/` | classic plugins, one file each |
| `Plugins/FlowPlugins/LocalFlowPlugins/` | flow plugins, one folder per version (`tools/discord/1.1.0/index.js`) |
| `Plugins/FlowPlugins/LocalFlowTemplates/` | flow templates; details in its `README.md` |

What each plugin does and how to install it: `README.md`.

## Rules

- There is no test suite. Check syntax with `node --check <file>`, then try the plugin in Tdarr on a copy of a media file, never on the only copy.
- Folder names and paths mirror Tdarr's own `Plugins/` tree: do not rename or move them.
- The server holds the running copies. A change here does nothing until it is copied there and Tdarr restarts, and an edit made there must be mirrored back here.
- Webhook URLs and API keys are plugin inputs or global variables in Tdarr, never values in a file.
- A new or changed plugin updates its entry in `README.md`.
