#Mini guia: Bot Telegram IP WiFi en Windows

#1.- Crear carpeta del proyecto
#En tu escritorio o donde quieras, crea una carpeta llamada:

bot_telegram

#Dentro estara tu entorno virtual (venv) y el archivo bot_ip_wifi.py.

#2.- Crear entorno virtual (venv)
#Abre PowerShell y navega a la carpeta (directorio donde esta la carpeta creada), por ejemplo:

cd "C:\Users\Desktop\bot_telegram"

#Crea el venv:

python -m venv venv


#Verifica que exista la carpeta venv\Scripts\python.exe:

dir venv\Scripts\python.exe

#3.-Instalar librerias necesarias
#Activa el venv usando el .bat (mas seguro en Windows):

venv\Scripts\activate.bat


#Instala telepot (nos ayudará a conectar con telegram):

pip install telepot


#Verifica las librerias instaladas:

pip list

#4.- Crear el archivo del bot
#En la carpeta bot_telegram  (recordar que en este punto nos encontramos fuera de la carpeta venv), crea un archivo llamado:

bot.py

#Copia este código (reemplaza TU_TOKEN_AQUI por el token de tu bot de Telegram que se obtiene una vez creado el bot con fatherbot):

#------------------------
import telepot
import socket
import time

#AQUI AGREGAR EL TOKEN QUE APARECE EN TU USUARIO DE TELEGRAM, QUE ES el token real que te dio BotFather en Telegram.
TOKEN = "8226041791:AAGdS9ZoskhluU_yHgB_JTuva7fD1ntBqZE"
ADMIN_CHAT_ID = 123456789  # Reemplaza con tu chat_id de Telegram para ver el listado

# Diccionario para almacenar usuarios
# Formato: chat_id -> nombre
usuarios = {}

#obtener informacion del pc o dispositivo conectado
# -------------------
# Funciones
# -------------------
def get_ip():
    try:
        hostname = socket.gethostname()
        ip_local = socket.gethostbyname(hostname)
        return f"🌐 IP local del equipo: {ip_local}"
    except Exception as e:
        return f"Error al obtener IP: {e}"

# -------------------
# Manejo de mensajes
# -------------------
def handle(msg):
    content_type, chat_type, chat_id = telepot.glance(msg)
    
    if content_type != 'text':
        return
    
    text = msg['text']

    # Si el usuario ya inició el registro y estamos esperando su nombre
    if chat_id in usuarios and usuarios[chat_id] is None:
        nombre = text
        usuarios[chat_id] = nombre
        bot.sendMessage(chat_id, f"Encantado de conocerte, {nombre}!")
        return

    # Comando para saludar y registrar nombre
    if text.lower() == "hola":
        usuarios[chat_id] = None  # marcamos que falta el nombre
        bot.sendMessage(chat_id, f"Hola usuario {chat_id}! ¿Cuál es tu nombre?")
        return

    # Comando para obtener IP
    if text == "/get_ip":
        bot.sendMessage(chat_id, get_ip())
        return

    # Comando para ver el listado (solo admin)//FALTA VERIFICAR ESTA PARTE
    if text == "/listado":
        if chat_id != ADMIN_CHAT_ID:
            bot.sendMessage(chat_id, "No tienes permisos para ver el listado de usuarios.")
            return
        if not usuarios:
            bot.sendMessage(chat_id, "No hay usuarios registrados.")
            return
        mensaje = "Usuarios registrados:\n"
        for uid, nombre in usuarios.items():
            if nombre:
                mensaje += f"- {nombre} (chat_id: {uid})\n"
        bot.sendMessage(chat_id, mensaje)
        return

    # Mensaje por defecto
    bot.sendMessage(chat_id, "Escribe 'hola' para registrarte o /get_ip para tu IP.")
    #se puede eliminar lo de ip si no es necesario.
# -------------------
# Inicialización del bot
# -------------------
bot = telepot.Bot(TOKEN)
bot.message_loop(handle)
print("Bot activo. Esperando comandos...")

while True:
    time.sleep(10)
#-------------------------------------------
#Guarda el archivo.
#Verifica con PowerShell:

dir

#Debes ver: bot_ip_wifi.py y venv.

#5.- Crear un .bat para ejecutar el bot fácilmente
#En la misma carpeta (fuera de la carpeta venv), crea un archivo llamado:  iniciar_bot.bat.

copia este contenido en el archivo:

@echo off
REM ------------------------------------------------
REM Activar entorno virtual (funciona con rutas con espacios)
REM ------------------------------------------------
call "%~dp0venv\Scripts\activate.bat"

REM ------------------------------------------------
REM Ejecutar el bot
REM ------------------------------------------------
python "%~dp0bot.py"

REM ------------------------------------------------
REM Mantener la ventana abierta
REM ------------------------------------------------
pause


#6.- Ejecutar el bot automáticamente en la terminal cmd accediendo a la direccion del directorio que contiene los archivos.
se puede acceder usando: iniciar_bot.bat

#Deberías ver:

Bot activo. Esperando comandos...

#y ya estaría funcionando el bot en telegram!!
