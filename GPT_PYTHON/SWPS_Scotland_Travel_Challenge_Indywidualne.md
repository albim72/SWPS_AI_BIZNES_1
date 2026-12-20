# SCOTLAND TRAVEL CHALLENGE
## Zadanie indywidualne | AI w biznesie – Uniwersytet SWPS

**Czas:** 35–45 minut.  
**Narzędzia:** ChatGPT; Pandas i NumPy mogą działać w tle. Nie jest wymagana znajomość programowania.

### Sytuacja

Jesteś organizatorem pięciodniowego wyjazdu do Szkocji dla czterech dorosłych. Masz 12 000 zł i chcesz wybrać najlepszy wariant, uwzględniając cenę, komfort, przyrodę, kulturę i czas podróży. Twoim zadaniem jest **samodzielnie** przeprowadzić analizę z pomocą AI i uzasadnić decyzję.

To ćwiczenie indywidualne, choć planowana podróż jest dla czterech osób.

### Warunki

- Wylot z Warszawy; jeden lot w obie strony, cztery noce i jeden pakiet atrakcji na dni 2–4.
- Wybierz jedną bazę: Edynburg lub Glasgow. Lot, nocleg i pakiet muszą dotyczyć tej samej bazy.
- Wszystkie podane ceny dotyczą łącznie czterech osób, a nie jednej osoby.
- Lot przylatuje w dniu 1 i odlatuje w dniu 5. Pakiet atrakcji obejmuje przejazdy i wejścia opisane na dni 2–4.
- Dodaj 1 800 zł na jedzenie i 1 200 zł rezerwy.
- Łączny budżet, wraz z rezerwą: maksymalnie 12 000 zł. Minimalny komfort: 3/5.
- Czas podróżowania = czas lotów w obie strony (z przesiadkami w ujęciu danych) + godziny przejazdów w pakiecie. Nie uwzględnia innych lokalnych przejazdów ani czasu na lotniskach.
- Dane są fikcyjne, przeznaczone do ćwiczenia. Nie oznaczają rzeczywistych ofert, dostępności ani cen.

## Dane do analizy

Wszystkie trzy tabele są w tym pliku. Załącz go bezpośrednio do ChatGPT; nie potrzebujesz dodatkowych plików. W razie problemu skopiuj poniższe bloki do rozmowy i podaj ich nazwy.

### Tabela 1. Loty (z Warszawy w obie strony)

```csv
id_lotu,baza,koszt_lotow_pln,transfer_lotniskowy_pln,czas_lotow_rt_h,przesiadki_rt
L01,Edynburg,2900,320,5.5,0
L02,Edynburg,2450,320,10.0,2
L03,Edynburg,3550,320,5.5,0
L04,Glasgow,2650,280,6.0,0
L05,Glasgow,2300,280,11.0,2
L06,Glasgow,3250,280,6.0,0
```

### Tabela 2. Noclegi (4 noce)

```csv
id_noclegu,baza,typ,koszt_4_nocy_pln,komfort_1_5,do_centrum_min
N01,Edynburg,Apartament ekonomiczny,2800,3,25
N02,Edynburg,Hotel centralny,3650,4,8
N03,Edynburg,Hotel premium,4500,5,4
N04,Glasgow,Apartament ekonomiczny,2500,3,25
N05,Glasgow,Hotel centralny,3300,4,8
N06,Glasgow,Hotel premium,4100,5,5
```

### Tabela 3. Pakiety zwiedzania (3 dni)

```csv
id_pakietu,baza,dzien_2,dzien_3,dzien_4,koszt_pln,natura_1_5,kultura_1_5,godziny_przejazdow
A01,Edynburg,Old Town i Royal Mile,Stirling,Loch Lomond,1350,3,5,7
A02,Edynburg,Edynburg,Glencoe,Loch Ness i trekking,2400,5,3,14
A03,Edynburg,Edynburg,Stirling,North Berwick,1750,4,4,5
A04,Glasgow,Muzea Glasgow,Stirling,Loch Lomond,1250,3,4,6
A05,Glasgow,Glasgow,Glencoe,Loch Ness,2200,4,3,12
A06,Glasgow,Glasgow,Loch Lomond,Stirling,1650,4,4,8
```


## Krok 1. Poznaj dane (5 min)

> Jesteś moim analitykiem i biurem podróży. Odczytaj trzy tabele CSV zawarte w załączonym Markdown. Wyjaśnij prostymi słowami, co przedstawiają kolumny. Sprawdź liczbę opcji i kompletność danych. Utwórz wszystkie możliwe kombinacje jednego lotu, jednego noclegu i jednego pakietu, tylko jeśli mają tę samą bazę. Pokaż liczbę kombinacji. Nie dodawaj fikcyjnych ofert i nie zmieniaj cen.

**Rezultat:** lista poprawnych kombinacji i krótki opis danych.

## Krok 2. Zbuduj kosztorys (7 min)

