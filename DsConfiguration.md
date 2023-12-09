a
## Default Config

```yaml
discord:
  bot-token: ""
  server-id: ""
channel:
  primary: 0000000000000000000
  staff: 0000000000000000000
special:
  admin-only-server-manage: true
role:
  user:
    - 0000000000000000000
    - 0000000000000000000
  staff:
    - 0000000000000000000
  admin:
    - 0000000000000000000
    - 0000000000000000000
announce-channel:
  start: none
  stop: none
  notify-self-register: staff
  notify-self-remove: staff
  notify-wl-auto: none
  notify-wl-join: none
  notify-wl-try: none
command:
  basic-add-self:
    role:
      - user
      - staff
      - admin
    channel:
      - primary
      - staff
  basic-remove-self:
    role:
      - user
      - staff
      - admin
    channel:
      - primary
      - staff
  basic-link-self:
    role:
      -admin
    channel:
      - staff
  basic-self-accounts:
    role:
      - user
      - staff
      - admin
    channel:
      - primary
      - staff
  admin-add:
    role:
      - staff
      - admin
    channel:
      - staff
  admin-remove:
    role:
      - staff
      - admin
    channel:
      - staff
  admin-on:
    role:
      - staff
      - admin
    channel:
      - staff
  admin-off:
    role:
      - staff
      - admin
    channel:
      - staff
  admin-find:
    role:
      - staff
      - admin
    channel:
      - staff
  admin-find-user:
    role:
      - staff
      - admin
    channel:
      - staff
  admin-user-link:
    role:
      - admin
    channel:
      - staff
  admin-user-unlink:
    role:
      - admin
    channel:
      - staff
  admin-user-toggle:
    role:
      - staff
      - admin
    channel:
      - staff
```