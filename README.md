# Przebieg

Dziennik biegowy w stylu Endomondo. Wgrywasz pliki FIT z zegarka, a aplikacja liczy rekordy, międzyczasy, formę i statystyki. Kod leży na GitHub Pages i nie zawiera żadnych danych. Wszystko, co Twoje, trzyma folder **Przebieg** na Twoim Dysku Google.

## Pliki

| Plik | Co robi |
|---|---|
| `index.html` | Wygląd i układ strony |
| `app.js` | Interfejs, logowanie Google, synchronizacja z Dyskiem, import, pogoda |
| `core.js` | Odczyt FIT, rekordy, międzyczasy, VDOT, statystyki |
| `analysis.js` | Strefy tętna, obciążenie, raporty treningów i kondycji, skład ciała |
| `plan.js` | Generator planu z historii, plan ze stałymi dniami i nadrabianiem opuszczonych treningów |
| `vendor.js` | Biblioteki: dekoder FIT Garmina i rozpakowywanie ZIP |

## Wdrożenie

1. Załóż na GitHubie nowe, publiczne repo `przebieg` i wrzuć do niego wszystkie pliki (oraz ten README).
2. W repo wejdź w **Settings → Pages**, wybierz **Deploy from a branch**, gałąź `main`, folder `/ (root)`, a potem **Save**.
3. Po minucie aplikacja działa pod adresem **https://zadupiezeusa.github.io/przebieg/**.

W Google Cloud nie trzeba nic zmieniać. Aplikacja używa tego samego Client ID co FotoPlaner, a autoryzowany adres `https://zadupiezeusa.github.io` obejmuje wszystkie repo na tym koncie. Drive API jest już włączone. Przy pierwszym logowaniu Google zapyta o dostęp do plików tworzonych przez aplikację.

Nie zmieniaj później Client ID. Uprawnienie `drive.file` jest przypięte do konkretnego klienta OAuth, więc po zmianie aplikacja straciłaby dostęp do swoich plików.

## Dane na Dysku

```
Przebieg/
  baza.json      ← podsumowania, międzyczasy, najlepsze odcinki, trasy uproszczone
  surowe/        ← oryginalne pliki .fit (źródło prawdy)
```

- Oryginały są nietykalne. Po zmianie algorytmu wybierasz **☁ → Przelicz wszystkie treningi** i aplikacja liczy wszystko od nowa.
- Szczegółowe dane do wykresów są trzymane tylko w pamięci przeglądarki. Na nowym urządzeniu aplikacja dociąga je sama z oryginału przy pierwszym otwarciu treningu.
- Usunięty trening trafia do kosza na Dysku, skąd można go odzyskać.

## Skąd brać pliki FIT

- **Garmin Connect (przeglądarka):** otwórz trening, kliknij ⚙ i wybierz **Eksportuj oryginał**. Dostaniesz ZIP, który wgrywasz tak, jak jest.
- **Cała historia:** eksport danych konta Garmin (Zarządzanie danymi → Eksportuj dane). Wgraj cały ZIP; aplikacja wyciągnie z niego pliki FIT, także z zagnieżdżonych archiwów.
- **Strava:** trening → ⋯ → **Eksportuj oryginał**, jeśli trening przyszedł z zegarka jako FIT.

## Co liczy

- **Najlepsze odcinki:** 400 m, 1 km, 1 mila, 3 km, 5 km, 10 km, 15 km, półmaraton, 30 km, maraton. Liczone z każdego fragmentu biegu, nie tylko z całości, i z czasu stopera, więc auto-pauza na światłach nie psuje wyniku.
- **Rekordy życiowe:** top 10 na każdy dystans i wykres progresji.
- **Forma:** VDOT Danielsa z najlepszego odcinka ≥ 3 km z ostatnich 90 dni oraz prognozy na 5 km, 10 km, półmaraton i maraton.
- **Statystyki:** km tygodniowo, porównanie rok do roku, kalendarz biegów, podsumowania lat i miesięcy.

## Wersja 2

- **Menu:** Pulpit, Treningi, Postęp, Ciało i przycisk „+” (trening, pomiar ciała, import z wagi).
- **Raport treningu:** typ biegu rozpoznany po strefach z progu mleczanowego, czas w strefach, dryf tętna, porównanie z podobnymi biegami, pogoda, notatka i rekomendacja kolejnego treningu.
- **Raport kondycji:** tempo przy stałym tętnie, forma, zmęczenie i świeżość, rozkład intensywności 80/20, VDOT, wpływ kawy na tętno.
- **Ciało:** pomiary ręczne albo CSV z eksportu Zepp (`timestamp, weight, fatRate, muscleRate…`), średnia 7-dniowa, trend, masa tłuszczu i beztłuszczowa, obwód pasa.
- **Pogoda:** Open-Meteo, bez klucza, pobierana dla treningów z GPS.
- **Mapa:** OpenStreetMap, bez klucza API.
- **Ustawienia:** próg mleczanowy (domyślnie 164 przy 6:56/km), tempo progu, tętno spoczynkowe i maksymalne, wzrost.

