# Instalacja krok po kroku

Na każdym systemie potrzebne są dwie rzeczy:

1. **Python 3.9 lub nowszy.** Plik startowy sam tworzy prywatne środowisko w folderze `.venv` i instaluje biblioteki
   z `requirements.txt` (numpy, pygame-ce oraz PyAudioWPatch na Windowsie albo sounddevice na macOS i Linuksie).
2. **Wirtualny kabel audio.** Odtwarzacz gra do kabla zamiast na głośniki. Music View odbiera dźwięk z kabla,
   trzyma go w buforze przez czas opóźnienia i dopiero potem puszcza na prawdziwe głośniki.

Po pierwszym uruchomieniu aplikacja otwiera **kreator konfiguracji**. Sprawdza, czy kabel jest zainstalowany,
daje link do pobrania i pokazuje na żywo, czy dźwięk dociera do kabla. Kreator można otworzyć ponownie z menu:
„Konfiguracja dźwięku”.

## Windows

1. Zainstaluj Pythona z [python.org](https://www.python.org/downloads/windows/). W pierwszym oknie instalatora
   zaznacz **„Add python.exe to PATH”**.
2. Kliknij dwukrotnie `Music View (Windows).bat`. Pierwsze uruchomienie trwa ok. minuty, kolejne startują od razu.
3. Kreator poprowadzi przez instalację [VB-CABLE](https://vb-audio.com/Cable/):
   - pobierz ZIP i wypakuj go,
   - uruchom `VBCABLE_Setup_x64` jako administrator i kliknij „Install Driver”,
   - uruchom ponownie komputer.
4. W **Ustawienia → System → Dźwięk → Mikser głośności** ustaw przy Spotify urządzenie wyjściowe
   **CABLE Input (VB-Audio Virtual Cable)**.

Instalator VB-CABLE ustawia czasem kabel jako domyślne wyjście całego Windowsa. Wtedy opóźnione są wszystkie
dźwięki. Jeśli chcesz opóźniać tylko Spotify, ustaw z powrotem głośniki jako domyślne wyjście.

## macOS

1. Zainstaluj Pythona z [python.org](https://www.python.org/downloads/macos/).
2. Kliknij `Music View (macOS).command` **prawym przyciskiem → Otwórz → Otwórz**. To potrzebne tylko za pierwszym
   razem, bo macOS blokuje skrypty pobrane z internetu.
3. Zainstaluj [BlackHole 2ch](https://existential.audio/blackhole/) (plik `.pkg`).
4. W **Ustawienia systemowe → Dźwięk → Wyjście** wybierz **BlackHole 2ch**. Music View sam wybierze Twoje
   głośniki jako wyjście dla opóźnionego dźwięku.

Na Macu nie da się przekierować jednej aplikacji, więc opóźnione są wszystkie dźwięki. Klawisze głośności nie
działają z BlackHole, dlatego głośność reguluj w Spotify. Jeśli kreator zgłasza różne częstotliwości, ustaw
w **Audio MIDI Setup** 48 000 Hz dla głośników i dla BlackHole 2ch. Przy pierwszym odczycie tytułu utworu macOS
zapyta, czy Terminal może sterować Spotify. To potrzebne dla stylu Napis.

## Linux

1. Zainstaluj pakiety, np. na Ubuntu, Debianie i Mincie:
   `sudo apt install python3-venv libportaudio2 pulseaudio-utils pavucontrol playerctl`
   - Fedora: `sudo dnf install portaudio pulseaudio-utils pavucontrol playerctl`
   - Arch: `sudo pacman -S portaudio libpulse pavucontrol playerctl`
2. Uruchom `Music View (Linux).sh`, w menedżerze plików wybierając „Uruchom”. Po pierwszym uruchomieniu
   Music View pojawi się w menu aplikacji.
3. Music View sam tworzy przez `pactl` wirtualne wyjście **MusicView**, które zostaje do restartu komputera.
4. W **pavucontrol → Odtwarzanie** ustaw przy Spotify wyjście **MusicView**.

Działa z PulseAudio i z PipeWire (przez `pipewire-pulse`). Tytuł utworu jest odczytywany przez `playerctl`.

## Po zamknięciu Music View

Spotify dalej gra do kabla, więc nic nie słychać. Przełącz je z powrotem na głośniki w tym samym miejscu,
w którym był ustawiony kabel.
