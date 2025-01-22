## Whitelist
- **Enabled:**  `true or false`
  - If the whitelist is active or not.

- **Skip Name Change:** `true or false`
  - Will not change the player name if has the same name with differents case. 

- **Checking:** `DISABLED, OPTIONAL or REQUIRED`
  - DISABLED: The check will not be used for the whitelist.
  - OPTIONAL: The check will be used but not neccesary to join the game.
  - REQUIRED: The check will be completly neccesary to join the game.

- **Only op as permission:** `true or false`
  - If the join checking will only count op player to permission join.

- **Permission minimum number:** `number`
  - Defines the minimun allowed permission number to join the server.
  - If set to -1 disables the number permission (noblewhitelist.bypass still works)

- **Auto Register:** `true or false`
  - When a player joins the game will be automatically registered to the whitelist.
  - If the whitelist is enabled and the player is not whitelisted then will not be auto registered.
  - _Useful if you want to whitelist all players who joins and later activate the whitelist_

- **Enforce Name If Different Name:** `true or false`
  - If a player joins with the name of another registered player but their uuid is differente then will block the join.
  - Will be ignored if only the name or the uuid are registered.
  - _If you have players with premium and offline profiles, make sure you have it well configurated._

## Storage

- **Storage type:**
  - Determines the storage type to be used, is avilable yaml, json, sqlite and mysql.

- **Host:**
  - The url or ip where the database is hosted.

- **Port:**
  - The port of the host for the database.

- **Database:**
  - Name of the database.

- **User:**
  - Username from the credentials to access the database.

- **Password:**
  - Password from the credentials to access the database.

- **Action if fail:** `NONE, CLOSE, BLOCK or COMMAND`
  - NONE: The plugin will not make nothing (probably will print errors)
  - CLOSE: The server will be closed.
  - BLOCK: Will block the players to join the server.
  - COMMAND: Same as none but will execute an command (to test)

- **Command if fail:**
  - The command to be executed if the action is set to command.

### Extra Storage Settings:
> These options goes on the same level as storage.

- **Connection Timeout:**
  - A number in minutes to set the connection timeout of the database.

- **Max Lifetime:**
  - A number in minutes to set the max lifetime of the database.

- **Use SSL:** ´true or false´
  - If true enables the settings below, encrypts the connection, useful if the database is not in the same host

- **Allow Public Key Retrieval:** `true or false`

- **Server RSA Public Key File:**
  - Path to the RSA public key if key retrieval is forbidden.

- **SSL Mode:** `Required (unchecked SSL connection), VerifyCA (verify CA), VerifyFull (verify CA and matching hostname)`
  - Verification requirements for the server.

## Messages
> **All messages uses the [MiniMessages Format](https://docs.advntr.dev/minimessage/format.html), some messages can use internal placeholders, such as:**
> - `<prefix>` The plugin prefix, if disable the prefix then will not show anything.
> - `<player>` The player name.
> - If the message is a empty string `""` then will not be showed or sended. (disables the message)

- **Prefix:**
  - This will be used as the prefix of all messages of the plugin.

- **Use Prefix:** `true or false`
  - Disable it if you dont want to show the prefix.

- **Not Whitelisted:**
  - This message will be showed to the player who tries to join and is not whitelisted.

- **Name Change Console:**
  - This message will be logged in the console if an player with the same uuid as a registred player joins with other name.
  - _Usually this happen when a player with premium profile joins._

- **Name Change User:**
  - This message will be sended to the player who has the same uuid as a registered player but with a differente name.
  - _Usually this happen when a player with premium profile joins._

## Version
- **Notify Update:** `true or false`
  - Disable it if you dont want to be informed when a new update is available.

- **Version:**
  - Used to manage internal data, don't modify.

## Default Config
```yaml
whitelist:
  enabled: false
  skip-name-change: false
  # DISABLED - will not be used when checking.
  # OPTIONAL - will be an option when checking.
  # REQUIRED - will be necessary for the player
  checking:
    name: OPTIONAL
    uuid: OPTIONAL
    perm: DISABLED
  only-op-as-permission: false
  permission-minimum-number: -1
  auto-register: false
  enforce-uuid-if-different-name: true
storage:
  # mysql - Remote storage that can be used in multiple server.
  # sqlite - Faster storage for easy management when expecting a lot of players.
  # yaml - Simple editable storage and easy to use.
  # json - Faster storage than yaml, a little confusing to read.
  # toml - Faster as json and easier to read as yaml.
  storage-type: sqlite
  host: ''
  port: 3306
  database: ''
  user: ''
  password: ''
  # These are extra advanced options to manage the database.
  # <!> Only enable and use if you know what are you doing, these settings may
  #connection-timeout: 30
  #max-lifetime: 30
  #use-ssl: false
  #allow-public-key-retrieval: false
  #server-rsa-public-key-file: ""
  #ssl-mode: required
  # Actions:
  # NONE - does nothing
  # CLOSE - closes the server
  # BLOCK - blocks the players join
  # COMMAND - executes a command
  action-if-fail: NONE
  command-if-fail: ""
messages:
  prefix: "<bold><#17B90C>N<#7FD024>Whitelist</bold> <grey>>"
  use-prefix: true
  # <player> = Player name
  # <prefix> = Message prefix (if disabled will not be showed)
  not-whitelisted: "<red>You are not whitelisted on this server."
  name-change-console: "<prefix><yellow><name> has joined with another name (probably a premium player)"
  name-change-player: "<green>Successfully validated uuid, welcome back <name>!"
version:
  notify-update: true
  version: 3
```