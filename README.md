# Luci the Cat

Pixel-artowy kocur devon rex, który mieszka na pulpicie Windows: chodzi po pasku zadań i krawędziach okien, śpi na poduszce, drapie drapak, poluje na kursor, muchy, pająki i myszy, goni kłębek, strąca kubki z półek i czasem wychodzi za ekran.

![Klatki animacji](sprites.png)

## Pobieranie

**[Najnowsza wersja →](https://github.com/treyhard/Luci-the-Cat-releases/releases/latest)**

Pobierz `luci-pet-vX.Y.Z-windows.zip`, rozpakuj i uruchom `luci-pet.exe`. Instalacja nie jest potrzebna — to jeden plik. Kot pojawia się na ekranie, a jego menu jest pod ikoną w zasobniku (prawy klik).

Wymagania: Windows 10 lub 11, 64-bit.

### Ostrzeżenie „System Windows ochronił ten komputer”

Program nie ma płatnego podpisu cyfrowego, więc przy pierwszym uruchomieniu SmartScreen pokaże ostrzeżenie. Kliknij **Więcej informacji → Uruchom mimo to**. Zgodność pobranego pliku sprawdzisz sumą SHA-256 podaną w opisie wydania:

```powershell
Get-FileHash .\luci-pet.exe -Algorithm SHA256
```

## Obsługa

| Akcja | Efekt |
|---|---|
| klik na kota | głaskanie (mruczy) |
| przeciągnięcie kota | podniesienie za kark |
| prawy klik na kota lub ikonę | menu |
| lewy klik na ikonę | „Zawołaj” — przybiega pod kursor |
| przeciągnięcie kłębka | rzut kłębkiem |

W menu: karmienie, mucha, kłębek, pająk, mysz, ogórek, kropka lasera, umaszczenie, temperament, rozmiar, wybór monitora, meble, dźwięki, autostart z Windows.

Ustawienia: `%APPDATA%\LuciPet\settings.ini`. Odinstalowanie: wyłącz autostart w menu, zamknij Luciego i usuń plik exe.

## Licencja

Program: [MIT](LICENSE). Nagrania miauczenia i mruczenia: Joseph Sardin, [BigSoundBank](https://bigsoundbank.com), CC0.
