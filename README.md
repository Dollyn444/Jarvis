# Jarvis
Meu primeiro projeto. Quero usar ele como um asistente no meu pc para me ajudar fazendo perguntas para ele e ele me respondendo
ele esta reconhecendo o  comando mas não esta respondendo


import speech_recognition as sr
import pyttsx3

engine = pyttsx3.init()
recognizer = sr.Recognizer()

def falar(texto):
    print("Jarvis:", texto)
    engine.say(texto)
    engine.runAndWait()

def ouvir():
    with sr.Microphone() as source:
        print("Estou ouvindo...")
        audio = recognizer.listen(source)

        try:
            comando = recognizer.recognize_google(audio, language="pt-BR")
            comando = comando.lower()
            print("Você disse:", comando)
            return comando
        except:
            print("Não entendi")
            return ""

falar("Jarvis iniciado")

while True:
    comando = ouvir()

    if comando == "":
        continue

    if "ol" in comando:
        falar("Olá Altamyr, como posso ajudar?")
