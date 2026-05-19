PI. Programación de una aplicación con el lenguaje Python y API de Twitter
Aquí tienes un ejemplo completo, seguro y funcional de cómo programar una aplicación en Python que use la API de Twitter (ahora llamada X API) para leer tweets y publicar contenido, utilizando la librería Tweepy.

⚠️ Requisitos previos

Tener una cuenta de desarrollador en developer.twitter.com
Crear un Proyecto y App para obtener las claves:
API_KEY
API_SECRET
ACCESS_TOKEN
ACCESS_TOKEN_SECRET
Instalar Tweepy:
Bash

Copiar código
pip install tweepy
Código en Python
Python

Copiar código
import tweepy
import sys

# ==============================
# CONFIGURACIÓN DE CREDENCIALES
# ==============================
API_KEY = "TU_API_KEY"
API_SECRET = "TU_API_SECRET"
ACCESS_TOKEN = "TU_ACCESS_TOKEN"
ACCESS_TOKEN_SECRET = "TU_ACCESS_TOKEN_SECRET"

def autenticar_twitter():
    """Autentica la conexión con la API de Twitter usando Tweepy."""
    try:
        auth = tweepy.OAuth1UserHandler(API_KEY, API_SECRET, ACCESS_TOKEN, ACCESS_TOKEN_SECRET)
        api = tweepy.API(auth, wait_on_rate_limit=True)
        api.verify_credentials()
        print("✅ Autenticación exitosa")
        return api
    except tweepy.TweepyException as e:
        print(f"❌ Error de autenticación: {e}")
        sys.exit(1)

def publicar_tweet(api, mensaje):
    """Publica un tweet."""
    if not mensaje or len(mensaje) > 280:
        print("❌ El mensaje no puede estar vacío y debe tener máximo 280 caracteres.")
        return
    try:
        api.update_status(mensaje)
        print("✅ Tweet publicado correctamente")
    except tweepy.TweepyException as e:
        print(f"❌ Error al publicar tweet: {e}")

def leer_tweets(api, usuario, cantidad=5):
    """Lee los últimos tweets de un usuario."""
    try:
        tweets = api.user_timeline(screen_name=usuario, count=cantidad, tweet_mode="extended")
        for i, tweet in enumerate(tweets, start=1):
            print(f"{i}. {tweet.full_text}\n{'-'*50}")
    except tweepy.TweepyException as e:
        print(f"❌ Error al leer tweets: {e}")

if __name__ == "__main__":
    api = autenticar_twitter()

    # Ejemplo: publicar un tweet
    publicar_tweet(api, "Hola Twitter desde Python con Tweepy 🚀")

    # Ejemplo: leer tweets de un usuario
    leer_tweets(api, usuario="TwitterDev", cantidad=3)
Explicación
Autenticación:
Se usa OAuth1UserHandler para conectar con la API usando tus credenciales.
Publicar tweets:
La función publicar_tweet valida que el mensaje no esté vacío y no supere 280 caracteres.
Leer tweets:
user_timeline obtiene los últimos tweets de un usuario específico.
Manejo de errores:
Se capturan excepciones de Tweepy para evitar que el programa se detenga por fallos de conexión o credenciales.
Posibles mejoras
Usar Twitter API v2 con tweepy.Client para acceder a más datos estructurados.
Programar un bot automático que responda a menciones.
Guardar tweets en una base de datos para análisis posterior
