```# DeluxeChat version 1.13.1 config file
# Created by extended_clip

check_updates: true **True/False to check for updates. (Recommended True)**
bungeecord: **BungeeCord settings. Set to true if using BungeeCord and set _servername_ to the name you want the server to be.**
  enabled: false
  servername: '&8[&cServer&8]'
  join_global: true
relation_placeholders_enabled: true **True/False to turn on placeholders that change between users. (Recommended True)**
timestamp_format: MM/dd/yy HH:mm:ss **Format for time. MM = 01 (month) dd = 15 (day) yy = 18 (last digits of year) HH = 21 (hour in 24 hour time) mm = 30 (minute) ss = 30 (second)**
boolean: **What True/False will appear as.**
  'true': '&atrue'
  'false': '&cfalse'
ops_use_group_format: false **True/False for ops to use the highest group format (Recommended False)**
chat_filter:
  enabled: false **True/False to enable the chat filter**
  ignore_case: true **True/False Whether (FUCK) will be counted as (fuck) (Recommended True)**
  list: **List of banned words**
  - '.; '
  - fuck;fuck
private_message:
  enabled: true **True/False to enable DeluxeChat private messaging**
  bungeecord: false **True/False Must be set to True if using BungeeCord**
private_message_formats:
  to_sender: **Shown to the person who did _/pm (name) (message)_**
    format: '&7you &e-> &7%recipient_player_name% &7:' **The format shown in chat before the message**
    tooltip: **Shown when you hover over the message**
    - '%player_name%'
    click_command: '/r ' **Autofills in chat whenever you click on the message**
    chat_color: '&f' **The chat color of the message**
  to_recipient: **Shown to the person who received the message**
    format: '&7%player_name% &e-> &7you &7:' **The format shown in chat before the message**
    tooltip: **Shown when you hover over the message**
    - '%player_name%'
    click_command: '/r ' **Autofills in chat whenever you click on the message**
    chat_color: '&f' **The chat color of the message**
  social_spy: '&8[&cspy&8] &f%player% &e-> &f%recipient%&7:' **The format in chat before the message if using Social Spy**
formats:
  default:
    priority: 2147483647 **The higher the number, the less the priority. 1 will always be shown over 100**
    channel: '' **Used to sort into channels**
    prefix: '&7[%vault_group%&7] ' **The prefix shown before the name**
    name_color: '&b' **The color code for the following line**
    name: '%player_name%' **The placeholder for the player's name**
    suffix: '&7> ' **The text shown after the name and before the message**
    chat_color: '&f' **The color code for the message/chat**
    channel_tooltip: **What you see if you hover over the channel**
    - ''
    prefix_tooltip: **What you see if you hover over the prefix**
    - '%player_name%'
    - '&bRank: %vault_group%'
    name_tooltip: **What you see if you hover over the name**
    - ''
    suffix_tooltip: **What you see if you hover over the suffix**
    - ''
    channel_click_command: /ranks **Autofills if you click the channel**
    prefix_click_command: /ranks **Autofills if you click the prefix**
    name_click_command: '/msg %player_name% ' **Autofills if you click the name**
    suffix_click_command: '' **Autofills if you click the suffix**
```