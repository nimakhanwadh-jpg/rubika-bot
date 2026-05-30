# rubika-bot
from rubika_bot_api.api import Robot from rubika_bot_api.filters import text  TOKEN = "YOUR_BOT_TOKEN"  bot = Robot(token=TOKEN)  @bot.on_message(filters=text) async def handler(bot, message):     txt = message.text      if txt == "سلام":         await bot.sendMessage(message.chat_id, 
