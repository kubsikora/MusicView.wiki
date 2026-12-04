# Rozwiązywanie problemów

**Nic nie słychać, gdy Music View jest włączony.**
Odtwarzacz nie gra do kabla albo kabel nie dostaje dźwięku. Otwórz menu → „Konfiguracja dźwięku”. Wskaźnik
„Sygnał w kablu” pokaże na żywo, czy dźwięk dociera. Jeśli przez 6 s jest cisza, na dole ekranu pojawi się
podpowiedź.

**Nic nie słychać po zamknięciu Music View.**
Spotify (albo cały system na Macu) dalej gra do kabla. Przełącz wyjście z powrotem na głośniki.

**Muzyka gra z głośników laptopa, a nie z telewizora (HDMI) albo głośnika Bluetooth.**
Music View sam wybiera, na czym grać opóźniony dźwięk. Gdy domyślnym wyjściem systemu jest kabel, bierze
pierwsze inne urządzenie, czyli często głośniki laptopa. Otwórz menu → sekcja „Dźwięk” → kliknij nazwę
głośników („zmień”) i wybierz telewizor. Wybór zostaje zapamiętany. Jeśli telewizora nie ma na liście, włącz go i
kliknij „Odśwież listę”. Gdy zapamiętane urządzenie jest odłączone, Music View gra na domyślnym i pokazuje
o tym podpowiedź na dole ekranu.

**Opóźnione są wszystkie dźwięki, nie tylko Spotify.**
Kabel jest domyślnym wyjściem systemu. Na Windowsie i Linuksie ustaw głośniki jako domyślne, a kabel tylko dla
Spotify. Na macOS tak działa system: zawsze opóźniony jest cały dźwięk.

**Kreator: „Jeszcze jedno ustawienie” (różne częstotliwości).**
Kabel i głośniki muszą mieć tę samą częstotliwość, najlepiej 48 000 Hz:

- Windows: `mmsys.cpl` → urządzenie → Zaawansowane,
- macOS: Audio MIDI Setup.

Częstotliwość musi się zgadzać z urządzeniem, na którym gra muzyka. Po przełączeniu na telewizor kreator może
poprosić o to ustawienie jeszcze raz, już dla telewizora.

**Kreator nie widzi kabla zaraz po instalacji.**
Uruchom ponownie komputer. Sterowniki audio są ładowane przy starcie systemu.

**Windows: plik `.bat` mówi, że nie ma Pythona.**
Zainstaluj Pythona z python.org z zaznaczonym „Add python.exe to PATH”. Alias ze Sklepu Microsoft nie wystarcza.

**macOS: „nie można otworzyć, bo pochodzi od niezidentyfikowanego dewelopera”.**
Kliknij plik prawym przyciskiem → Otwórz → Otwórz. To potrzebne tylko raz.

**macOS i Linux: plik nie chce się uruchomić.**
W folderze aplikacji wpisz w terminalu `chmod +x Music*`.

**Linux: „Brakuje biblioteki PortAudio” albo kreator nie widzi PulseAudio.**
Zainstaluj `libportaudio2` i `pulseaudio-utils` (szczegóły w [[Instalacja krok po kroku|Instalacja-krok-po-kroku]]).

**Styl Napis pokazuje „MUSIC VIEW” zamiast tytułu.**
Spotify musi akurat grać (na pauzie tytułu nie ma). Na Linuksie potrzebny jest `playerctl`, a na macOS zgoda
na sterowanie Spotify (Ustawienia systemowe → Prywatność → Automatyzacja).

**Aplikacja się zamknęła z komunikatem o błędzie.**
Szczegóły są w pliku `musicview-error.log` w folderze aplikacji. Dołącz go do zgłoszenia w
[Issues](https://github.com/kubsikora/MusicView/issues).

**Niski fps.**
Najcięższe są Galaktyka i Ciecz. Pomaga wyłączenie paska przyszłości (`T`) albo mniejsze okno.
