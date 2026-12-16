# Telegram

Sends each alert through a Telegram bot to a private chat, a group or a channel.

## Setup

Create the bot:

1. In Telegram, open a chat with [@BotFather](https://t.me/botfather) and send `/newbot`.
2. Choose a display name and a username ending in `bot`.
3. Copy the token BotFather replies with, for example `123456789:AA...`.

Find the chat ID:

1. Send the bot a message in the chat you want alerts in:
   - **Private chat:** open the bot and click **Start**.
   - **Group:** add the bot and send `/start@<bot username>`. With privacy mode on (the default), bots in groups only see commands addressed to them.
   - **Channel:** add the bot as an administrator and post a message.
2. Open `https://api.telegram.org/bot<bot token>/getUpdates` in a browser.
3. Copy the number after `"chat":{"id":`. Private chat IDs are positive, group IDs negative, and supergroup and channel IDs start with `-100`.
4. For a topic in a group with topics, also copy `message_thread_id` from a message sent in that topic.

Add the destination:

1. In Flarehook, open **Destinations** and click **Add destination**.
2. Enter a **Name**, set **Type** to **Telegram**, and fill in **Bot token**, **Chat ID** and, for a topic, **Topic ID**.
3. Click **Create**, then **Send test alert** on the destination.

## Settings

| Field | API field | Required | Meaning |
|---|---|---|---|
| **Bot token** | `botToken` | yes | Token from BotFather. Must match `<digits>:<letters, digits, _ or ->`, otherwise `botToken format is not valid`. Secret. |
| **Chat ID** | `chatId` | yes | Chat to send to, a string or number |
| **Topic ID** | `threadId` | no | Topic in a group with topics enabled |

Secret fields are not shown again after saving. Leave them unchanged when editing to keep the stored value.

Admin API `config` ([Destinations](Admin-API#destinations)):

```json
{
  "botToken": "<bot token>",
  "chatId": "-1001234567890",
  "threadId": "42"
}
```

## Message format

Messages are sent with `parse_mode: MarkdownV2` and link previews turned off:

- A first line with a colored circle (red for critical, orange for warning, blue for info, green for resolved), the [status label](Alert-Format#status-labels) and the title, in bold.
- The alert message.
- The suppressed repeat count in italics, when there is one.
- Up to 15 tags as `name: value`, with the value in monospace.
- The source (`<source slug> (<adapter>)`) in italics.
- An `Open` link when the alert has a URL.

### MarkdownV2 escaping

Flarehook escapes every MarkdownV2 formatting character (`_` `*` `[` `]` `(` `)` `~` `` ` `` `>` `#` `+` `-` `=` `|` `{` `}` `.` `!` and `\`) in titles, messages, tags and the source line, so alert text is shown as written. If Telegram rejects a message with `can't parse entities`, report it as a bug with the alert's title and message.

## Limits

Telegram rejects messages over 4096 characters. Flarehook keeps every message within that, counting the backslashes escaping adds:

| Part | Limit |
|---|---|
| Title | 512 characters after escaping |
| Tags | First 15 tags. Names up to 64 characters after escaping, values up to 200 characters. |
| Source line | 256 characters after escaping |
| `Open` link | Left out when the URL is longer than 2048 characters |
| Message | Whatever room the other parts leave |

Text that is cut ends with `…`. If many long tags still leave the message over the limit, the tags are left out and the message text gets their room.

## Errors

| Error | Cause |
|---|---|
| `Telegram returned 401` | Wrong bot token |
| `Telegram returned 400: ... chat not found` | Wrong chat ID, or the bot has never been messaged or added to the group |
| `Telegram returned 403` | The bot was blocked, removed from the group, or is not an admin of the channel |
| `Telegram returned 400: ... message thread not found` | Wrong `threadId` |
