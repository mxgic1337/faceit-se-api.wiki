By używać API na czacie poprzez bota [StreamElements](https://streamelements.com), należy utworzyć własną komendę która wyśle zapytanie do API.

Można to zrobić na dwa sposoby:
- [Poprzez czat (najszybciej)](#dodawanie-komendy-przez-czat)
- [Poprzez panel](#dodawanie-komendy-przez-panel)


***


# Dodawanie komendy przez czat

> [!NOTE]  
> Jeżeli dodajesz tą komendę jako moderator, komenda !command musi mieć ustawione uprawnienia na Moderator. (Domyślnie uprawnienia są ustawione na Super Moderator)

Wejdź na swój czat i wpisz tą komendę:
```
!cmd add elo @${sender}, Statystyki gracza ${pathescape ${1} | <Twój nick z FACEIT>}: $(customapi. 'fc.mxgic1337.xyz/stats/${pathescape ${1} | <Twój nick z FACEIT>}')
```
> [!NOTE]  
> Pamiętaj by zamienić **<Twój nick z FACEIT>** na swój nick z FACEIT.

# Dodawanie komendy przez panel
Wejdź do panelu StreamElements po czym kliknij [Chatbot > Chat commands > Custom commands](https://streamelements.com/dashboard/bot/commands/custom) i utwórz nową komendę. W polu **Response type** wpisz:
```
@${sender}, Statystyki gracza ${pathescape ${1} | <Twój nick z FACEIT>}: $(customapi. 'fc.mxgic1337.xyz/stats/${pathescape ${1} | <Twój nick z FACEIT>}'
```

> [!NOTE]  
> Pamiętaj by zamienić **<Twój nick z FACEIT>** na swój nick z FACEIT.

![Zrzut ekranu z panelu](https://i.imgur.com/qGOJakZ.png)

# Zmiana formatu wiadomości

## Konfiguracja
Jeżeli chcesz zmienić format wiadomości, możesz to zrobić dodając parametr `format`.

Przykładowo, jeżeli chcesz ustawić by wiadomość wyglądała tak: `Poziom 4, 1000 ELO, Wygrane: 0, Przegrane: 0`, to do końca adresu dodajemy parametr `?format=Poziom $lvl, $elo ELO, Wygrane: $wins, Przegrane: $losses`.

```
Statystyki gracza ${pathescape ${1} | <Twój nick z FACEIT>}: $(customapi. 'fc.mxgic1337.xyz/stats/${pathescape ${1} | <Twój nick z FACEIT>}?format=Poziom $lvl, $elo ELO, Wygrane: $wins, Przegrane: $losses')
```

## Dostępne zmienne
- **$elo** - Punkty ELO gracza
- **$lvl** - Poziom FACEIT gracza
- **$diff** - Różnica ELO gracza (zdobyte/stracone elo)
- **$wins** - Wygrane mecze
- **$losses** - Przegrane mecze

> [!IMPORTANT]  
> Dane meczów są "z tego dnia", to znaczy że po północy mecze się resetują. API zbiera maksymalnie 100 meczów.

> [!NOTE]  
> Jeżeli mecz rozpocznie się jednego dnia a skończy drugiego, to nie doliczy się on do bilansu.