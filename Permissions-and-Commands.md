## Permissions:
- `noblewhitelist.admin`
  - Lets you use all the commands.

- `noblewhitelist.bypass`
  - Permits by pass the whitelist if enabled and their check enabled.


## Commands:

**Base command:** /nwl

**Aliases:** noblewl, nwhitelist

- `/nwl add name <name>`
  - Adds the **name** to the whitelit.
  - _If a player with that name is online then will be registered the uuid too._

- `/nwl add uuid <uuid>`
  - Adds the **uuid** to the whitelist.
  - _If a player with that uuid is online then will be registered the name too._

- `/nwl add allOnline`
  - Adds all the players online who are not registered to the whitelist.

- `/nwl remove name <name>`
  - Removes the name and uuid of the whitelist using their **name**.

- `/nwl remove uuid <uuid>`
  - Removes the name and uui of the whitelist using their **uuid**.

- `/nwl list`
  - Sends you a list of all the players `(name : uuid)`
  - _If the list is **large** will be sended only the names registered._
  - _If the list is **so big** then will not show any player, use instead the whitelist file._

- `/nwl on`
  - **Enables** the whitelist.

- `/nwl off`
  - **Disables** the whitelist.

- `/nwl reload`
  - **Reloads** all the data.
  - All data is **changed dynamically**, its not necessary unless the whitelist file is modified.

- `/nwl forceclear`
  - **Clears** all the players from the whitelist and the whitelist file.