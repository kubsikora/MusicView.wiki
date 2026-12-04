# Uruchamianie z terminala

Pliki startowe tworzą środowisko w `.venv`. Możesz też uruchamiać aplikację ręcznie:

```bash
python -m venv .venv
.venv/bin/pip install -r requirements.txt          # Windows: .venv\Scripts\pip
.venv/bin/python musicview.py
```

## Tryby

| `--mode` | Co robi |
|---|---|
| `auto` (domyślny) | `cable`, a gdy brakuje kabla, kreator i podgląd |
| `cable` | dźwięk z kabla → opóźnienie → głośniki |
| `file` | gra plik (mp3/ogg/wav) przez ten sam tor; ustawia się sam przy `--file` |
| `loopback` | podgląd bez opóźnienia: Windows – dźwięk głośników, Linux – monitor głośników, macOS – mikrofon |

## Opcje

| Opcja | Znaczenie |
|---|---|
| `--file utwór.mp3` | tryb pliku (do testów bez kabla) |
| `--delay 3` | opóźnienie w sekundach (domyślnie z `settings.json`, 2 s) |
| `--cable "nazwa"` | nazwa wejścia kabla (domyślnie `CABLE Output` / `BlackHole` / `musicview`) |
| `--out "Słuchawki"` | fragment nazwy wyjścia, na które ma grać opóźniony dźwięk (ma pierwszeństwo przed wyborem z menu) |
| `--gain 0.5` | głośność odtwarzania |
| `--list` | lista urządzeń audio |

Ustawienia z menu (styl, napisy, pasek, opóźnienie, czy kreator był ukończony) zapisują się w `settings.json`.

## Paczka do wysłania

```bash
python make_release.py
```

Tworzy `dist/MusicView.zip`. Pliki `.command` i `.sh` mają w nim ustawione prawo do uruchamiania.

## Testy

```bash
python test/make_test_wav.py test/test.wav   # 14 s: cichy wstęp, drop w 6. sekundzie, 120 BPM
python test/offline_check.py                 # wykrywanie beatów, stóp i dropu bez dźwięku i okna
python musicview.py --file test/test.wav     # podgląd na żywo
```

`MUSICVIEW_BACKEND=sd` wymusza na Windowsie część audio dla macOS i Linuksa (sounddevice), żeby ją sprawdzić
bez Maca. Wymaga `pip install sounddevice`.
