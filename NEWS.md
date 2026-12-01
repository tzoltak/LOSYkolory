# LOSYkolory 0.10.0 (01.12.2026)

## Zmiany w paletach

-   Paleta "kontynuacje" została rozszerzona o kolor odpowiadający wartości "Brak kontynuacji nauki".
    -  Zmodyfikowano `daneKontynuacjeTypSzkPlec`, aby zawierały również wartość "Brak kontynuacji nauki" w kolumnie `kontynuacja`.
    -  Zaktualizowano `wykresKontynuacjeTypSzkPlec` i `wykresKontynuacjeTypSzkPlecOld`;

## Usunięte błędy

-   Funkcje `compute_contrast_ratio()` i `compute_apca_contrast()` nie przypisują elementom zwracanych wektorów nazwy "red".
-   Paleta "kontynuacje" obsługuje również wartość "W liceum ogólnokształcącym dla dorosłych".

# LOSYkolory 0.9.1 (13.11.2026)

## Udoskonalenia

-   Ogólnie biorąc, wprowadzone udoskonalenia i naprawione błędy umożliwiają bezproblemowe rysowanie kartogramów na poziomie powiatów.
-   `przygotuj_dane_etykiety_nieznanej_jst()`:
    -   Otrzymała nowy (opcjonalny) argument `nazwaKolumnyJST` pozwalający wskazać inną niż domyślna wartość "nazwa_woj" nazwę kolumny, w której będzie szukać nieznanej JST;
    -   We wskazanej kolumnie szuka wartości "nieznane", "nieznany", "nieznana", a nie tylko tej pierwszej.

## Usunięte błędy

-   `przygotuj_dane_etykiety_nieznanej_jst()` radzi sobie w sytuacji, gdy w przekazanych do niej danych nie ma żadnej *nieznanej* JST;
-   `zlacza_z_mapa()` wyświetla adekwatne ostrzeżenie dotyczące zestawu kolumn, po których odbywa się łączenie również wywołana z argumentem `sf="sfPow"`;
-   Dokumentację `zlacz_z_mapa()` już nie twierdzi, że jedyną dozwoloną wartością argumentu `sf` jest "sfWoj";
-   W obiekcie `sfPow` uzupełniono wartości kolumn `teryt_woj` i `nazwa_woj` (które wcześniej były wypełnione brakami danych).

# LOSYkolory 0.9.0 (13.11.2026)

## Zmiany w paletach

-   Paleta "formyZatrudn" została rozszerzona o kolor odpowiadający wartości "Zatrudnieni tylko w rolnictwie".
    -  Zmodyfikowano `daneFormyZatrudnGrupaOdn`, aby zawierały również wartość "Zatrudnieni tylko w rolnictwie" w kolumnie `forma_zatrudn`.
    -  Zaktualizowano `wykresFormyZatrudnGrupaOdn` i `wykresFormyZatrudnGrupaOdnOld`.

# LOSYkolory 0.8.0 (18.07.2026)

## Kartogramy

-   Zmieniono projekcje obiektów `sfWoj` i `sfPow` z WGS84 (EPSG:4326) na PUWG 1992 (EPSG:2180), dzięki czemu Polska wygląda nieco ładniej (nie jest *zwężona* w swoich południowych rejonach).
-   Dodano nową funkcję `przygotuj_dane_etykiety_nieznanej_jst()`, w której zamknięto kod odpowiedzialny za przygotowanie danych, na podstawie których można nanieść na kartogram etykietę obszaru reprezentującego nieznaną JST (przy okazji nieco modyfikując ten kod).
    -   Adekwatnie zmodyfikowana została definicja `wykresMigracjeWoj`.
-   Z definicji `wykresMigracjeWoj` usunięto argumenty `fun.geometry` w wywołaniach `geom_sf_text()` - nie wpływa to na uzyskiwany efekt, a kod jest prostszy.

# LOSYkolory 0.7.0 (07.02.2026)

## Nowe geometrie do kartogramów

-   Geometrie dla powiatów zawiera teraz obiekt `sfPow`.
    -   Funkcja `zlacz_z_mapa()` akceptuje teraz "sfPow" jako wartość argumentu `sf`.