Po wgraniu nowej wersji aplikacja zaproponuje jednorazowe przeliczenie treningów z oryginałów FIT. Bez tego stare treningi nie mają stref ani raportu.

## Plan treningowy

- **Cel:** „Kondycja i mniej brzucha”, 12 tygodni, 2–4 stałe dni w tygodniu (domyślnie wt · czw · nd).
- **Tydzień:** łatwy bieg, akcent (przebieżki, interwały progowe, fartlek) i długi bieg od 40 do 80 minut. Co 4. tydzień jest lżejszy, a na koniec jest sprawdzian 5 km.
- **Opuszczony trening:** przesuwa się tylko on. Można go nadrobić do dnia przed kolejnym treningiem z planu, a jeśli się nie uda, przepada. Reszta planu zostaje na swoich dniach.
- **Odhaczanie:** przy aktywnym planie każdy wgrany bieg zalicza trening z planu. Gdy nie wiadomo który, aplikacja pyta (albo „Poza planem”). Ręcznie służą do tego przyciski „Zrobione bez zegarka”, „Jutro” i „Pomiń”.
- **Gdzie żyje plan:** tylko w aplikacji, synchronizowany przez `baza.json` na Dysku, bez Kalendarza Google.

## Wersja 3

- **Generator planu:** cel (kondycja, 5 km, 10 km, półmaraton), wynik docelowy lub data zawodów, stałe dni, dzień długiego biegu, limit czasu w pozostałe dni i opcja „nie lubię interwałów”. Startuje z Twoich ostatnich 8 tygodni (objętość, najdłuższy bieg, forma, ile biegasz łatwo) i ocenia, czy cel jest realny. Tempa liczy z Twoich danych: łatwe z biegów w strefie 2, próg z ustawień.
- **Siła:** zakładka w Treningach dla treningów siłowych z plików FIT. Każdą aktywność można ręcznie oznaczyć jako siłową.
- **Auto-próg:** po równym, mocnym biegu aplikacja podpowiada wyższy próg mleczanowy.
- **Podsumowanie tygodnia** na Pulpicie (w niedzielę bieżący tydzień, w pn–śr poprzedni).
- **Cele:** waga i obwód pasa z prognozą daty osiągnięcia.
- **Technika:** kadencja, długość kroku, kontakt z podłożem, oscylacja, współczynnik pionowy i moc z zegarka, ze wskazówkami.
- **Trasy:** wykrywanie stałych pętli, ranking i porównanie km po km z najlepszym przebiegnięciem.
- **Kiedy biegasz najlepiej:** pora dnia, pogoda, kawa i sen.
- **Odznaki** i wyzwania miesięczne.
- **Buty:** licznik kilometrów, domyślna para dla nowych biegów, ostrzeżenie przy limicie.

Po wgraniu aplikacja poprosi o jednorazowe przeliczenie treningów (silnik v3, bo dochodzi technika biegu).

### Poprawki planu (11.11)
- **Data startu planu:** dziś, ten poniedziałek, najbliższy poniedziałek albo dowolna data. Przy starcie od poniedziałku minione treningi z tego tygodnia są zaległe, a bieg zrobiony w tym tygodniu zalicza najstarszy z nich.
- **Bieg zrobiony przed terminem** ma etykietę „zrobiony dzień wcześniej”, a nie „nadrobiony”.
- **„Zmień dni”:** historia zostaje, pozostałe treningi przechodzą na nowe dni. W bieżącym tygodniu trafiają tylko na dni, które jeszcze nie minęły, a jeśli dziś był już bieg, liczą się od jutra.

