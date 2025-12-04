import telebot
import requests
import time
import io

# ========= إعدادات =========
BOT_TOKEN = "8376334629:AAEVrWb1fOkm_Zu5frKj6d84wWKSM9CDk6c"
OWNER_ID = 8514462819   # خليه ID مالتك

bot = telebot.TeleBot(BOT_TOKEN)

# قاعدة بيانات بسيطة من نوع dict
users = {}
last_action = {}

# ========= دالة الحماية من السبام =========
def anti_spam(user_id):
    t = time.time()
    if user_id in last_action and t - last_action[user_id] < 2:
        return False
    last_action[user_id] = t
    return True

# ========= واجهة /start =========
@bot.message_handler(commands=['start'])
def start(message):
    uid = message.from_user.id
    users[uid] = True  # تسجيل المستخدم

    txt = (
        "هلو حبي ❤️🔥\n"
        "نورت البوت مال التحميل السريع ✨\n"
        "• يدعم TikTok بدون علامة ✔️\n"
        "• يدعم Instagram\n"
        "• YouTube\n"
        "• Facebook\n"
        "• Twitter\n"
        "• Pinterest\n\n"
        "دز الرابط… وأنا أتولى الباقي 😉🔥"
    )

    # لوحة أزرار
    kb = telebot.types.InlineKeyboardMarkup()
    kb.add(telebot.types.InlineKeyboardButton("📊 لوحة التحكم", callback_data="admin"))
    kb.add(telebot.types.InlineKeyboardButton("📌 شلون اخذ الـ ID ؟", callback_data="getid"))

    bot.send_message(message.chat.id, txt, reply_markup=kb)

# ========= زر الإرجاع =========
def back_btn():
    kb = telebot.types.InlineKeyboardMarkup()
    kb.add(telebot.types.InlineKeyboardButton("🔙 رجوع", callback_data="back"))
    return kb

# ========= أزرار لوحة التحكم =========
@bot.callback_query_handler(func=lambda c: True)
def callbacks(call):
    # زر رجوع
    if call.data == "back":
        start(call.message)
        return

    # زر الحصول على ID
    if call.data == "getid":
        bot.edit_message_text(
            f"📌 الـ ID مالك هو:\n\n`{call.from_user.id}`\n\n"
            "دزه للمطور إذا يريد يضيفك كأدمن.",
            call.message.chat.id,
            call.message.message_id,
            reply_markup=back_btn(),
            parse_mode="Markdown"
        )
        return

    # لوحة التحكم
    if call.data == "admin":
        if call.from_user.id != OWNER_ID:
            bot.answer_callback_query(call.id, "هاي بس للمطور حبي 😅")
            return

        total = len(users)

        txt = (
            "📊 **لوحة التحكم – المطور**\n\n"
            f"عدد المستخدمين: **{total}**\n"
            f"ID مالكك: `{call.from_user.id}`\n\n"
            "استخدم الأزرار للإدارة 👇"
        )

        kb = telebot.types.InlineKeyboardMarkup()
        kb.add(telebot.types.InlineKeyboardButton("🔙 رجوع", callback_data="back"))

        bot.edit_message_text(
            txt,
            call.message.chat.id,
            call.message.message_id,
            reply_markup=kb,
            parse_mode="Markdown"
        )

# ========= التحميل =========
@bot.message_handler(func=lambda m: True)
def download(message):
    if not anti_spam(message.from_user.id):
        bot.reply_to(message, "اهدّي حبي شوية 😅")
        return

    url = message.text.strip()

    if not url.startswith("http"):
        bot.reply_to(message, "حبي هذا مو رابط 😉")
        return

    wait = bot.reply_to(message, "⏳ ثواني أشوف الرابط…")

    try:
        api = f"https://api.snapinsta.app/v1/tiktok/video?url={url}"
        r = requests.get(api).json()

        video = r.get("video", None)
        if not video:
            bot.edit_message_text("❌ ما لقيت فيديو بهذا الرابط.", message.chat.id, wait.message_id)
            return

        bot.edit_message_text("🔄 دا أجهّز الفيديو حبي…", message.chat.id, wait.message_id)
        bot.send_chat_action(message.chat.id, "upload_video")

        bot.send_video(
            message.chat.id, 
            video, 
            caption="🔥 تفضل الفيديو صار يمّك حبي ❤️"
        )

    except:
        bot.edit_message_text("❌ صار خطأ، جرّب رابط ثاني.", message.chat.id, wait.message_id)

# ========= تشغيل البوت =========
print("🚀 Bot is running...")
bot.infinity_polling()# telegram-bot-my-iraqi-bot-tiktok-downloader
بوت تحميل فيديوات Telebot باللهجة العراقية
