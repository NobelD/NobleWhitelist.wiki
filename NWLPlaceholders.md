## Placeholders
> - This plugin has compatibility with **[PlaceholderAPI](https://github.com/PlaceholderAPI/PlaceholderAPI)**.
> - Also has compatibility with **[MiniPlaceholders](https://github.com/MiniPlaceholders/MiniPlaceholders)**.
> - For PlaceholderAPI: `%{placeaholder}%`
> - For MiniPlaceholders: `<{placeholder}>`



- `nwhistelist_whitelist_active`
  - **yes** if the whitelist is enabled, otherwise return **no**.

- `nwhistelist_is_whitelisted`
  - **yes** if the player can join by name or uuid, otherwise **no**.

- `nwhistelist_bypass`
  - **yes** if the player can bypass the whitelist, otherwise **no**.

- `nwhistelist_optional_join`
  - **yes** if the player can join by their name or uuid, otherwise **no**.

- `nwhistelist_can_pass`
  - The same as optional join, but applying their respective checking (disabled, optional or required)

- `nwhistelist_has_discord`
  - **Yes** if the player has a discord user linked, otherwise **no**

- `nwhistelist_discord_id`
  - Returns the user's discord id if is linked, else returns **none**

- `nwhistelist_is_denied`
  - **Yes** if the player is whitelisted but can not join, otherwise **no**