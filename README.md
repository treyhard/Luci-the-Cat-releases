# Luci the Cat

Pixel-artowy kocur devon rex, który mieszka na Twoim pulpicie. Chodzi po pasku zadań i oknach, śpi na poduszce, drapie drapak, poluje na kursor, muchy i myszy, zrzuca kubki z półki, skacze po małpim gaju i czasem wychodzi za ekran. Działa na Windows i Linuksie.

![Luci wchodzi, zrzuca kubek z półki, strąca pająka, skacze po małpim gaju i zasypia na poduszce](luci.png)

## Pobieranie

**[Najnowsza wersja →](https://github.com/treyhard/Luci-the-Cat-releases/releases/latest)**

| System | Plik | Uruchomienie |
|---|---|---|
| Windows 10 i 11, 64-bit | `luci-pet.exe` albo `luci-pet-vX.Y.Z-windows.zip` | dwuklik |
| Linux x86_64, X11 i Wayland | `luci-pet-x86_64-linux` albo `luci-pet-vX.Y.Z-x86_64-linux.tar.gz` | `chmod +x`, potem uruchom |

To jeden plik, bez instalatora. Po uruchomieniu kot pojawia się na ekranie, a jego ikona w zasobniku systemowym.

### Windows

Wklej w PowerShell. Polecenia pobiorą najnowszą wersję do `%LOCALAPPDATA%\Programs\LuciPet` i uruchomią Luciego. Uprawnienia administratora nie są potrzebne.

```powershell
$dir = "$env:LOCALAPPDATA\Programs\LuciPet"
New-Item -ItemType Directory -Force $dir | Out-Null
Stop-Process -Name luci-pet -ErrorAction SilentlyContinue
Invoke-WebRequest https://github.com/treyhard/Luci-the-Cat-releases/releases/latest/download/luci-pet.exe -OutFile "$dir\luci-pet.exe"
Unblock-File "$dir\luci-pet.exe"
Start-Process "$dir\luci-pet.exe"
```

Program nie ma płatnego podpisu cyfrowego. Jeśli pobierzesz go przez przeglądarkę, Windows może pokazać okno „System Windows ochronił ten komputer”: kliknij **Więcej informacji → Uruchom mimo to**.

### Linux

```bash
mkdir -p ~/.local/bin
curl -L -o ~/.local/bin/luci-pet https://github.com/treyhard/Luci-the-Cat-releases/releases/latest/download/luci-pet-x86_64-linux
chmod +x ~/.local/bin/luci-pet
~/.local/bin/luci-pet &
```

- **GNOME:** ikona w zasobniku wymaga rozszerzenia AppIndicator. Bez niego Luci działa, ale nie ma menu; zamkniesz go przez `pkill luci-pet`.
- **Wayland:** kot nie chodzi po oknach, nie poluje na kursor i nie chowa się przed pełnym ekranem. Niedostępne pozycje są w menu wyszarzone.
- **Dźwięk:** potrzebny jest `paplay` albo `aplay`.

## Obsługa

| Akcja | Efekt |
|---|---|
| klik na kota | głaskanie (mruczy) |
| przeciągnięcie kota | podniesienie za kark |
| przeciągnięcie kłębka | rzut kłębkiem |
| lewy klik na ikonę | „Zawołaj”: przybiega pod kursor |
| prawy klik na ikonę | menu |
| prawy klik na kota (Windows) | menu |

## Menu

| Grupa | Co w niej jest |
|---|---|
| na wierzchu | schowaj, zawołaj, nakarm, nie przeszkadzać |
| Zabawy | mucha, kłębek, krewetka, telewizor, kocimiętka, bańki, budka dla ptaszków, kropka lasera |
| Goście | pająk, mysz, ogórek |
| Meble | drapak, kuweta, poduszka, okno z ptakami, kartonowe pudło |
| Zachowanie | temperament, kursor, chodzenie po oknach, cisza podczas rozmów, psoty, przerwy |
| Wygląd | umaszczenie, obrys, rozmiar, ekran |
| Dźwięk | dźwięki, głos |
| Program | dzień Luciego, autostart, aktualizacje |

## Psoty

Luci sam wymyśla sobie zajęcia. Każde z nich włączysz i wyłączysz w menu **Zachowanie → Psoty**, a świeżo włączone od razu pokaże.

- **Półka:** z boku ekranu wysuwa się deska z doniczką i kubkiem. Luci patrzy na Ciebie i zrzuca kubek na pasek zadań, a czasem i doniczkę. Rozsypaną ziemię sprzątasz kliknięciem.
- **Małpi gaj:** w losowym miejscu wyskakuje kilka półek z książkami i kwiatkami, za każdym razem w innym układzie. Luci skacze po nich i huśta się na kłębku, aż pęknie sznurek.
- **Goście i rekwizyty:** pająk na nitce, mysz, telewizor, laptop, bańki, szuflada, pudełko po pizzy, w grudniu choinka.
- **Dziwactwa:** pogoń za ogonem, nocne szaleństwo, polowanie na nic, obrażanie się.

## Umaszczenia i obrys

Od lewej: Luci, Rudzielec, Niebieski, Śnieżek, We fraku, Syjam, Krówka. U góry ciemny obrys, na dole jaśniejszy, lepiej widoczny na ciemnym pasku zadań i tapecie.

![Siedem umaszczeń z ciemnym i jaśniejszym obrysem](umaszczenia.png)

## Aktualizacje

Luci raz na dobę sprawdza na GitHubie, czy jest nowa wersja, i pyta, zanim ją zainstaluje. Pobrany plik porównuje z sumą SHA-256. Sprawdzanie wyłączysz w menu **Program**. Aktualizacja wymaga prawa zapisu w folderze programu, więc nie trzymaj go w `Program Files`.

Plik możesz też sprawdzić samodzielnie: porównaj wynik z `SHA256SUMS.txt` z wydania.

```powershell
Get-FileHash "$env:LOCALAPPDATA\Programs\LuciPet\luci-pet.exe" -Algorithm SHA256
```

```bash
sha256sum ~/.local/bin/luci-pet
```

## Prywatność

- Luci łączy się z internetem tylko po to, żeby sprawdzić i pobrać nową wersję z GitHuba.
- Nie czyta klawiatury. Sprawdza jedynie, jak długo komputer jest bezczynny.
- „Cisza podczas rozmów” sprawdza tylko, czy mikrofon albo kamera są w użyciu. Niczego nie nagrywa.

## Odinstalowanie

Wyłącz autostart (menu → Program), zamknij Luciego (menu → Zakończ) i usuń pliki:

| | Windows | Linux |
|---|---|---|
| program | `%LOCALAPPDATA%\Programs\LuciPet` | `~/.local/bin/luci-pet` |
| ustawienia | `%APPDATA%\LuciPet` | `~/.config/LuciPet` |

## Licencja

Program i głos Luciego: [MIT](LICENSE). Miauczenie „innego kota” i mruczenie: Joseph Sardin, [BigSoundBank](https://bigsoundbank.com), CC0.
