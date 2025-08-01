import discord
import random 

def gen_pass(pass_length):
    elements = "+-/*!&$#?=@<>"
    password = ""

    for i in range(pass_length):
        password += random.choice(elements)

    return password

intents = discord.Intents.default()

intents.message_content = True

client = discord.Client(intents=intents)

@client.event
async def on_ready():
    print(f"Hemos iniciado sesion como {client.user}")

@client.event
async def on_message(message):
    if message.author == client.user:
        return
    if message.content.startswith("hola"):
        await message.channel.send("¡Hola!, ¿Como has estado?")
    elif message.content.startswith("bien, ¿y tu?"):
        await message.channel.send("No se, soy un bot, no has programado como deberia sentirme")
    elif message.content.startswith("bot saca el vicio"):
        await message.channel.send("Tiki saca las motas")
    elif message.content.startswith('pasa tarjeta'):
        await message.channel.send("no tengo plata")
    elif message.content.startswith("pass"):
        await message.channel.send("Tu contraseña es: "+ gen_pass(10))
    else:
        await message.channel.send("¿Que layos dijo?")

client.run("MTM5MjY1MTI2MjA3OTc5NTIzMQ.G3d8SB.aOeTlmFEbHy94FeZC7RQ5basMaP4B4oVkWxOwk")
