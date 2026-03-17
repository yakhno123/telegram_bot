import telebot
from telebot import types
import random

TOKEN = ""

bot = telebot.TeleBot(TOKEN)

number_game = {}
math_game = {}

def menu():
    keyboard = types.ReplyKeyboardMarkup(resize_keyboard=True)
    b1 = types.KeyboardButton("🎰 казик")
    b2 = types.KeyboardButton("🔢 угадайка")
    b3 = types.KeyboardButton("➕➖ математика")
    b4 = types.KeyboardButton("🪙 монетка")
    b5 = types.KeyboardButton("❌ вийти")
    keyboard.add(b1, b2)
    keyboard.add(b3, b4)
    keyboard.add(b5)
    return keyboard

def back():
    keyboard = types.ReplyKeyboardMarkup(resize_keyboard=True)
    b1 = types.KeyboardButton("🏠 меню")
    b2 = types.KeyboardButton("❌ вийти")
    keyboard.add(b1)
    keyboard.add(b2)
    return keyboard

#🎮🎮🎮🎮🎮🎮🎮🎮🎮🎮🎮🎮🎮🎮🎮🎮🎮🎮🎮🎮🎮🎮🎮🎮🎮🎮🎮🎮🎮

@bot.message_handler(commands=['start'])
def start(message):
    bot.send_message(message.chat.id, "🎮 ігри", reply_markup=menu())

#❌❌❌❌❌❌❌❌❌❌❌❌❌❌❌❌❌❌❌❌❌❌❌❌❌❌❌❌❌❌❌❌❌❌

@bot.message_handler(func=lambda message: message.text == "❌ вийти")
def exit(message):
    bot.send_message(message.chat.id, "👋 вихід")

#🏠🏠🏠🏠🏠🏠🏠🏠🏠🏠🏠🏠🏠🏠🏠🏠🏠🏠🏠🏠🏠🏠🏠🏠🏠

@bot.message_handler(func=lambda message: message.text == "🏠 меню")
def menu_back(message):
    bot.send_message(message.chat.id, "🎮 меню", reply_markup=menu())

#🎰 казик

@bot.message_handler(func=lambda message: message.text == "🎰 казик")
def casino(message):
    e = ["🍒","🍋","🍉","⭐️","💎","7️⃣"]

    a = random.choice(e)
    b = random.choice(e)
    c = random.choice(e)

    text = a + " | " + b + " | " + c

    if a == b and b == c:
        text = text + "\n💰 джекпот"

    else:
        if a == b or b == c or a == c:
            text = text + "\n✨ пара"
        else:
            text = text + "\n❌ ні"
    bot.send_message(message.chat.id, text, reply_markup=back())

#7🔢 угадайка

@bot.message_handler(func=lambda message: message.text == "🔢 угадайка")
def number_start(message):

    n = random.randint(1,1000)

    number_game[message.from_user.id] = n

    bot.send_message(message.chat.id, "1-1000 ?", reply_markup=back())

#🪙🪙🪙🪙🪙🪙🪙🪙🪙🪙🪙🪙🪙🪙🪙🪙🪙🪙🪙🪙🪙🪙🪙🪙🪙🪙🪙🪙🪙🪙🪙🪙🪙🪙🪙

@bot.message_handler(func=lambda message: message.text == "🪙 монетка")
def coin(message):

    r = random.choice(["Орел","Решка"])

    bot.send_message(message.chat.id, "🪙 " + r, reply_markup=back())

#➕➖ Математика
@bot.message_handler(func=lambda message: message.text == "➕➖ математика")
def math_start(message):

    a = random.randint(1,20)
    b = random.randint(1,20)
    math_game[message.from_user.id] = a + b
    bot.send_message(message.chat.id, f"{a} + {b} = ?", reply_markup=back())

#проверка 🔢 угадайка

@bot.message_handler(func=lambda message: message.text.isdigit())
def check_number(message):

    user = message.from_user.id
    g = int(message.text)

    if user in number_game:
        secret = number_game[user]

        if g > secret:
            bot.send_message(message.chat.id, "⬇️ Менше")
        elif g < secret:
            bot.send_message(message.chat.id, "⬆️ Більше")
        else:
            bot.send_message(message.chat.id, "✨ Вгадав", reply_markup=menu())
            del number_game[user]

#проверка ➕➖ Математика

@bot.message_handler(func=lambda message: message.text.lstrip("-").isdigit())
def check_math(message):

    user = message.from_user.id
    g = int(message.text)

    if user in math_game:
        ans = math_game[user]

        if g == ans:
            bot.send_message(message.chat.id, "✅ Так", reply_markup=menu())
        else:
            bot.send_message(message.chat.id, "❌ Ні", reply_markup=menu())
        del math_game[user]

bot.infinity_polling()
