# Billi Eylish

Telegram voice chat music bot. Owner: [@Mad_x_Avi](https://t.me/Mad_x_Avi)

## Variables

| Name | Where to get it |
|---|---|
| `BOT_TOKEN` | @BotFather (set the name **Billi Eylish** there) |
| `API_ID`, `API_HASH` | my.telegram.org > API development tools |
| `SESSION` | Pyrogram session string of a spare account |
| `MONGO_URL` | Free cluster at cloud.mongodb.com |
| `LOGGER_ID` | Id of a log group (starts with -100). Add the bot as admin and the assistant as member |
| `OWNER_ID` | Your numeric Telegram id |
| `COOKIES` | Text of cookies.txt from a throwaway Google account |

Never commit any of these.

## Deploy on Render

New > Blueprint > pick this repo, fill in the variables, Apply.
The bot logs in about 90 seconds after each start.

Stop any other service that uses the same bot token or session string first.

The free plan has little memory and CPU, so new songs can take a while to start.

## Credits

Based on [AnonXMusic](https://github.com/AnonymousX1025/AnonXMusic) by AnonymousX1025. MIT, see LICENSE.