> Dla każdej zgodnej kombinacji policz pełny koszt: loty + transfer lotniskowy + nocleg na 4 noce + pakiet + 1 800 zł jedzenie + 1 200 zł rezerwa. Policz również koszt na jedną osobę, całkowity czas lotów i przejazdów w pakiecie oraz pozostałą kwotę do limitu 12 000 zł. Odrzuć kombinacje poza budżetem i z komfortem poniżej 3/5. Podaj liczbę wykonalnych opcji oraz pokaż dokładny kosztorys wybranego przykładu. Użyj Pandas do obliczeń, jeśli masz taką możliwość.

**Rezultat:** tabela wykonalnych ofert. Sprawdź samodzielnie dodawanie kosztów dla dwóch wierszy.

## Krok 3. Wybierz najlepszą podróż (10 min)

Wybierz **jeden własny priorytet**: minimalna cena, maksymalna ocena natury, maksymalna ocena kultury, minimalny czas podróży lub maksymalny komfort (przy remisie w komforcie krótszy czas do centrum). W pozostałych remisach rozstrzygaj niższym kosztem, potem krótszym czasem podróżowania, a następnie ID lotu, noclegu i pakietu.

> Porównaj wszystkie wykonalne oferty. Pokaż mi najlepszy wariant dla każdego z pięciu priorytetów: cena, przyroda, kultura, czas i komfort. Następnie wybierz najlepszy wariant według mojego priorytetu: [WSTAW SWÓJ PRIORYTET]. Pokaż co najmniej trzy różne warianty, ich ID lotu, noclegu i atrakcji, bazę, całkowity koszt, koszt na osobę, pozostały budżet, ocenę natury, kultury, komfort i czas. Utwórz wykres porównujący ceny i osobny wykres czasu. Wskaż główny wariant i plan B. Uzasadnij wybór na podstawie liczb.

**Rezultat:** tabela i dwa wykresy. Wyjaśnij, dlaczego najtańsza oferta nie zawsze jest dla Ciebie najlepsza.

## Krok 4. Przygotuj pięciodniowy plan (5 min)

> Na podstawie wybranego wariantu przygotuj plan podróży dzień po dniu. Dzień 1: przylot i dojazd do noclegu. Dni 2–4: atrakcje zgodnie z zakupionym pakietem. Dzień 5: wyjazd i powrót. Podaj kosztorys i plan B. Nie wymyślaj godzin lotów, nazw hoteli ani dodatkowych atrakcji, których nie zawiera zbiór. Przygotuj również zestawienie do pobrania w Excelu z arkuszami Oferty, Kosztorys i Plan podróży.

**Rezultat:** gotowy harmonogram i skoroszyt XLSX. Jeśli ChatGPT nie może utworzyć pliku, poproś o tabelę CSV do skopiowania.

## Krok 5. Niespodziewana zmiana warunków (7 min)

**Otwórz ten etap dopiero po dokonaniu pierwszego wyboru!**

Ceny wszystkich lotów wzrosły o **15%**. Transfery, noclegi i pakiety nie zmieniły ceny. Nowy limit budżetu to **10 500 zł** wraz z jedzeniem i rezerwą.

> Zachowaj wszystkie wcześniejsze warunki, ale podnieś koszt samych lotów o 15% i zmniejsz łączny budżet do 10 500 zł. Użyj Pandas lub NumPy i ponownie przelicz wszystkie kombinacje. Podaj liczbę wykonalnych wariantów. Sprawdź, czy moja poprzednia oferta nadal mieści się w limicie. Jeśli nie, wybierz nową zgodnie z moim wcześniejszym priorytetem. Porównaj przed i po: bazę, ID, koszt, czas, komfort oraz różnicę w cenie. Pokaż nowy kosztorys oraz plan B, jeśli istnieje. Nie usuwaj rezerwy i nie zmieniaj samodzielnie pozostałych warunków.

**Rezultat:** decyzja po zmianie warunków oraz krótka odpowiedź, z czego musiałeś zrezygnować lub co udało się zachować.

## Krok 6. Wniosek (3 min)

Napisz własnymi słowami:
1. Jaką ofertę ostatecznie wybrałeś i dlaczego?
2. Co dało Ci wykorzystanie AI do porównania wszystkich kombinacji?
3. Które informacje musiałbyś zweryfikować w rzeczywistych ofertach przed rezerwacją?

### Co oddać

- Tabelę ofert i porównanie minimum trzech wariantów.
- Plan wyjazdu na pięć dni wraz z kosztorysem i planem B.
- Dwa wykresy i analizę zmiany warunków.
- Końcową rekomendację (maksymalnie 5 zdań).

**Ocena (100 pkt):** poprawność obliczeń i ograniczeń 40, wybór i uzasadnienie 25, wykorzystanie ChatGPT 15, ręczna weryfikacja 10, czytelność raportu 10.

Nie chodzi o napisanie kodu. Chodzi o dobre sformułowanie problemu, sprawdzenie danych, porównanie możliwych decyzji i zmianę planu po otrzymaniu nowych informacji.
