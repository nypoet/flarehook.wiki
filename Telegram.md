# Telegram

The `telegram` destination sends messages through a Telegram bot to a private chat, a group or a channel.

## Configuration

On the **Destinations** page of the dashboard, click **Add destination**, enter a **Name**, choose the type **Telegram**, fill in the fields below and click **Create**.

| Dashboard field | API field | Required | Meaning |
|---|---|---|---|
| **Bot token** | `botToken` | yes | Bot token from BotFather, in the form `123456789:AA...` |
| **Chat ID** | `chatId` | yes | Chat to send to. A string or a number. |
| **Topic ID** | `threadId` | no | Topic ID in a group with topics enabled |

The JSON below is the `config` object used by the [admin API](Admin-API#destinations).

```json
{
  "botToken": "<bot token>",
  "chatId": "-1001234567890",
  "threadId": "42"
}
```

The bot token must match `<digits>:<letters, digits, _ or ->`. Anything else is rejected as `botToken format is not valid`.

After saving, **Bot token** is never shown again. When you edit the destination, leave the field as it is to keep the stored value, or type a new one.

Use **Send test alert** on the destination's card to check the settings. It sends an info alert titled `Test alert from Flarehook` and shows the error if delivery fails.

## Getting the values

### Bot token

1. Open a chat with `@BotFather` in Telegram.
2. Send `/newbot` and follow the prompts.
3. BotFather replies with the token.

### Chat ID

1. Start a chat with your bot and send it any message, or add the bot to a group and send a message there.
2. Open `https://api.telegram.org/bot<bot token>/getUpdates` in a browser.
3. Find `"chat":{"id": ...}` in the response.

Private chat IDs are positive numbers. Group IDs are negative, and supergroup and channel IDs start with `-100`.

To post in a channel, add the bot as an administrator of the channel.

### Thread ID

In a group with topics, each topic has a thread ID. It appears as `message_thread_id` in `getUpdates` for messages sent in that topic.

## Message format

Messages are sent with `parse_mode: MarkdownV2` and link previews turned off:

- A first line with a colored circle (red for critical, orange for warning, blue for info, green for resolved), the status label and the title, both in bold.
- The alert message.
- The suppressed repeat count in italics, when there is one.
- Up to 15 tags as `name: value`, with the value in monospace.
- The source (`<source slug> (<adapter>)`) in italics.
- An `Open` link when the alert has a URL.

The status label follows the same rules as the other destinations: `Resolved`, `Critical` (firing and critical), `Warning` (other firing alerts) or `Info`.

### MarkdownV2 escaping

MarkdownV2 treats these characters as formatting: `_` `*` `[` `]` `(` `)` `~` `` ` `` `>` `#` `+` `-` `=` `|` `{` `}` `.` `!` and `\`. Flarehook escapes all of them in titles, messages, tags and the source line, so alert text is shown as written. If Telegram ever rejects a message with `can't parse entities`, report it as a bug with the alert's title and message.

## Limits

Telegram rejects messages longer than 4096 characters. Flarehook builds every message to stay within that limit, counting the backslashes that MarkdownV2 escaping adds:

| Part | Limit |
|---|---|
| Title | 512 characters after escaping |
| Tags | First 15 tags. Names up to 64 characters after escaping, values up to 200 characters. |
| Source line | 256 characters after escaping |
| `Open` link | Left out when the URL is longer than 2048 characters |
| Message | Whatever room the other parts leave |

Text that is cut ends with `…`. If many long tags still leave the message over the limit, the tags are left out and the message text gets their room.

Common errors from Telegram:

| Error | Cause |
|---|---|
| `Telegram returned 401` | Wrong bot token |
| `Telegram returned 400: ... chat not found` | Wrong chat ID, or the bot has never been messaged or added to the group |
| `Telegram returned 403` | The bot was blocked, removed from the group, or is not an admin of the channel |
| `Telegram returned 400: ... message thread not found` | Wrong `threadId` |