-   Geometrie dla województw zawarte w obiekcie `sfWoj` zostały zaktualizowane, a przy okazji trochę uszczegółowione, aby były kompatybilne (co do przebiegu granic) z geometriami powiatów.
    -   W związku z utworzeniem nowej wersji obiektu przy pomocy nowszej wersji pakietu *sf* zmianie uległa nazwa kolumny przechowującej geometrie w ramach obiektu (z *geometryProperty* na *geometry*).
    -   Adekwatnie zmodyfikowana została definicja `wykresMigracjeWoj`.

# LOSYkolory 0.6.0 (16.12.2025)

## Nowe szablony wykresów

-   Szablony z wykresami przepływów opisujących zmiany statusów edukacyjno-zawodowych:

    -   `wykresPrzeplywyStatusy` (w nowej palecie kolorów),
    -   `wykresPrzeplywyStatusyOld` (w starej palecie kolorów).

## Zmiany w paletach

-   W palecie "dyplomyZaw" zmieniono kolor opisujący brak dyplomu i certyfikatu na #b1b1b1 (jaśniejszy, niż poprzednio używany #3c4250).

# LOSYkolory 0.5.0 (24.10.2025)

## Nowe funkcje

-   `podmien_dane_wykresu()` pozwala podjąć próbę podmiany danych w (szablonie) wykresu, obsługując sytuację, kiedy taka podmiana się nie powiedzie.
-   `porownaj_struktrue_danych()` porównuje strukturę dwóch obiektów, w umiarkowanie restrykcyjny sposób, adekwatny do określenia, czy (zapewne) da się jednego użyć zamiast drugiego jako źródło danych do narysowania tego samego wykresu (wykorzystywana wewnątrz `podmien_dane_wykresu()`).

## Aktualizacje

-   `palette_losy(type = "typySzkol")` zwraca kolory również dla wartości "Liceum ogólnokształcące dla młodzieży" i "Liceum ogólnokształcące dla dorosłych".

# LOSYkolory 0.4.0 (17.09.2025)

## Aktualizacje

-   Wprowadzono zmiany pozwalające na działanie z pakietem *ggplot2* w wersji 4.0.0:

    -   `zmien_wielkosc_czcionek()` nie próbuje modyfikować definicji wielkości czcionki w *warstwach* tekstowych wykresu, które mają domyślną wartość `size` zdefiniowaną jako wywołanie `from_theme(fontsize)` (w praktyce: zwracają `TRUE` przy wywołaniu na nich `is.language()`), za to modyfikuje wielkość czcionki w domyślnych parametrach *geometrii* zdefiniowanych w ramach *tematu* wykresu (które propagują się na domyśle wartości *estetyki* `size` definiowane w ramach poszczególnych *warstw* tekstowych),
    -   W związku z tym w `zmien_wielkosc_czcionek()` zmieniono nazwę argumentu `textGeoms` na `geoms`, aby zaznaczyć, że nominalnie zmiana może też dotyczyć innych *warstw* (jeśli tylko w odniesieniu do jakiejś *estetyki* jest w nich wykorzystywane mapowanie postaci `from_theme(fontsize)`).
    -   W środowisku z pakietem *ggplot2* w wersji 4.0.0 lub wyższej wywołanie `theme_losy()` z podanym argumentem `base_family` modyfikuje także zapisywaną w *temacie* wykresu domyślną wartość *estetyki* `family`, która z kolei propaguje się na wszystkie geometrie, w których *estetyka* `family` nie została zdefiniowana explicite (czy to przez zadanie konkretnej wartości, czy to przez przypisanie mapowania na zmienną),
        -   W związku z tym w typowych zastosowaniach **nie** trzeba już będzie korzystać oddzielnie z funkcji `zmien_rodzine_czcionek()`,
    -   Podniesiono zależność od pakietu *ggplot2* do wersji 4.0.0, aby uniknąć problemów ze zróżnicowanymi wynikami działania funkcji w zależności od środowiska, w którym są uruchamiane.

