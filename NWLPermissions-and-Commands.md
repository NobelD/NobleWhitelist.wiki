## Permissions
- `noblewhitelist.admin`
  - The base permission to use commands.

- `noblewhitelist.admin.*`
  - Grants all the commands permissions.

- `noblewhitelist.admin.confirm`
  - Used to confirm an important command.

- `noblewhitelist.admin.add`
  - Allows you add players to the whitelist.

- `noblewhitelist.admin.remove`
  - Allows you remove players from the whitelist.

- `noblewhitelist.admin.toggle`
  - Allows you toggle the join status of the players.

- `noblewhitelist.admin.list`
  - Allows you to get a list of the players whitelisted.

- `noblewhitelist.admin.list.clear`
  - Allows you to clear the whitelist.

- `noblewhitelist.admin.status`
  - Allows you to get the plugin status.

- `noblewhitelist.admin.find`
  - Allows you to find the whitelist data from a player.

- `noblewhitelist.admin.reload`
  - Allows you to reload some of the plugin data.

- `noblewhitelist.bypass`
  - Allows players to join if the permission check is enabled, ignores level permission.

- `noblewhitelist.bypass.<number>`
  - Allows players to join if the permission check is enabled only if the configured permission level is the same or lower.


## Commands

**Base command:** /nwl

**Aliases:** noblewl, nwhitelist

> **The plugin now uses the [Cloud Framework](https://github.com/Incendo/cloud) for manage the commands.**

- `/nwl add online`
  - Adds all the players online who are not registered to the whitelist.

- `/nwl add uuid <uuid>`
  - Adds the **uuid** to the whitelist.
  - _If a player with that uuid is online then will be registered the name too._

- `/nwl add name <name>`
  - Adds the **name** to the whitelit.
  - _If a player with that name is online then will be registered the uuid too._

- `/nwl add full <name> <uuid> <discord>`
  - Adds a full player data to the whitelist.

- `/nwl remove online`
  - Removes all the players online from the whitelist.

- `/nwl remove uuid <uuid>`
  - Removes the name and uui of the whitelist using their **uuid**.

- `/nwl remove name <name>`
  - Removes the name and uuid of the whitelist using their **name**.

- `/nwl toggle name <name> <boolean>`
  - Toggles the player if can join or not while still is registered by their **name**.

- `/nwl toggle uuid <uuid> <boolean>`
  - Toggles the player if can join or not while still is registered by their **uuid**.

- `/nwl toggle discord <id> <boolean>`
  - Toggles the player if can join or not while still is registered by their **discord id**. 

- `/nwl find uuid <uuid>`
  - Finds an inform the data from a player using their **uuid**.

- `/nwl find name <name>`
  - Finds an inform the data from a player using their **name**.

- `/nwl find discord <id>`
  - Finds an inform the data from a player using their **discord id**.

- `/nwl checking status`
  - Send you the actual values of the join checking.

- `/nwl checking set <type> <option>`
  - Change the value of a join checking.

- `/nwl perm status`
  - Send you the actual status of the permission bypass.

- `/nwl perm set <minimum>`
  - Set the minimum bypass permission join number.

- `/nwl list [page]`
  - Sends you a list of 10 whuitelist entries acording to the page.

- `/nwl list all [amount] [offset] [flags]`
  - Sends you a list of the desired amount of entries and the offset is automatically calculated over the amount.
  - Commands in server console requires to specify the amount and offset before using any flag, use `/nwl list all -1 1 <flags>` as a base if you want to return all the entries.
  - **Available flags:**
  - Flag --generator: Allows to specify the generator, `default`, `message` and `file`, default will act as message unless more than 100 entries are being requested, message sends a message with all the entries, file will create a file on the plugin's folder with the requested entries.
  - Flag --split: Defines the separator to be used to split entries, `default`, `line` and `comma`, default acts as comma only if one type of data is requested, line will separate all entries by new lines, comma will separate all entries by commas.
  - Flags --name, --uuid and --row: Defines the type of data requested for entries, no flag specified will return full entries, only one flag will return all the non empty entries with the same data, you can combine these freely (this does not alter the data order)
  - **Examples:**
  - `/nwl list all 10 4` acts the same as `/nwl list 4` (10 entries and page 4)
  - `/nwl list all -1 1` acts the same as `/nwl list all`, this prints all the whitelist entries
  - `/nwl list all --split comma --name` will return the name of all the entries, separated by a comma (just like how vanilla mc prints), this does not work in the server console (check below)
  - `/nwl list all -1 1 --split comma --name` acts exactly the same as the one above but this works on the server console.
  - `/nwl list all 50 1 --generator file --split line --name --uuid` will create a file of the name and uuid of the first 50 entries, all separated by a new line.

- `/nwl clearlist`
  - Clears the whitelist, requires confirmation.

- `/nwl confirm`
  - Used to confirm an important action.

- `/nwl on`
  - **Enables** the whitelist.

- `/nwl off`
  - **Disables** the whitelist.

- `/nwl reload`
  - **Reloads** some of the whitelist data (on yaml and json storage reloads changes).
  - All data is **changed dynamically**, its not necessary at all.

- `/nwl status`
  - Give you some data and info about the whitelist.

- `/nwl debug <state>`
  - Toggles the debug status to print extra data when processing a player.