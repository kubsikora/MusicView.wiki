# Style wizualizacji

Styl wybierasz w menu (lewa krawędź okna) albo klawiszami `1`–`7`.

| # | Styl | Co robi | Co bierze z przyszłości |
|---|---|---|---|
| 1 | **Pierścień** | kołowe spektrum, cząsteczki na beatach | pierścienie lecą do środka i trafiają w okrąg dokładnie na beat; odliczanie „DROP za X s” |
| 2 | **Linia** | linia wygina się od dźwięku i rozwarstwia przy głośnych momentach | linia „napina się” tuż przed stopą |
| 3 | **Amplituner** | 32 słupki z diod jak w hi-fi, opadające szczyty | (klasyczny, reaguje na „teraz”) |
| 4 | **Stroboskop** | czarny ekran błyska na biało na stopę | błysk co do milisekundy, dłuższy na dropie |
| 5 | **Galaktyka** | 9000 gwiazd w spiralnej galaktyce | galaktyka wciąga się przed stopą, eksploduje na dropie |
| 6 | **Ciecz** | plamy jak w lampie lava | plamy zbierają się w środku przed dropem i rozpryskują na nim |
| 7 | **Napis** | tytuł utworu słowo po słowie | litery kurczą się przed beatem, rozsypują się na dropie |

Uwaga do Stroboskopu: mocne miganie może być męczące, a u osób wrażliwych na światło szkodliwe.

## Własny styl

Styl to klasa w `styles.py` z nazwą `NAME` i metodą `draw(scr, rect, c)`, dopisana do listy `STYLES`.
Menu i skróty klawiszowe dodają ją same. Co klatkę styl dostaje obiekt `c` z gotową analizą:

| Pole | Znaczenie |
|---|---|
| `c.bands` | 64 pasma 0–1 dla tego, co słychać teraz |
| `c.bass`, `c.rms`, `c.centroid` | bas, głośność, „jasność” brzmienia |
| `c.hits`, `c.kicks` | uderzenia i stopy, które właśnie zabrzmiały (lista sił) |
| `c.upcoming`, `c.upcoming_kicks` | `[(za_ile_sekund, siła), …]` z przyszłości |
| `c.t_drop`, `c.build`, `c.drop_hit` | odliczanie do dropu, narastanie 0–1, chwila dropu |
| `c.ahead_s` | ile sekund przyszłości jest znane |
| `c.title` | tytuł utworu |
| `c.show_text` | czy wolno rysować napisy |
| `c.t`, `c.dt` | czas i długość klatki |

Najprostszy przykład, ekran, który na każdą stopę robi się biały i powoli gaśnie:

```python
class FlashStyle(Style):
    NAME = "Błysk"

    def __init__(self, pg):
        super().__init__(pg)
        self.v = 0.0

    def draw(self, scr, rect, c):
        if c.kicks:
            self.v = 1.0
        self.v *= 0.9
        g = int(255 * self.v)
        scr.fill((g, g, g), rect)
```
