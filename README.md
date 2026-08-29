# discord_bot2024import discord
from discord.ext import commands
import asyncio

# ==============================
# ตั้งค่า
# ==============================

TOKEN = "ใส่_BOT_TOKEN_ของคุณตรงนี้"
PREFIX = "!"

# ==============================
# ตั้งค่า Discord
# ==============================

intents = discord.Intents.default()
intents.message_content = True

bot = commands.Bot(
    command_prefix=PREFIX,
    intents=intents
)

# ==============================
# เมื่อบอทออนไลน์
# ==============================

@bot.event
async def on_ready():
    print("=" * 40)
    print(f"🤖 บอทออนไลน์แล้ว: {bot.user}")
    print(f"🆔 ID: {bot.user.id}")
    print("🟢 สถานะ: Online")
    print("⏰ พร้อมทำงาน 24 ชั่วโมง")
    print("=" * 40)

# ==============================
# คำสั่ง Ping
# ==============================

@bot.command()
async def ping(ctx):
    latency = round(bot.latency * 1000)
    await ctx.send(f"🏓 Pong! `{latency}ms`")

# ==============================
# คำสั่งสถานะ
# ==============================

@bot.command()
async def status(ctx):
    await ctx.send(
        "🤖 **สถานะบอท**\n"
        "🟢 Online\n"
        "⏰ ทำงาน 24 ชั่วโมง\n"
        f"📡 Ping: `{round(bot.latency * 1000)}ms`"
    )

# ==============================
# เริ่มบอท + Reconnect
# ==============================

async def start_bot():
    while True:
        try:
            await bot.start(TOKEN)
        except Exception as error:
            print(f"⚠️ การเชื่อมต่อมีปัญหา: {error}")
            print("🔄 กำลังเชื่อมต่อใหม่ใน 10 วินาที...")
            await asyncio.sleep(10)

# ==============================
# RUN
# ==============================

if __name__ == "__main__":
    asyncio.run(start_bot())