### Ocena treningu i realizacja planu (13.11)
- **Podsumowanie** na górze raportu każdego biegu: kilka zdań o tym, jak poszedł bieg, jak wypada na tle podobnych, kadencja i ile odpoczynku potrzebujesz. Dłuższa analiza jest niżej, w „Szczegółach”.
- **Ocena wykonania 0–100%** dla biegu z planu (jak w Zepp): intensywność 40, czas lub dystans 30, struktura 20 (przebieżki, odcinki, ciągłość progu, równość tempa), termin 10. Do tego wskazówka, co poprawić następnym razem.
- **Przypisanie biegu:** gdy pasują dwa treningi, bieg jest dużo krótszy niż plan albo zrobiony poza dniem, po imporcie pojawia się pytanie „Który to trening z planu?”. W raporcie przycisk „Zmień” pozwala to poprawić.
- **Realizacja planu:** średnia ocen wszystkich minionych treningów, opuszczony liczy się jako 0%. Widać ją w raporcie i w zakładce Plan.
- **Skuteczność planu:** prognoza na dystans celu od startu planu, procent drogi do celu i tempo przy tym samym tętnie przed planem i teraz. Gdy forma stoi 4 tygodnie, aplikacja to napisze.
- **Przebieżki i odcinki** liczone z pełnych danych zegarka (sekunda po sekundzie), nie z tempa uśrednionego co minutę. Zryw to min. 10 s wyraźnie szybciej niż reszta biegu. Silnik v4: po wgraniu aplikacja poprosi o jednorazowe przeliczenie treningów.
- **Omówienie treningu z planu:** pod oceną opis jak od trenera, liczony z przebiegu tętna i tempa w czasie: co wyszło, co obniżyło ocenę i kiedy (np. tętno na rozgrzewce, trucht między przebieżkami, przyspieszona końcówka), wpływ pogody, kawy i snu z notatki, dlaczego to ważne i jak zrobić to następnym razem.
- **Łagodniejsza ocena (15.11):** spokojny bieg ma cel 80% czasu w strefach 1–2 (przebieżki 70%), a strefa 3 liczy się częściowo (dryf pod koniec długiego biegu). Do +50% dłużej niż plan — pełne punkty za czas (trasa rzadko kończy się co do minuty). Dryf do 8% i druga połowa wolniejsza do 25 s/km bez kary. Realizacja planu: zrobiony trening to co najmniej 60%, reszta zależy od oceny wykonania, opuszczony 0%.
- **Postęp liczony uczciwiej (18.11):**
  - *Rodzaj biegu z planu:* bieg przypisany do planu jest porównywany z tym, czym miał być (np. spokojny z przebieżkami z innymi spokojnymi), a raport pisze „Według planu: łatwy bieg. Po tętnie wyszedł: bieg w tempie”.
  - *Tempo przy tętnie* tylko ze spokojnych biegów (gdy za mało danych — ze wszystkich, ale oba porównywane okresy zawsze tak samo), z poprawką na temperaturę: ok. 0,6 bpm na °C powyżej 15°C i 0,2 bpm na °C poniżej 0°C.
  - *Szacowana forma* między sprawdzianami: VDOT ze startu planu przesunięty o poprawę tempa przy tym samym tętnie (koszt tlenowy wg Danielsa), od 2. tygodnia planu, maks. ok. 1 pkt na miesiąc. Prawdziwą prognozę dalej zmienia tylko mocny bieg albo sprawdzian.
- **Bieżnia (22.11):** bieg z bieżni wykrywany sam (plik oznaczony jako bieżnia/indoor albo bieg bez GPS); można to zmienić przyciskiem w treningu. W treningu karta „Bieżnia”: średnia prędkość w km/h, nachylenie i dystans z wyświetlacza bieżni. Po wpisaniu dystansu aplikacja przelicza tempo, międzyczasy, minuty i najlepsze odcinki. Bez tego bieg z bieżni nie liczy się do rekordów, formy (VDOT) ani tempa przy tętnie, bo zegarek na bieżni liczy dystans z ruchu ręki. Plan i strefy tętna działają normalnie, a biegi z bieżni porównują się tylko z biegami z bieżni. Opisy treningów w planie podają też prędkość na bieżnię w km/h.
- **Bieżnia, poprawki (22.11 wieczór):** gdy po biegu na bieżni poprawisz dystans na zegarku, aplikacja to wykrywa (podsumowanie z zegarka różni się od punktów co sekundę) i przeskalowuje punkty — nie trzeba nic wpisywać, a bieg od razu liczy się do rekordów i formy. Jest też przycisk „Dystans jest już poprawny”. Dryf na bieżni liczy się wyłącznie z tętna (pas jedzie ze stałą prędkością, a prędkość z ruchu ręki pływa), a „druga połowa wolniej” nie jest oceniana. Silnik v5 — po wgraniu aplikacja poprosi o przeliczenie treningów.
- **Zawody (04.12):** w zakładce Plan i w Postęp → Rekordy przycisk „+ Dodaj zawody” (nazwa, data, dystans 5/10/21,1/42,2 km albo inny, cel opcjonalnie, z podpowiedzią prognozy). Przy aktywnym planie dzień startu zastępuje trening z tego dnia (albo dochodzi jako dodatkowy), dzień przed jest rozruch 20 min z 3 przebieżkami, dwa dni przed bez mocnych treningów, a po starcie kilka dni spokojnie (5 km: 2 dni, 10 km: 3, półmaraton: 6, maraton: 10). Na Pulpicie odliczanie do zawodów (do 3 tygodni). Bieg z zawodów ocenia się wynikiem względem celu. Każdy bieg można też oznaczyć przyciskiem „🏁 To były zawody”. Lista startów z wynikami jest w Postęp → Rekordy. Zawody synchronizują się przez `baza.json` (pola `races`, `racesDeleted`).
- **Ponowny import usuniętego treningu (17.12):** usunięcie zapisuje się z datą (`deletedAt` w `baza.json`). Trening wgrany ponownie jest nowszy od usunięcia, więc zostaje po synchronizacji. Wcześniej lista usuniętych z Dysku kasowała go z powrotem. Stary format (`deleted`) przelicza się sam.
- **Dostosuj plan (06.12, popołudnie):** przycisk „⚙ Dostosuj plan” w zakładce Plan łączy wszystkie dodatki:
  - *Trudność wymagająca:* bieg progowy +5 min (do 35), fartlek +2 odcinki (do 10), odcinki progowe i interwały +1 powtórzenie, 8 przebieżek, co drugi łatwy bieg narastający (ostatnie 10 min mocniej), co drugi długi bieg z szybszą końcówką (ostatnie 10–20 min w strefie 3). Tygodnie lżejsze i dni wokół zawodów bez zmian.
  - *Sprawdziany:* 5 km na czas co 4 tygodnie, w lżejszym tygodniu zamiast akcentu. Nie ma go, gdy w ciągu 10 dni są zawody.
  - *Minimalna długość* łatwego biegu, biegu z przebieżkami i narastającego: 35–50 min.
  - Poziom treningu siłowego rośnie co 2 tygodnie licząc od dnia włączenia.