## Usunięte błędy

-   W `theme_losy()` i `zmien_rodzine_czcionek()` przy weryfikacji, czy podana rodzina czcionek jest dostępna w systemie uwzględniane są również wartości zawsze obsługiwane przez pakiet *ggplot2*, tj. "sans", "serif" i "mono".

# LOSYkolory 0.3.0 (04.08.2025)

## Nowe funkcje i funkcjonalności

-   Nowa funkcja `zlacz_z_mapa()` pozwalająca w łatwy i niezawodny sposób połączyć dane (z wartościami wskaźników) do zilustrowania na kartogramie (np. `daneMigracjeWoj`) z mapą, która ma być wykorzystana przy rysowaniu kartogramu,
-   Nowa funkcja `st_point_on_surface_sw()`, pozwalająca uniknąć generowania ostrzeżeń przy rysowaniu kartogramów wykorzystujących funkcje pakietu *ggplot2* `geom_sf_text()` lub `geom_sf_label()` - wykorzystywana do tworzenia szablonów kartogramów.
    -   W konsekwencji pakiet *sf* został zależnością typu *import* (zamiast *suggests*), ale można było usunąć klauzulę `\dontrun` z przykładów użycia szablonów kartogramów.

## Nowe palety i skale

-   `palette_losy()`, a w konsekwencji również `scale_[color|colour|fill]_losy[|_fg]()`, otrzymały argument `variantOld`, pozwalający uzyskać *stare* palety kolorów, tj. te wykorzystywane w raportach z monitoringu do 2024 r.,

## Nowe szablony wykresów

-   Szablony wykresów wykorzystujące *stare* palety kolorów zamiast *nowych*:

    -   `wykresBezrobocieOkresGrupaOdnOld`,
    -   `wykresBezrobocieOld`,
    -   `wykresBezrobociePlecOld`,
    -   `wykresBezrobocieZawodOld`,
    -   `wykresDyplomyPlecOld`,
    -   `wykresDyplomyZawodOld`,
    -   `wykresFormyZatrudnGrupaOdnOld`,
    -   `wykresKontMlodocPracEduGrupaOdnOld`,
    -   `wykresKontMlodocPracNeduGrupaOdnOld`,
    -   `wykresKontynuacjeDyscyplinyPlecOld`,
    -   `wykresKontynuacjeDziedzinyPlecOld`,
    -   `wykresKontynuacjeTypSzkOld`,
    -   `wykresKontynuacjeTypSzkPlecOld`,
    -   `wykresKontynuacjeTypSzkZawodOld`,
    -   `wykresMaturyPlecOld`,
    -   `wykresMaturyZawodOld`,
    -   `wykresPlecOld` - wykres wykorzystuje tę samą paletę dla płci, co inne (*stare*) wykresy opisujące płeć kolorem, co stanowi odstępstwo od palety wykorzystywanej wcześniej w raportach,
    -   `wykresPracaOkresGrupaOdnOld`,
    -   `wykresPrzychodyGrupaOdnOld`,
    -   `wykresStatusyGrupaOdnOld`,
    -   `wykresStatusyOld`,
    -   `wykresStatusyPlecOld`,
    -   `wykresStatusyZawodOld`,
    -   `wykresTypySzkolOld`.

# LOSYkolory 0.2.0 (24.07.2025)

## Nowe palety i skale

-   `palette_losy()` obsługuje nowe wartości argumentu `type`:
    -   "bezrobocie" - do wykresów prezentujących odsetek bezrobotnych wśród absolwentów,
    -   "formyZatrudn" - do wykresów prezentujących formy zatrudnienia w raportach szkolnych,
    -   "grupaOdn" - do wykresów w raportach szkolnych, w których kolor odróżnia daną szkołę od odpowiadającej jej *grupy odniesienia*,
    -   "kontMlodocPracEdu" - do wykresów opisujących kontynuowanie (lub nie) zatrudnienia u pracodawcy zatrudniającego wcześniej absolwenta jako młodocianego pracownika (w raportach szkolnych),
    -   "kontMlodocPracNedu" - do wykresów opisujących kontynuowanie (lub nie) zatrudnienia u pracodawcy zatrudniającego wcześniej absolwenta jako młodocianego pracownika (w raportach szkolnych),
    -   "okresPracy" - do wykresów prezentujących, jak dużą część monitorowanego okresu absolwenci byli zatrudnieni (w raportach szkolnych),
    -   "kontynuacje" - nowe wartości odpowiadające kontynuacjom po BS I ("W liceum dla dorosłych" i "W BS II").
