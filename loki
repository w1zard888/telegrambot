import telebot
from telebot import types
import requests
import json

# Замените 'YOUR_TELEGRAM_BOT_TOKEN' на токен вашего бота
API_TOKEN = 'YOUR_TELEGRAM_BOT_TOKEN'

# Создаем экземпляр бота
bot = telebot.TeleBot(API_TOKEN)

# Обработчик команды /start
@bot.message_handler(commands=['start'])
def send_welcome(message):
    # Создаем клавиатуру
    markup = types.ReplyKeyboardMarkup(resize_keyboard=True)
    btn1 = types.KeyboardButton("👋 Привет")
    btn2 = types.KeyboardButton("❓ Помощь")
    btn3 = types.KeyboardButton("ℹ️ Информация")
    markup.add(btn1, btn2, btn3)
    
    bot.send_message(
        message.chat.id,
        f"Привет, {message.from_user.first_name}! 👋\n"
        "Я демонстрационный бот. Выберите действие:",
        reply_markup=markup
    )

# Обработчик команды /help
@bot.message_handler(commands=['help'])
def send_help(message):
    help_text = """
📚 Доступные команды:
/start - Начать работу
/help - Получить справку
/info - Информация о боте
/weather - Получить погоду

Или используйте кнопки меню!
    """
    bot.send_message(message.chat.id, help_text)

# Обработчик команды /info
@bot.message_handler(commands=['info'])
def send_info(message):
    info_text = f"""
🤖 Информация о боте:
Создан с использованием pyTelegramBotAPI
Ваш ID: {message.from_user.id}
Имя: {message.from_user.first_name}
Фамилия: {message.from_user.last_name or 'Не указана'}
Username: @{message.from_user.username or 'Не указан'}
    """
    bot.send_message(message.chat.id, info_text)

# Обработчик текстовых сообщений
@bot.message_handler(content_types=['text'])
def handle_text(message):
    if message.text == "👋 Привет":
        bot.send_message(message.chat.id, "И тебе привет! 😊")
    
    elif message.text == "❓ Помощь":
        send_help(message)
    
    elif message.text == "ℹ️ Информация":
        send_info(message)
    
    else:
        # Создаем inline-кнопки
        markup = types.InlineKeyboardMarkup()
        btn1 = types.InlineKeyboardButton("GitHub", url="https://github.com")
        btn2 = types.InlineKeyboardButton("Документация", url="https://core.telegram.org/bots/api")
        markup.add(btn1, btn2)
        
        bot.send_message(
            message.chat.id,
            f"Вы написали: '{message.text}'\n"
            "Я пока не умею отвечать на произвольные сообщения 😊",
            reply_markup=markup
        )

# Обработчик команды /weather (пример с API)
@bot.message_handler(commands=['weather'])
def get_weather(message):
    try:
        # Пример получения данных о погоде (замените на реальный API)
        # response = requests.get(f"https://api.weatherapi.com/v1/current.json?key=YOUR_API_KEY&q=Moscow")
        # weather_data = response.json()
        
        # Временная заглушка
        weather_info = """
🌤️ Погода в Москве:
Температура: +15°C
Влажность: 65%
Ветер: 3 м/с
Состояние: Облачно
        """
        
        bot.send_message(message.chat.id, weather_info)
    
    except Exception as e:
        bot.send_message(message.chat.id, "❌ Произошла ошибка при получении погоды")

# Обработчик для документов, фото и других типов сообщений
@bot.message_handler(content_types=['photo', 'document', 'sticker'])
def handle_media(message):
    if message.photo:
        bot.send_message(message.chat.id, "📸 Классное фото! Спасибо!")
    elif message.document:
        bot.send_message(message.chat.id, "📄 Документ получен!")
    elif message.sticker:
        bot.send_message(message.chat.id, "😊 Крутой стикер!")

# Функция для отправки сообщения всем пользователям (админская)
def broadcast_message(text):
    # В реальном боте здесь должна быть база данных пользователей
    # Это просто пример
    pass

# Запуск бота
if __name__ == '__main__':
    print("Бот запущен...")
    try:
        bot.polling(none_stop=True, interval=0)
    except Exception as e:
        print(f"Ошибка: {e}")
