# In-Game Commands

NickPaints provides a suite of client-side commands to give you local control over how you see other players' paints. All commands start with `/nickpaints`.

| Command | Description |
| :--- | :--- |
| `/nickpaints clear-cache` | Clears the local cache of all downloaded paints. This forces the mod to re-fetch paints from the cloud for all players. Useful for debugging. |
| `/nickpaints toggle global [true/false]` | Globally enables or disables the rendering of **all** custom paints. If you provide no argument (`true`/`false`), it will toggle the current state. |
| `/nickpaints toggle player <username> [true/false]` | Disables or enables paint rendering for a **specific player**. This command supports tab-completion for online players and players you have already disabled. |
| `/nickpaints toggle list` | Displays the current global rendering status and lists all players (with their UUIDs) for whom you have disabled paints. |

**Note:** These settings are stored locally on your computer and persist between game sessions. They only affect what **you** see.