-   `palette_losy()`, oraz `scale_[color|colour|fill]_losy[|_fg]()` otrzymały argument `unname` pozwalający wskazać, że kolory ze skali kolorów mają nie być mapowane po wartościach zmiennej (tylko na podstawie kolejności posortowanego zbioru unikalnych wartości zmiennej w danych wykresu); jest to użyteczne, jeśli zmienna nie ma stałego zestawu wartości, jak w przypadku zmiennej odróżniającej daną szkołę od odpowiadającej jej *grupy odniesienia*.
-   Nowe funkcje `scale_colour_gradient_fg()`/`scale_color_gradient_fg()`, pozwalają ustawić bardziej kontrastowy kolor tekstu w przypadku, gdy kolor tła ustawiany jest funkcją `scale_color_gradient()` (lub równoważnie).

## Nowe dane i szablony wykresów

-   `daneBezrobocie`/`wykresBezrobocie`,
-   `daneBezrobocieOkresGrupaOdn`/`wykresBezrobocieOkresGrupaOdn`,
-   `daneBezrobociePlec`/`wykresBezrobociePlec`,
-   `daneBezrobocieZawod`/`wykresBezrobocieZawod`,
-   `daneDyplomyPlec`/`wykresDyplomyPlec` - zmiana nazw z `daneDyplomy`/`wykresDyplomy`,
-   `daneDyplomyZawod`/`wykresDyplomyZawod`,
-   `daneFormyZatrudnGrupaOdn`/`wykresFormyZatrudnGrupaOdn`,
-   `daneKontMlodocPracEduGrupaOdn`/`wykresKontMlodocPracEduGrupaOdn`,
-   `daneKontMlodocPracNeduGrupaOdn`/`wykresKontMlodocPracNeduGrupaOdn`,
-   `daneKontynuacjeDyscyplinyPlec`/`wykresKontynuacjeDyscyplinyPlec`,
-   `daneKontynuacjeDziedzinyPlec`/`wykresKontynuacjeDziedzinyPlec` - zmiana nazw z `daneKontynuacjeDziedziny`/`wykresKontynuacjeDziedziny`,
-   `daneKontynuacjeTypSzk`/`wykresKontynuacjeTypSzk`,
-   `daneKontynuacjeTypSzkPlec`/`wykresKontynuacjeTypSzkPlec` - zmiana nazw z `daneKontynuacjeTypSzk`/`wykresKontynuacjeTypSzk`,
-   `daneKontynuacjeTypSzkZawod`/`wykresKontynuacjeTypSzkZawod`,
-   `daneMaturyPlec`/`wykresMaturyPlec`,
-   `daneMaturyZawod`/`wykresMaturyZawod` - zmiana nazw z `daneMatury`/`wykresMatury`,
-   `daneMigracjeWoj`/`sfWoj`/`wykresMigracjeWoj`,
-   `danePracaOkresGrupaOdn`/`wykresPracaOkresGrupaOdn`,
-   `danePrzychodyGrupaOdn`/`wykresPrzychodyGrupaOdn`,
-   `daneStatusyZawod`/`wykresStatusyZawod`,
-   `daneStatusyGrupaOdn`/`wykresStatusyGrupaOdn`.

## Usunięte błędy

-   `pick_more_contrasting()` obsługuje także sytuację, kiedy argumentem `fg` przekazany został tylko jeden kolor (a poza tym zwraca ładnie przypisane nazwy zarówno wierszy jak i kolumn w atrybucie `contrasts`).

# LOSYkolory 0.1.0 (9.06.2025)

-   Pierwsza działająca wersja pakietu.
