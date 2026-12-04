# Jak to działa

```
odtwarzacz ─► wirtualny kabel ─► bufor kołowy (40 s) ─┬─► odczyt opóźniony o 2 s ─► głośniki
                                                       └─► analiza na bieżąco ─► wizualizacja „teraz”
```

## Opóźnienie

Dźwięk z kabla trafia do bufora kołowego. Wyjście czyta z niego próbki sprzed `delay` sekund (domyślnie 2 s,
zmiana strzałkami albo w menu). Wszystko, co leży w buforze między „teraz” a najnowszą próbką, jest już
przeanalizowane, ale jeszcze niesłyszane. To jest **wgląd w przyszłość**, z którego korzystają style.

Kabel i karta dźwiękowa mają osobne zegary, które powoli się rozjeżdżają. Silnik pilnuje, żeby w buforze
było zawsze ok. `delay` sekund:

- przy małym odchyleniu (ponad 30 ms) lekko przyspiesza albo zwalnia odtwarzanie, o 2 próbki na blok, czego nie słychać,
- przy dużym odchyleniu (ponad 250 ms) przeskakuje (licznik `resync` w napisach na ekranie).

Moment „teraz” dla obrazu to pozycja odczytu pomniejszona o opóźnienie wyjścia karty dźwiękowej, więc obraz
trafia w to, co faktycznie słychać z głośników.

## Analiza

Co 1024 próbki (ok. 21 ms przy 48 kHz) liczona jest FFT z okna 2048 próbek. Wyniki:

- **64 pasma** w skali logarytmicznej (35 Hz – 16 kHz), znormalizowane do 0–1,
- **głośność** (RMS) i **bas** (pasma poniżej 160 Hz),
- **spectral flux**: suma wzrostów energii w pasmach między kolejnymi krokami, osobno dla całego pasma i dla basu.

## Wykrywanie uderzeń

Zwykły wizualizer musi decydować natychmiast, więc reaguje z opóźnieniem albo myli się na szumie. Music View ma
przyszłość w buforze, więc ocenia każdy krok, patrząc **±16 kroków (ok. 0,35 s) w obie strony**:

- **uderzenie (onset):** flux jest lokalnym maksimum w oknie ±4 kroków i przekracza 1,5 × średnia z okna + próg,
- **stopa (kick):** to samo dla fluxu z basu, a do tego bas musi być naprawdę głośny i od poprzedniej stopy musi
  minąć co najmniej 0,2 s. Dzięki temu hi-haty nie są brane za stopę.

Na sztucznym utworze testowym uderzenia są trafiane z dokładnością ok. 10 ms.

## Wykrywanie dropu

Głośność jest wygładzana oknem 0,3 s. Drop to pierwsze miejsce w przyszłości, gdzie wygładzona głośność jest
co najmniej **2× większa** niż średnia z ostatnich 2,5 s. Moment uderzenia jest doprecyzowany do największego skoku
surowej głośności w pobliżu. Style dostają odliczanie `t_drop` i narastanie `build` (0 → 1), a w chwili dropu
zdarzenie `drop_hit`. Po dropie przez 4 s nie jest szukany kolejny.

## Tytuł utworu

Tytuł ze Spotify (dla stylu Napis) jest odczytywany co 0,5 s i opóźniany o tyle samo co dźwięk, więc zmienia się
razem z utworem, a nie 2 s przed nim:

- Windows: z tytułu okna,
- macOS: przez AppleScript,
- Linux: przez `playerctl`.

## Budowa kodu

| Plik | Zawartość |
|---|---|
| `musicview.py` | silnik (bufor, opóźnienie), analiza, menu, kreator, pętla główna |
| `audio_backend.py` | część zależna od systemu: urządzenia, strumienie, kabel na danym OS |
| `styles.py` | style wizualizacji |
| `nowplaying.py` | tytuł utworu ze Spotify |