- **Siła w domu i dłuższe łatwe biegi (06.12):** w Planie przycisk „💪 Siła i długość biegów”. Wybierasz dni treningu siłowego (tylko dni bez biegania) i minimalną długość łatwego biegu (30–45 min). Siła to dwa treningi po ok. 25 min na zmianę: A (przysiad goblet, wyciskanie hantli na podłodze, wiosłowanie hantlą, wykroki, wyciskanie nad głowę, deska) i B (martwy ciąg rumuński z gryfem, pompki, wiosłowanie gryfem, uginanie ramion, wyciskanie francuskie, mostek biodrowy). Serie rosną co 2 tygodnie: 3×10 → 3×12 → 4×10 → 4×12. W tygodniu przed zawodami i 2 dni po — przerwa. Odhaczasz „✓ Zrobione”, a trening siłowy z zegarka zalicza się sam. Nadrobić można najwyżej w 2 dni. W realizacji planu siła liczy się za pół biegu. Zmiany działają od dnia włączenia — przeszłe tygodnie zostają bez zmian.
- **Cel zawodów na żywo (04.12):** w formularzu zawodów czas na mecie i tempo /km są połączone — wpisujesz jedno, drugie liczy się od razu (po zmianie dystansu zostaje to, co wpisałeś ostatnio). Do tego km/h na bieżnię, ocena celu względem prognozy i szybkie przyciski: prognoza, −2%, −3%. Stuknięcie w nadchodzące zawody otwiera edycję.
- **Przebieżki na bieżni (02.12):** Zepp na bieżni zapisuje prawie stałą prędkość, więc przyspieszeń nie widać w tempie. Aplikacja wykrywa je z kadencji: co najmniej 10 s z kadencją wyższą o 2+ kroki/min (na nogę) od typowej dla biegu. Liczy się to też do odcinków w interwałach. Silnik v6 — po wgraniu aplikacja poprosi o przeliczenie.
- **Start od Pulpitu (22.11):** aplikacja zawsze otwiera się na Pulpicie. Wcześniej adres z ostatnio oglądanym treningiem (`#t=…`) zostawał w karcie przeglądarki albo w skrócie na ekranie i po otwarciu pokazywał stary bieg.
- **Zakładka „Tempo” (22.11):** kalkulator tempo ↔ prędkość (min/km ↔ km/h), czas lub tempo na dystansie, Twoje tempa z planu przeliczone na km/h razem z tętnem, ściąga 5:00–10:00/km co 15 s z czasami na 5 i 10 km oraz wskazówka: nachylenie 1% ≈ bieg w plenerze.
- **Pamięć przeglądarki:** pliki są ładowane z dopiskiem `?v=…` (w `index.html` i w importach). Przy każdej aktualizacji wgrywaj wszystkie pliki z paczki naraz — wtedy przeglądarka nie zostanie przy starych wersjach.
