# 🚲 Rowery i piesi w iD

**Najnowsza wersja: <!--w-->0.1.27<!--/w-->** · <!--d-->2026-12-06<!--/d-->

## [⬇️ POBIERZ WTYCZKĘ (wersja <!--w-->0.1.27<!--/w-->, zip)](https://raw.githubusercontent.com/VoyteckPL/rowery-i-piesi-w-id/main/pobierz/rowery-w-id.zip?v=0.1.27)

Potem: rozpakuj → `chrome://extensions` → Tryb dewelopera → Załaduj rozpakowane ([instrukcja z obrazkami niżej](#instalacja-w-chrome--edge-krok-po-kroku)).

Wtyczka do przeglądarki (Chrome, Edge, Firefox) dla edytora **iD** na openstreetmap.org. Pokazuje na żywo, w rzeczywistej szerokości, to, co zmapowano: drogi z pasami ruchu (także autostrady i ekspresowe z łącznicami), **drogi dla rowerów, chodniki, ciągi pieszo-rowerowe, pasy rowerowe, przejścia dla pieszych i przejazdy dla rowerzystów**. Zaznaczasz drogę w iD, a obok otwiera się okno, w którym zmienisz rodzaj, strony DDR i chodnika, szerokość, nawierzchnię i oznakowanie przejścia.

> ⚠️ **To wersja testowa 0.1.** Może mieć błędy, a niektóre skrzyżowania mogą wyglądać dziwnie. Jeśli coś jest nie tak, [zgłoś problem](../../issues/new/choose) i dołącz **zrzut ekranu** oraz **link do miejsca w OSM**. Każde zgłoszenie pomaga.

![Wtyczka w edytorze iD](img/5-id.png)

## Pobierz

**[⬇️ rowery-w-id.zip](https://raw.githubusercontent.com/VoyteckPL/rowery-i-piesi-w-id/main/pobierz/rowery-w-id.zip?v=0.1.27)** – plik pobierze się od razu.

## Instalacja w Chrome / Edge (krok po kroku)

1. **Rozpakuj** pobrany zip (prawy klik → „Wyodrębnij wszystkie…”). Powstanie folder `rowery-w-id`. Zostaw go w stałym miejscu, bo przeglądarka czyta wtyczkę z tego folderu.
2. Wpisz w pasku adresu **`chrome://extensions`** (w Edge: `edge://extensions`) i włącz **Tryb dewelopera** w prawym górnym rogu.

   ![Tryb dewelopera](img/2-tryb.png)
3. Kliknij **Załaduj rozpakowane** i wskaż folder `rowery-w-id` (ten, w którym jest plik `manifest.json`).

   ![Załaduj rozpakowane](img/3-zaladuj.png)
4. Wtyczka pojawi się na liście. Gotowe.

   ![Wtyczka zainstalowana](img/4-gotowe.png)
5. Otwórz edytor iD (openstreetmap.org → **Edytuj**) albo odśwież go (F5). W górnym pasku iD pojawi się przełącznik **🚲 Rowery i piesi**.

   ![Przełącznik w górnym pasku iD](img/6-pasek.png)

### Firefox
Wpisz `about:debugging#/runtime/this-firefox` → **Załaduj tymczasowy dodatek…** → wskaż plik `manifest.json` w rozpakowanym folderze. Firefox usuwa taki dodatek po zamknięciu przeglądarki, więc po restarcie trzeba go załadować znowu.

### Aktualizacja
Pobierz nowy zip, rozpakuj go w miejsce starego folderu, a potem na `chrome://extensions` kliknij ⟳ przy wtyczce i odśwież iD.

## Jak używać
- Przybliż mapę do poziomu 18 lub bliżej – wcześniej wtyczka nic nie rysuje (żeby nie obciążać komputera).
- **Zaznacz drogę w iD** (klik w linię). W lewym dolnym rogu mapy otworzy się okno drogi:

  ![Okno drogi](img/7-okno.png)
  - **Rodzaj**: chodnik, DDR, ciąg pieszo-rowerowy (wspólny / rozdzielony), przejście, przejazd, przejście z przejazdem.
  - **Strony**: po której stronie jest DDR, a po której chodnik (podgląd po zamianie).
  - **Szerokość i nawierzchnia** każdej części.
  - **Przejścia i przejazdy**: oznakowanie (zebra…), sygnalizacja.
- Każda zmiana w oknie to zwykła edycja w iD: działa **Cofnij** (Ctrl+Z), a zmiany wysyłasz do OSM sam przyciskiem **Zapisz**. Wtyczka nic nie wysyła sama.
- ☰ (prawy górny róg mapy) to menu warstw: asfalt, krawędzie, linie, oznakowanie, elementy skrzyżowań, DDR i chodniki, linie i punkty OSM, osie pasów.
- Pasek w górnym pasku iD (same ikony):
  - 🚲 włącza / wyłącza wtyczkę, suwak obok ustawia przezroczystość asfaltu,
  - ▦ tekstury nawierzchni (kostka, płyty, żwir…) – domyślnie wyłączone, bo przy wielu drogach obciążają komputer,
  - 🛣 pokazuje w iD tylko drogi samochodowe, serwisowe i chodniki, jako cienkie kreski (drugi klik przywraca wszystko),
  - ◌ chowa wszystkie obiekty iD, żeby zobaczyć sam render.
- Wskazówka: klawisz **W** w iD przełącza cienkie linie (tryb szkieletowy), wtedy lepiej widać to, co rysuje wtyczka.

## Zmiany
- **0.1.27** – małe strzałki kierunku na pasach rowerowych, rower P-23 na pasach w jezdni
- **0.1.26** – koniec pasa rowerowego w skrzyżowaniu podłączony do jezdni, bez pola wyłączenia.
- **0.1.25** – linia zatrzymania w miejscu punktu sygnalizacji / znaku z OSM, strzałki przed nią.
- **0.1.24** – sierżanty bez nachodzenia na strzałki, bliżej początku linii.
- **0.1.23** – DDR łączy się w obu kierunkach z pasem z sierżantami pod prąd.
- **0.1.22** – droga rowerowa jedno- / dwukierunkowa w oknie, szerokość z width, sierżanty w obie strony, poprawki przejazdów.
- **0.1.21** – sierżanty pod prąd przy oneway:bicycle=no (tylko jeden kierunek).
- **0.1.20** – sierżanty na wybranym pasie (cycleway:lanes=…|shared_lane|…), pod prąd, gęściej; kontraruch rowerów (oneway:bicycle=no).
- **0.1.19** – sierżant P-27: rower w poprzek pasa, strzałki w kierunku jazdy.
- **0.1.18** – zebra P-10 tak szeroka jak chodnik przejścia (nie nachodzi na linie zatrzymania).
- **0.1.17** – sierżanty P-27 (cycleway=shared_lane), droga rowerowa nie łączy się z pasem po drugiej stronie jezdni, znacznik osi nad przekrojem.
- **0.1.16** – przezroczystość asfaltu znowu suwakiem.
- **0.1.15** – koniec pasa rowerowego w jezdni ucięty prosto, pas rowerowy przez skrzyżowanie cały czerwony, rondo z drogi rowerowej, wróciły symbole rowerów i pieszych, pola z + / − zamiast suwaków, bez osi pasów.
- **0.1.14** – wyraźnie widać, co wybrane (Strony, Rodzaj, rodzaj pasa): wybrane z ramką i ✓, reszta wyszarzona.
- **0.1.13** – czytelne przyciski rodzaju pasa (BUS, rower, pieszy) w ciemnym stylu.
- **0.1.12** – ciemny styl jak iD, kafle pasów z tłem i ramką, pasy rowerowe oznaczone (kraw. / lanes) i zapisywane tym samym sposobem, prostsze Strony, oznakowanie przejścia osobno dla pieszych i rowerów.
- **0.1.11** – liczenie w tle działa też na openstreetmap.org/edit, bez przesunięcia warstw po zoomie, przejścia bez ciemnego tła.
- **0.1.10** – obraz z liczenia w tle zawsze w swoim miejscu (bez przesunięcia po zoomie).
- **0.1.9** – pas rowerowy i cały przekrój jezdni z okna zapisuje się w tagach, po zoomie bez starego rozmazanego obrazu.
- **0.1.8** – liczenie i rysowanie w tle (iD nie staje przy zoomie), liczba pasów z okna zapisuje się w tagach lanes, bez żółtych podświetleń.
- **0.1.7** – przesuwanie i zoom zawsze jednym gotowym obrazem (nowy render podmienia go po cichu), bez krawędzi i granicy skrzyżowania.
- **0.1.6** – płynne przesuwanie i zoom: render składany w jeden gotowy obraz, który jedzie razem z mapą; liczenie sceny dopiero, gdy mapa stoi.
- **0.1.5** – płynne przesuwanie i zoom (warstwa jedzie razem z mapą, przerysowanie po zatrzymaniu, bez przeskakiwania), szybsze rysowanie; oś OSM z okna drogi zapisuje się w tagach placement (autostrady też: pasy, kierunki, oś); okno drogi bez sekcji Tagi OSM.
- **0.1.4** – pasek w iD z ikonami: 🚲 włącznik + suwak przezroczystości asfaltu, ▦ tekstury, 🛣 tylko drogi / serwisowe / chodniki jako cienkie kreski, ◌ ukrycie wszystkich obiektów iD (sam render).
- **0.1.3** – dużo szybciej (przesuwanie mapy bez przeliczania, skrzyżowania liczone kilka razy szybciej), rysowanie od zoomu 18, piktogramy roweru i pieszego, menu ☰ przy prawej krawędzi, kategorie menu się rozwijają.
- **0.1.2** – menu warstw ☰ w prawym górnym rogu mapy: asfalt, krawędzie, linie, oznakowanie, elementy skrzyżowań, DDR i chodniki, linie i punkty OSM, osie pasów, tekstury.
- **0.1.1** – autostrady i drogi ekspresowe (z łącznicami) rysowane jak reszta dróg. Jeśli masz też wtyczkę „Pasy w iD”, wyłącz ją w górnym pasku, żeby autostrady nie rysowały się dwa razy.
- **0.1.0** – pierwsza wersja testowa.

## Zgłaszanie problemów
[**Nowe zgłoszenie →**](../../issues/new/choose)

Najbardziej pomaga:
- **link do miejsca w OSM** (z paska adresu iD albo `https://www.openstreetmap.org/way/…`),
- **zrzut ekranu** (Win + Shift + S, potem Ctrl+V w zgłoszeniu),
- krótki opis: co widać, a co powinno być.

## Wsparcie ☕
Jeśli wtyczka Ci się przydaje, możesz postawić mi kawę: **[buycoffee.to/wojciech-racek](https://buycoffee.to/wojciech-racek)**

---

**English:** browser extension for the iD editor (openstreetmap.org) that renders cycleways, sidewalks, shared paths, bike lanes, crossings and lanes live, with a panel to edit their tags. Test version 0.1, so expect bugs. Please report problems with a screenshot and an OSM link. Install: unzip, `chrome://extensions` → Developer mode → Load unpacked.

Wtyczka zawiera [Leaflet](https://leafletjs.com) (BSD-2-Clause, `LICENSE-leaflet.txt`). Nie jest powiązana z OpenStreetMap Foundation.
