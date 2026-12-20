# SCOTLAND TRAVEL CHALLENGE — LIVE WEB
## Zadanie indywidualne | AI w biznesie – Uniwersytet SWPS

**Czas:** 45–60 minut.  
**Narzędzia:** ChatGPT z wyszukiwaniem w internecie, przeglądarka, opcjonalnie Excel. Pandas i NumPy wykonują obliczenia w tle. Nie musisz programować.

## Misja

Zorganizuj prawdziwy pięciodniowy wyjazd do Szkocji dla czterech dorosłych. Zbuduj własną bazę aktualnych ofert z internetu, porównaj warianty, zoptymalizuj budżet i przygotuj plan gotowy do rozważenia przez podróżnych.

**Nie dostajesz gotowych danych.** Masz pozyskać je z rzeczywistych stron internetowych. Nie dokonuj rezerwacji, płatności ani składania wniosków.

### Warunki wyjazdu

- Termin: **13–17 maja 2027 r.** (czwartek–poniedziałek), 5 dni i 4 noce.
- Cztery osoby dorosłe, na potrzeby sprawdzenia formalności przyjmij obywatelstwo polskie i polskie paszporty oraz brak innych uprawnień pobytowych w Wielkiej Brytanii.
- Wylot i powrót: Warszawa (WAW albo WMI). Porównaj Edynburg (EDI) i Glasgow (GLA).
- Cztery osoby w jednym apartamencie lub dwóch pokojach dwuosobowych. Ceny noclegów muszą obejmować wszystkie cztery noce i cztery osoby wraz z podatkami i obowiązkowymi opłatami.
- Bagaż: mała torba osobista dla każdej osoby oraz jeden wspólny bagaż rejestrowany 20 kg (w obie strony); ceny muszą uwzględniać tę samą konfigurację.
- Budżet łączny: **12 000 PLN**, w tym 1 800 PLN na jedzenie (założenie ćwiczeniowe) oraz 1 200 PLN rezerwy (nie wydawaj jej w planie).
- Uwzględnij loty, bagaż, transfery w Polsce i Szkocji (przyjmij centrum Warszawy jako punkt startu i powrotu), noclegi, transport lokalny i dalsze przejazdy, bilety do atrakcji, formalności wjazdowe oraz ubezpieczenie podróżne. Jeżeli nie da się ustalić kosztu, oznacz go jako brak albo jawne założenie; nie przyjmuj automatycznie zera.
- Cel: zwiedzić co najmniej trzy interesujące miejsca w dniach 2–4 (minimum jedna atrakcja kulturalna i jedna przyrodnicza).
- Jeżeli wspólny termin nie jest dostępny w wiarygodnych źródłach, zaproponuj alternatywny pięciodniowy termin w maju 2027 r. i porównuj tylko oferty dla tych samych dat. Jeśli żadna pełna oferta nie mieści się w budżecie, pokaż najbliższy wariant oraz lukę budżetową. Nie zmieniaj danych, żeby „zmieścić się” w limicie.

## Zasada najważniejsza: każdy koszt musi mieć dowód

Dla każdej oferty zapisz adres URL, nazwę strony lub dostawcy, datę i godzinę sprawdzenia, termin podróży, zakres ceny, walutę oraz jej status:

- **POTWIERDZONE W MOMENCIE ODCZYTU** — cena i warunki dotyczą wymaganych dat i liczby podróżnych; źródło dało się odczytać.
- **SZACUNEK / ZAŁOŻENIE** — kwota orientacyjna, z wyjaśnioną metodą.
- **NIEZWERYFIKOWANE** — brak możliwości ustalenia ceny, dostępności albo zakresu. Nie uznawaj takiej oferty za w pełni potwierdzoną.

Nie korzystaj z reklamowego „od X zł” jako ceny za cały wyjazd. Przy trudnościach z dostępem do wyników wyszukiwarki otwórz stronę ręcznie, wprowadź parametry, przepisz aktualną ofertę lub załącz zrzut ekranu bez danych osobowych. Nie omijaj zabezpieczeń serwisu.

## Punkty startowe do researchu

Poniższe strony to przykłady rzeczywistych źródeł, nie gotowe oferty ani gwarancja dostępności. Wyszukuj także inne, wiarygodne źródła.

