By używać API na czacie poprzez bota [StreamElements](https://streamelements.com), należy utworzyć własną komendę która wyśle zapytanie do API.

Można to zrobić na dwa sposoby:
- [Poprzez czat (najszybciej)](#dodawanie-komendy-przez-czat)
- [Poprzez panel](#dodawanie-komendy-przez-panel)

# Dodawanie komendy przez czat
Wejdź na swój czat i wpisz tą komendę:
```
!cmd add elo @${sender}, Statystyki gracza ${pathescape ${1} | <Twój nick z FACEIT>}: $(customapi. 'fc.mxgic1337.xyz/stats/${pathescape ${1} | <Twój nick z FACEIT>}')
```
> [!NOTE]  
> Pamiętaj by zamienić **<Twój nick z FACEIT>** na swój nick z FACEIT.

# Dodawanie komendy przez panel
Wejdź do panelu StreamElements po czym kliknij [Chatbot > Chat commands > Custom commands](https://streamelements.com/dashboard/bot/commands/custom).
W polu **Response type** wpisz to:
```
@${sender}, Statystyki gracza ${pathescape ${1} | <Twój nick z FACEIT>}: $(customapi. 'fc.mxgic1337.xyz/stats/${pathescape ${1} | <Twój nick z FACEIT>}'
```

> [!NOTE]  
> Pamiętaj by zamienić **<Twój nick z FACEIT>** na swój nick z FACEIT.

![Zrzut ekranu z panelu](https://i.imgur.com/qGOJakZ.png)