# Lis pod ziemią: szychta w Guido

Trudna skradanka 2D w jednym pliku `index.html` (Canvas i czysty JavaScript, bez budowania i zewnętrznych zasobów).

Gra: https://nobodymichael.github.io/andor/

Polska lat 80., historia alternatywna. Kurier Tadek Lis zjeżdża do kopalni Guido w Zabrzu, żeby zniszczyć tajny podsłuch. Zniszcz 3 szafy, znajdź klucz do krat, podłóż ładunek w centrali i ucieknij szolą. Fabuła i postacie są zmyślone, kopalnia istnieje naprawdę. Gra nie jest związana z muzeum.

| Klawisz | Działanie |
| --- | --- |
| WASD / strzałki | ruch |
| Shift | bieg (słychać go) |
| E (przytrzymaj) | niszczenie szaf, podkładanie ładunku |
| Q / F / T | pył, nakrętka, tabaka |
| P / M / R | pauza / dźwięk / od nowa |

Na telefonie: ruch lewym kciukiem, przyciski po prawej.

Psy idą po świeżym tropie. Znajdźki leżą za każdym razem gdzie indziej.

Mapa, trasy warty i trudność są na początku skryptu: `MAP`, `ROUTES`, `CFG`, `KIND`, `LOOT`, `FACTS`.

Źródła faktów o kopalni: [Szlak Zabytków Techniki](https://www.zabytkitechniki.pl/culturalheritage/15656/kopalnia-guido), [Dioblina](https://www.dioblina.eu/Zabytkowa_Kopalnia_Wegla_Kamiennego_Guido), [Showcaves](https://www.showcaves.com/english/pl/mines/Guido.html), [Podróże starszego pana](https://podrozestarszegopana.radom.pl/guido/index.html).

## Dźwięk

Wszystkie dźwięki powstają w kodzie (Web Audio), bez plików. Ruszają po pierwszym dotknięciu albo naciśnięciu klawisza. Głośnik w rogu ekranu lub klawisz M wycisza grę.

## Minigry

- Szafa podsłuchu: naciśnij E, gdy czerwony znacznik mija zielone pole przy ostrzu. Szpule zmieniają się po każdym cięciu.
- Centrala: utrzymaj drżącą żerdź w ruchomym zielonym polu, aż ładunek siądzie.
- Warta chodzi dalej, a błąd słychać. Odejście przerywa robotę.