- Loty: [Ryanair — Edynburg](https://www.ryanair.com/pl/pl/flights/loty-do-edynburg), [Ryanair — Warszawa-Modlin–Glasgow](https://www.ryanair.com/gb/en/flights/flights-from-warsaw-modlin-to-glasgow) oraz strony przewoźników obsługujących znalezione połączenia. Weryfikuj pełne taryfy dla 4 osób w obie strony.
- Noclegi: np. [Premier Inn — Edynburg](https://www.premierinn.com/gb/en/hotels/scotland/lothian/edinburgh.html), inne oficjalne strony hoteli i platformy rezerwacyjne. Ustaw daty oraz liczbę osób/pokoi.
- Atrakcje i transport: [VisitScotland — Edynburg](https://www.visitscotland.com/places-to-go/edinburgh), [VisitScotland — Glasgow](https://www.visitscotland.com/places-to-go/glasgow?page=1), [Edinburgh Castle — bilety](https://www.edinburghcastle.scot/plan-your-visit/tickets/), [Kelvingrove Museum — Glasgow Life](https://www.glasgowlife.org.uk/museums/venues/kelvingrove-art-gallery-and-museum). Z tych stron przejdź do właściwych operatorów transportu i organizatorów atrakcji. Sprawdzaj rozkład na dzień podróży.
- Waluta: [NBP API](https://api.nbp.pl/), aktualny średni kurs tabeli A dla GBP: https://api.nbp.pl/api/exchangerates/rates/A/GBP/?format=json . Zapisz datę publikacji i numer tabeli; jeśli NBP nie publikuje kursu w weekend, zastosuj ostatni opublikowany kurs. To kurs referencyjny do analizy, nie gwarantowany kurs płatności kartą.
- Formalności: [GOV.UK — informacje o ETA](https://www.gov.uk/eta), [sprawdzenie wymaganych uprawnień wjazdowych](https://www.gov.uk/check-uk-visa). Sprawdź wymogi i opłaty na dzień researchu; wyraźnie zaznacz, że należy ponownie sprawdzić je przed podróżą.

---

# Instrukcja krok po kroku

## 1. Uruchom research rzeczywistych ofert (5 min)

**Prompt 1:**
> Jesteś moim analitykiem podróży. Przeszukaj internet zgodnie z warunkami załączonego ćwiczenia Scotland Travel Challenge — Live Web. Nie korzystaj wyłącznie z wiedzy modelu; odwiedź rzeczywiste strony ofert i oficjalne źródła. Ustal, czy możemy porównać Edynburg i Glasgow dla czterech osób w terminie 13–17 maja 2027. Najpierw przygotuj listę kategorii kosztów, źródeł oraz plan wyszukiwania. Pobierz ostatni dostępny średni kurs GBP/PLN z NBP, zapisz datę i numer tabeli. Jeżeli jakiejś informacji nie możesz odczytać, powiedz to i poproś o ręczne sprawdzenie zamiast wymyślać dane.

**Rezultat:** lista źródeł, data i czas researchu, kurs waluty i przyjęte założenia.

## 2. Zbierz dane: loty i noclegi (12 min)

**Prompt 2:**
> Znajdź co najmniej 2 warianty lotów w obie strony i co najmniej 2 warianty noclegów na cztery noce dla każdej z dwóch baz: Edynburg i Glasgow. Jeśli nie da się znaleźć tylu udokumentowanych ofert, zapisz faktyczną liczbę i wskaż braki. Dla lotów podaj przewoźnika, lotniska, daty i godziny lokalne, przesiadki, czas podróży z przesiadkami, taryfę, bagaż, cenę za cztery osoby w obie strony oraz URL i czas odczytu. Dla noclegów podaj nazwę, adres, typ i liczbę pokoi, cenę za 4 osoby i 4 noce, podatki i opłaty, warunki anulowania, dojazd do centrum, źródło i czas. Nie wykorzystuj cen „od” niepowiązanych z naszym wyjazdem. Utwórz dwie tabele: loty i noclegi, każda oferta z własnym ID i statusem weryfikacji.

**Rezultat:** własny zbiór ofert. Przynajmniej dwie pozycje sprawdź samodzielnie na stronach dostawców.

## 3. Zbierz dane: atrakcje, przejazdy i dodatkowe koszty (10 min)

**Prompt 3:**
> Dla Edynburga i Glasgow zaprojektuj po dwa możliwe trzydniowe programy zwiedzania: jeden nastawiony na kulturę i miasto, drugi na naturę i krajobrazy. Korzystaj z rzeczywistych źródeł VisitScotland, stron zabytków, muzeów i operatorów transportu. Sprawdź, co rzeczywiście można odwiedzić w naszym terminie, ceny biletów dla czterech osób, godziny otwarcia, przewidywane czasy i ceny przejazdów. Osobno zbierz koszt transferów z centrum Warszawy do właściwego lotniska i z powrotem, transferów w Szkocji oraz zweryfikuj wymogi i opłaty wjazdowe za pomocą GOV.UK. Zbierz orientacyjne dane o ubezpieczeniu, bez podawania danych osobowych. Nie licz tego samego przejazdu ani opłaty dwa razy. Każdy koszt udokumentuj URL-em i czasem, oznacz braki i szacunki. Przygotuj tabelę z wariantami programu, kosztami i czasem.

**Rezultat:** realne opcje zwiedzania i transportu; jawna lista brakujących informacji. Założenia kosztowe jedzenia i rezerwy pozostają stałe.

## 4. Optymalizacja z Pandas i NumPy (8 min)

Zdecyduj, co jest ważniejsze: **cena, komfort, przyroda, kultura czy minimalny czas podróży**. Oceny przyrody, kultury i komfortu w skali 1–5 mogą być Twoimi subiektywnymi ocenami — podaj kryteria, nie przypisuj ich automatycznie źródłom.

**Prompt 4:**
> Na podstawie pozyskanych tabel utwórz w Pandas wszystkie logicznie zgodne kombinacje: jeden wariant lotu + jeden wariant noclegu + jeden program zwiedzania, z odpowiednimi transferami i kosztami dodatkowymi. Połącz oferty według miasta bazowego, dat i zgodności warunków. Przelicz GBP na PLN według zapisanego kursu NBP. Pełny koszt = loty z bagażem + wszystkie transfery + noclegi z opłatami + przejazdy i bilety w programie + formalności + ubezpieczenie + 1800 zł jedzenie + 1200 zł rezerwa. Pokaż koszt całkowity, na osobę, odchylenie od budżetu, czas jazdy i lotów (wraz z przesiadkami), komfort i oceny programu. Oferty z brakami oznacz jako niekompletne; nie podstawiaj zera. Rozróżnij opcje potwierdzone oraz opcje warunkowe oparte na szacunkach. Porównaj minimum 3 różne warianty (jeśli dane na to pozwalają). Mój priorytet to: [WSTAW WŁASNY PRIORYTET]. Wybierz najlepszą ofertę i plan B. Pokaż wykres kosztów oraz czasów podróży. Pokaż najważniejsze linie kodu Pandas i NumPy, ale wyjaśnij wynik prostym językiem.

**Rezultat:** porównanie wariantów, uzasadniony wybór i plan B. Jeżeli budżet nie wystarcza, podaj lukę budżetową zamiast fikcyjnego rozwiązania. Zweryfikuj ręcznie koszt całkowity wybranego wariantu.

## 5. Efekt WOW: mapa i zmiana warunków (8 min)

**Prompt 5:**
> Stwórz realistyczny plan wyjazdu dzień po dniu na podstawie wybranych źródeł. Na mapie pokaż lotniska, nocleg i miejsca zwiedzania, a między nimi zaplanowane przejazdy. Korzystaj ze zweryfikowanych lokalizacji i rozkładów; jeśli nie możesz ustalić godziny lub trasy, oznacz brak. Przygotuj interaktywną mapę HTML z możliwością kliknięcia miejsc, ceną, datą i linkiem do źródła. Nie wymyślaj przebiegu tras: gdy nie ma zweryfikowanej trasy, pokaż wyłącznie punkty i opisz to. Udostępnij mapę do pobrania. Jeśli tło mapy wymaga internetu, powiedz to. Na końcu wykonaj symulację: wszystkie ceny lotów łącznie z bagażem rosną o 15%, kurs GBP/PLN rośnie o 5%, limit budżetu spada do 10 500 PLN. To scenariusz hipotetyczny, nie aktualne ceny. Przelicz wszystkie warianty bez zmiany rezerwy i terminu. Wskaż, czy wybór się zmienia i czego musiałbym się pozbyć lub jaki dodatkowy budżet jest potrzebny.

**Rezultat:** interaktywna mapa i analiza odporności planu na wzrost kosztów. Nie aktualizuj cen rynkowych o symulowane wartości w tabeli źródłowej; zapisz je w osobnym scenariuszu.

## 6. Finalny produkt (5 min)

**Prompt 6:**
> Przygotuj raport Excel zawierający arkusze: Zrodla, Loty, Noclegi, Atrakcje_i_transport, Porownanie, Kosztorys, Plan_5_dni, Scenariusz. W arkuszu źródeł zapisz URL, dostawcę, termin, walutę, moment odczytu i status potwierdzenia. Rozdziel wartości udokumentowane, szacunki i braki. Zapisz kurs NBP i jego datę. W raporcie pokaż pełny koszt, koszt na osobę, pozostałą kwotę do limitu i wynik po zmianie warunków. Dodaj krótką rekomendację i listę informacji do ponownej weryfikacji przed zakupem. Udostępnij plik XLSX. Jeśli nie możesz wygenerować Excela, utwórz tabele CSV do pobrania. Nie wykonuj żadnych rezerwacji ani płatności.

**Oddaj:**
- skoroszyt Excel (lub pliki CSV) z prawdziwymi danymi i źródłami,
- mapę HTML i harmonogram 5 dni,
- porównanie wariantów przed i po zmianie kosztów,
- własną rekomendację w 5 zdaniach.

## Kryteria oceny (100 pkt)

| Kryterium | Punkty |
|---|---:|
| Prawdziwe, sprawdzalne źródła i poprawne parametry ofert | 35 |
| Poprawność kalkulacji, brak podwójnego liczenia i zgodność ograniczeń | 30 |
| Optymalizacja, plan B i reakcja na zmianę | 20 |
| Mapa i czytelność raportu | 10 |
| Świadomość braków, szacunków i ograniczeń AI | 5 |

**Celem nie jest kupienie najtańszego biletu, ale zbudowanie wiarygodnego procesu pozyskiwania danych i podejmowania decyzji.**
