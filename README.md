# Lis pod ziemią: szychta w Guido

Trudna skradanka 2D w jednym pliku `index.html` (Canvas i czysty JavaScript, bez budowania i zewnętrznych zasobów).

Gra: https://nobodymichael.github.io/andor/

Polska lat 80., historia alternatywna. Kurier Tadek Lis udaje kopalnianego elektryka i zjeżdża do Guido w Zabrzu, żeby zniszczyć tajny podsłuch. Zniszcz 3 szafy, znajdź klucz do krat, podłóż ładunek w centrali i ucieknij szolą. Fabuła i postacie są zmyślone, kopalnia istnieje naprawdę. Gra nie jest związana z muzeum.

| Klawisz | Działanie |
| --- | --- |
| WASD / strzałki | ruch |
| Shift | bieg (słychać go) |
| E | robota przy szafie i centrali, odłączanie lamp, kryjówki |
| L | lampka Tadka |
| Q | użyj wybranej rzeczy |
| 1, 2, 3 / kółko myszy | wybierz pył, nakrętkę albo tabakę |
| I / Tab | plecak (gra stoi) |
| F | gwizd: przytrzymaj, wyceluj ruchem, puść |
| P / M / R | pauza / dźwięk / od nowa |
| O | mniej lub więcej efektów |
| X | przerwij minigrę |

Na telefonie: ruch lewym kciukiem, przyciski po prawej. Rzecz pod Q wybierasz dotknięciem paska albo w plecaku. Gwizd: przeciągnij przycisk w wybraną stronę i puść.

Echo gwizdu wraca z wybranego kierunku i tam idzie warta. Kto stoi tuż obok Tadka, przyjdzie prosto do niego. Gwizd odnawia się 8 sekund.

Gra czeka na przycisk Graj (przeglądarka wpuszcza dźwięk dopiero po dotknięciu). Potem samo rusza intro, a po nim szychta. Intro można pominąć.

Psy idą po świeżym tropie. Znajdźki leżą za każdym razem gdzie indziej.

Mapa, trasy warty i trudność są na początku skryptu: `MAP`, `ROUTES`, `CFG`, `KIND`, `LOOT`, `FACTS`.

Źródła faktów o kopalni: [Szlak Zabytków Techniki](https://www.zabytkitechniki.pl/culturalheritage/15656/kopalnia-guido), [Dioblina](https://www.dioblina.eu/Zabytkowa_Kopalnia_Wegla_Kamiennego_Guido), [Showcaves](https://www.showcaves.com/english/pl/mines/Guido.html), [Podróże starszego pana](https://podrozestarszegopana.radom.pl/guido/index.html).

## Dźwięk

Wszystkie dźwięki powstają w kodzie (Web Audio), bez plików. Ruszają po pierwszym dotknięciu albo naciśnięciu klawisza. Głośnik w rogu ekranu lub klawisz M wycisza grę.

## Minigry

- Szafa z przewodami: prześledź żywy przewód przez splot i przetnij właściwy koniec.
- Szafa z nadajnikiem: dopasuj swoją falę do bursztynowej i zewrzyj obwód.
- Szafa z taśmami: naciśnij E, gdy czerwony znacznik mija zielone pole przy ostrzu.
- Centrala: utrzymaj drżącą żerdź w ruchomym zielonym polu, aż ładunek siądzie.
- Przy maszynie świat zwalnia dwudziestokrotnie, ale błąd słychać, a w czasie pościgu nie da się pracować. Pyrlik (znajdźka) skraca robotę.

## Światło

W mroku warta widzi tylko z bliska. Lampy można gasić, ale wartownik przyjdzie je zapalić. Lampka Tadka pomaga widzieć i zdradza go z daleka. Światło, cienie i odbicia liczy shader WebGL, a bez WebGL działa prostsze światło 2D. Lampy świecą równo, tylko jedna zepsuta czasem powoli przygasa. Ustawienie „mniej efektów” wyłącza wstrząsy i osłabia kurz oraz odbicia.

## Stroje

Postacie są własne, a fakty o ubiorze pochodzą z tych źródeł:

- Kolor hełmu mówił, kto czym się zajmuje: brązowy górnik, zielony elektryk, żółty transport, biały dozór, czerwony nowo przyjęty. Wśród wydawanej odzieży były bluzy i gumiaki: [Izba Tradycji kopalni Chwałowice](https://nettg.pl/izba-tradycji-kopalni-chwalowice-skarby-wyciagniete-z-poziomu-700). Źródło nie podaje, od kiedy obowiązywały te kolory.
- Lampa nahełmna Rc-12 (lata 60.–90.) i aparat ucieczkowy AU-9 (lata 70.–80.): [katalog Starej Kopalni w Wałbrzychu](https://starakopalnia.pl/wp-content/uploads/2018/01/SK_KATALOG-KOLEKCJONERZY-PRZESZLOSCI-_katalog.pdf).
- Akumulator przy pasku i pomarańczowy aparat ucieczkowy, 1987–1989: [wspomnienia z kopalni Morcinek](https://kwkmorcinek.info/wspomnienia-z-morcinka/).
- Granatowy mundur, uszanka, płaszcz zimowy, stalowa koszula z krawatem i czarne buty straży: [Straż Przemysłowa](https://pl.wikipedia.org/wiki/Stra%C5%BC_Przemys%C5%82owa).

Golf, ogrodniczki i zwój kabla na ramieniu Tadka to nasz pomysł, bez potwierdzenia w tych źródłach. Biały hełm przy płaszczu straży też jest zmyślony. Gra nie używa prawdziwych odznak ani znaków.
