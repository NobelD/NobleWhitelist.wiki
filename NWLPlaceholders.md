## Placeholders
> - This plugin has compatibility with **[PlaceholderAPI](https://github.com/PlaceholderAPI/PlaceholderAPI)**.
> - Also has compatibility with **[MiniPlaceholders](https://github.com/MiniPlaceholders/MiniPlaceholders)**.
> - For PlaceholderAPI: `%{placeaholder}%`
> - For MiniPlaceholders: `<{placeholder}>`



- `NWhistelist_whitelist_active`
  - **yes** if the whitelist is enabled, otherwise return **no**.

- `NWhistelist_join_type` Returns how the player joined the server.
  - **none -** If the player is not whitelisted.
  - **bypass -** If only has the bypass permission.
  - **name -** If only the name is registered.
  - **uuid -** If only the uuid is registered.
  - **normal -** If the name and uuid are registered
  - **all -** If their name, uuid are registered and can bypass.

- `NWhistelist_is_whitelisted`
  - **yes** if the player can join by name or uuid, otherwise **no**.

- `NWhistelist_bypass`
  - **yes** if the player can bypass the whitelist, otherwise **no**.

- `NWhistelist_optional_join`
  - **yes** if the player can join by their name or uuid, otherwise **no**.

- `NWhistelist_can_pass`
  - The same as optional join, but applying their respective checking (disabled, optional or required)

- `NWhistelist_has_discord`
  - **Yes** if the player has a discord user linked, otherwise **no**

- `NWhistelist_discord_id`
  - Returns the user's discord id if is linked, else returns **none**

- `NWhistelist_is_denied`
  - **Yes** if the player is whitelisted but can not join, otherwise **no**