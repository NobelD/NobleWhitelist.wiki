## Placeholders:
- **`<player-optional>`**
  - Replaces with all the player data available.

- **`<name>`**
  - Replaces with the player name.

- **`<uuid>`**
  - Replaces with the player uuid.

- **`<user>`**
  - Replaces with the discord id.

- **`<toggle>`**
  - Replaces if the player can join or not.

## Placeholders Replacement
- **Optional None:**
  - Message to be replaced if `<player-optional>` don't has data.

- **Optional Name:**
  - Message to be replaced from `<player-optional>` if the player has name.

- **Optional UUID:**
  - Message to be replaced from `<player-optional>` if the player has uuid.

- **Optional ID:**
  - Message to be replaced from `<player-optional>` if the player has a discord account linked.

- **Player Data:**
  - Message to be replaced from `<player-data>`.

- **Toggled True:**
  - Message to be replaced if `<toggle>` is true.

- **Toggled False:**
  - Message to be replaced if `<toggle>` is false.

## Messages:
- **Discord:**
  - Messages from Announce Channel in config

- **Error:**
  - Messages if there is an error on the commands.

- **Command:**
  - Messages from the commands when is executed and has no error.

## Format Examples:

```yaml
mixed-example:
 type: mixed #Message Type
 content: "Message Content"
 body:
  content: "Embed Content" 

message-example:
 type: message
 content: "Message Content"
 ephemeral: false #If the message will be showed for all or only the user

embed-example:
  type: embed
  author:
    string: "Author title"
    url: "Url to redirect the title"
    icon: "Url to use as icon"
  body:
    title: "Body Title"
    url: "Url to redirect the title"
    content: "Embed Content"
    color: "FFFFFF"
  field:
    1:
      title: "Field Title 1"
      content: "Field Content 1"
      inline: false #If the field will be collapsed
    2:
      title: "Field Title 2"
      content: "Field Content 2"
      inline: false
    3:
      blank: true #If the field is blank
  image:
    url: # Max 4 images
      - Imagen Attachment 1
      - Imagen Attachment 2
      - Imagen Attachment 3
      - Imagen Attachment 4
    thumbnail: "Url thumbnail for the embed"
  footer:
    title: "Footer title"
    timestamp: 1702158291 #Footer Timestamp
    icon: "Url to use as icon"
```