# SWPS – AI w biznesie | Dzień 1
## 20 ćwiczeń z ChatGPT – materiały uczestnika
19.12.2026 • poziom początkujący

### Instrukcja
1. Rozpakuj paczkę. Do każdego ćwiczenia załącz w ChatGPT wskazany plik z folderu `dane/` i wklej polecenie.
2. Pracuj w nowym czacie dla kolejnego pliku; w obrębie jednego zadania dopytuj i poprawiaj odpowiedzi.
3. Jeżeli funkcja analizy plików lub wykresów jest niedostępna na Twoim koncie, pracuj w parze lub poproś o demonstrację prowadzącego; nie przesyłaj danych prywatnych.
4. Sprawdź co najmniej jeden wynik lub twierdzenie na podstawie pliku. Nie pozwalaj AI uzupełniać braków bez uzgodnienia.
5. Zapisz rezultat. Nie musisz pisać kodu. Dane są całkowicie fikcyjne; nie używaj rzeczywistych danych osobowych ani poufnych.

Ćwiczenia są niezależne. Prowadzący wybiera zestaw na zajęcia; pozostałe są do samodzielnej pracy.

---

## 01. Detektyw danych: co nie zgadza się w sprzedaży?

**Plik:** `dane/01_sprzedaz.csv`  
**Orientacyjny czas:** 15 min

### Prompt do wklejenia

```text
Przeczytaj załączony plik. Wyjaśnij prostym językiem, co przedstawia każda kolumna. Podaj liczbę wierszy, unikalnych zamówień, identycznych duplikatów i braków w kolumnie koszt_pln. Wypisz identyfikatory zamówień z brakiem kosztu. Nie uzupełniaj danych i nie myl pustego kosztu z zerem. Zaproponuj bezpieczny sposób dalszej analizy i pokaż, które rekordy wymagają wyjaśnienia.
```

**Rezultat:** Krótki audyt jakości danych i lista identyfikatorów wymagających wyjaśnienia.

---

## 02. Raport dyrektora sprzedaży: gdzie naprawdę zarabiamy?

**Plik:** `dane/01_sprzedaz.csv`  
**Orientacyjny czas:** 20 min

### Prompt do wklejenia

```text
Usuń identyczne duplikaty. Oblicz przychód ze wszystkich unikalnych zamówień, a zysk i marżę wyłącznie na zamówieniach z kompletnym kosztem. W podziale na miasta podaj liczbę zamówień, pełny przychód, liczbę brakujących kosztów, przychód kompletnych rekordów, koszt, zysk i marżę (zysk / przychód kompletnych rekordów). Narysuj wykres zysku wg miast. Podaj trzy obserwacje i jedną rekomendację dla dyrektora. Wyraźnie zaznacz, że nie znamy pełnego zysku.
```

**Rezultat:** Tabela i wykres, 3 obserwacje oraz rekomendacja.

---

## 03. Marketing pod lupą: najskuteczniejsza kampania

**Plik:** `dane/02_marketing.csv`  
**Orientacyjny czas:** 12 min

### Prompt do wklejenia

```text
Przeanalizuj cały okres. Dla każdego kanału zsumuj kliknięcia, zamówienia, wydatki oraz przychód. Oblicz konwersję (zamówienia / kliknięcia), koszt zamówienia (wydatki / zamówienia) i ROAS (przychód / wydatki reklamowe). Przedstaw tabelę, dwa wykresy i ranking według ROAS. Wyjaśnij, dlaczego ROAS nie jest zyskiem firmy. Które kanały należałoby dokładniej zbadać przed zmianą budżetu?
```

**Rezultat:** Porównanie efektywności kanałów wraz z wykresami.

---

## 04. 10 tys. zł na reklamę: symulator decyzji

**Plik:** `dane/02_marketing.csv`  
**Orientacyjny czas:** 12 min

### Prompt do wklejenia

```text
Mamy dodatkowy budżet 10000 zł. Oblicz historyczny ROAS każdego kanału na podstawie sum całego okresu. Przygotuj trzy hipotetyczne warianty: (A) po 2500 zł na każdy kanał, (B) 5000 zł Google Ads i 5000 zł Meta Ads, (C) całość w kanale o najwyższym historycznym ROAS. Policz hipotetyczny przychód przy założeniu niezmienionego ROAS. Dodaj scenariusz, w którym ROAS każdego kanału spada o 20%. Pokaż porównanie i wyjaśnij, dlaczego nie jest to gwarantowana prognoza ani dowód przyrostowego wpływu reklamy.
```

**Rezultat:** Tabela 3 wariantów i test wrażliwości.

---

## 05. Klienci podzieleni na grupy: kto jest ważny?

**Plik:** `dane/03_klienci.csv`  
**Orientacyjny czas:** 12 min

### Prompt do wklejenia

```text
Przypisz każdego klienta do jednej z trzech rozłącznych grup: VIP, gdy przychód 12m wynosi co najmniej 15000 zł; Rozwojowy, gdy wynosi od 5000 do mniej niż 15000 zł; Pozostali, gdy poniżej 5000 zł. Policz liczebność, całkowity przychód oraz średnią liczbę zamówień w każdej grupie. Narysuj wykres udziału grup w przychodzie. Zaproponuj po jednej strategii obsługi dla każdej grupy. Nie utożsamiaj przychodu z zyskiem.
```

**Rezultat:** Segmentacja klientów z wykresem i trzema strategiami.

---

## 06. Akcja odzyskiwania klientów: wybór bez zgadywania

**Plik:** `dane/03_klienci.csv`  
**Orientacyjny czas:** 12 min

### Prompt do wklejenia

```text
Wskaż klientów spełniających jednocześnie trzy warunki: ostatni zakup co najmniej 120 dni temu, przychód 12m minimum 5000 zł i zgoda_marketingowa = TAK. Posortuj malejąco według przychodu i pokaż 10 pierwszych identyfikatorów, liczbę wszystkich kwalifikujących się klientów oraz sumę ich historycznych przychodów. Przygotuj jeden neutralny szablon wiadomości reaktywacyjnej. Nie prognozuj prawdopodobieństwa powrotu i nie twórz danych kontaktowych.
```

**Rezultat:** Lista priorytetów i szablon wiadomości.

---

## 07. Dostawa na czas? Audyt usług logistycznych

**Plik:** `dane/04_dostawy.csv`  
**Orientacyjny czas:** 12 min

### Prompt do wklejenia

```text
Zdefiniuj opóźnienie jako termin_real późniejszy niż termin_plan. Policz liczbę dostaw, liczbę i procent dostaw opóźnionych według przewoźnika. Dla opóźnionych przesyłek podaj średnią liczbę dni opóźnienia. Przygotuj wykres procentu opóźnionych dostaw i wskaż przewoźnika, który wymaga dalszej analizy. Nie twierdź, że przewoźnik jest przyczyną opóźnienia bez dodatkowych danych.
```

**Rezultat:** Ranking punktualności, wykres i rekomendacja weryfikacji.

---

## 08. Logistyka: tańszy przewoźnik nie zawsze znaczy lepszy

**Plik:** `dane/04_dostawy.csv`  
**Orientacyjny czas:** 12 min

### Prompt do wklejenia

```text
Dla każdego przewoźnika oblicz liczbę dostaw, średni koszt jednej dostawy oraz procent dostaw na czas (termin_real nie późniejszy niż termin_plan). Porównaj także wyniki według regionu i przewoźnika, ale osobno zaznacz grupy o mniej niż 10 dostawach. Zrób wykres koszt vs punktualność dla przewoźników. Napisz krótką notatkę do dyrektora logistyki: jakie dane są jeszcze potrzebne przed wyborem dostawcy?
```

**Rezultat:** Porównanie kosztu i jakości oraz notatka dla dyrektora.

---

## 09. Alarm magazynowy: co trzeba zamówić?

**Plik:** `dane/05_magazyn.csv`  
**Orientacyjny czas:** 12 min

### Prompt do wklejenia

```text
Przyjmij, że sprzedaż dzienna jest stała, brak dostaw w toku, brak zapasu bezpieczeństwa. Dla każdego SKU oblicz przewidywany popyt do dostawy = sprzedaz_dzienna_szt × czas_dostawy_dni. Oblicz niedobór = maksimum(0, popyt do dostawy - stan_szt). Wypisz 10 pozycji z największym dodatnim niedoborem, liczbę wszystkich zagrożonych pozycji oraz orientacyjny koszt uzupełnienia wszystkich niedoborów. Przy zerowej sprzedaży nie obliczaj pokrycia przez dzielenie przez zero.
```

**Rezultat:** Lista alarmów magazynowych, liczba pozycji, suma kosztu.

---

## 10. Black Friday: czy magazyn przetrwa wzrost popytu?

**Plik:** `dane/05_magazyn.csv`  
**Orientacyjny czas:** 12 min

### Prompt do wklejenia

```text
Dla każdego towaru policz niedobór przy obecnym popycie, przy wzroście o 25% i o 50%. Zaokrąglij popyt na cały okres dostawy w górę do pełnej sztuki; niedobór nie może być ujemny. Dla trzech scenariuszy pokaż liczbę SKU z niedoborem, łączną liczbę brakujących sztuk i koszt zakupu uzupełnienia. Dodaj wykres kosztów oraz krótką rekomendację dla kierownika magazynu. Podaj założenia i ograniczenia.
```

**Rezultat:** Tabela scenariuszy i wykres.

---

## 11. Finanse dla zarządu: kiedy rentowność się zmieniła?

**Plik:** `dane/06_finanse.csv`  
**Orientacyjny czas:** 18 min

### Prompt do wklejenia

```text
Oblicz miesięczny wynik operacyjny w uproszczeniu: przychody minus koszty zmienne i stałe. Porównaj lata 2025 i 2026: roczne przychody, koszty, wynik i marżę na podstawie sum. Pokaż wykres miesięcznego wyniku, wskaż miesiące ze stratą i najsłabszy miesiąc. Odróżnij obserwacje od hipotez. Czy rosnący przychód zawsze oznacza większy zysk?
```

**Rezultat:** Raport finansowy, wykres trendu, lista miesięcy stratnych.

---

## 12. Co, jeśli spadną przychody? Test odporności firmy

**Plik:** `dane/06_finanse.csv`  
**Orientacyjny czas:** 12 min

### Prompt do wklejenia

```text
Przyjmij listopad 2026 jako miesiąc bazowy. Załóż niezmienione koszty stałe i proporcjonalną zmianę kosztów zmiennych wraz z przychodem. Oblicz wynik przy sprzedaży na poziomie 100%, 90% i 80% wartości bazowej oraz próg rentowności (koszty stałe / (1 - udział kosztu zmiennego w przychodzie)). Pokaż tabelę oraz wyjaśnij, jakie założenia wpływają na wynik. Nie przedstawiaj symulacji jako prognozy.
```

**Rezultat:** Trzy warianty wyniku i próg rentowności.

---

## 13. Zakupy: wybór dostawcy bez dominacji najniższej ceny

**Plik:** `dane/07_oferty.csv`  
**Orientacyjny czas:** 18 min

### Prompt do wklejenia

```text
Najpierw odrzuć oferty, które nie spełniają obu warunków obowiązkowych: integracja=TAK i bezpieczenstwo=TAK. Dla pozostałych oblicz wynik w skali 0–100: 40 × (minimalna cena kwalifikujących się / cena oferty) + 30 × (minimalny czas kwalifikujących się / czas oferty) + 30 × (wsparcie oferty / maksymalne wsparcie kwalifikujących się). Posortuj malejąco. Pokaż również wykluczone oferty, ich przyczyny i informację o szkoleniu (nie jest punktowane). Oceniaj tylko podane dane, nie dopowiadaj jakości.
```

**Rezultat:** Ranking z punktacją i lista odrzuconych ofert.

---

## 14. Negocjacje z dostawcami: AI jako partner do rozmowy

**Plik:** `dane/07_oferty.csv`  
**Orientacyjny czas:** 15 min

### Prompt do wklejenia

```text
Wybierz dwie najtańsze oferty spośród spełniających integracja=TAK i bezpieczenstwo=TAK. Zrób tabelę ich różnic. Przygotuj dla każdej firmy po 4 pytania negocjacyjne odnoszące się do ceny, terminu, wsparcia i ewentualnego szkolenia. Następnie wciel się w przedstawiciela tańszej firmy i przeprowadź ze mną trzy rundy negocjacji, zadając po jednym pytaniu naraz. Nie traktuj symulowanych ustępstw jako prawdziwych deklaracji dostawcy.
```

**Rezultat:** Lista pytań i krótka symulacja rozmowy.

---

## 15. Centrum obsługi: które zgłoszenia wymagają poprawy?

**Plik:** `dane/08_obsluga.csv`  
**Orientacyjny czas:** 12 min

### Prompt do wklejenia

```text
Przyjmij SLA pierwszej odpowiedzi: Wysoki ≤ 60 minut, Normalny ≤ 180 minut, Niski ≤ 360 minut. Oblicz dla każdego priorytetu liczbę zgłoszeń, liczbę naruszeń SLA (czas większy od limitu) i procent spełnionych SLA. Porównaj średnią oraz medianę czasu odpowiedzi. Narysuj wykres procentu spełnionych SLA. Wskaż 3 działania usprawniające, ale nie obwiniaj konkretnych osób.
```

**Rezultat:** Tabela, wykres i lista propozycji usprawnień.

---

## 16. Głos klienta: wnioski z komentarzy i plan naprawczy

**Plik:** `dane/08_obsluga.csv`  
**Orientacyjny czas:** 12 min

### Prompt do wklejenia

```text
Przeanalizuj komentarze klientów. W obrębie każdej kategorii podaj liczbę zgłoszeń, średnią ocenę 1–5 i liczbę ocen 1–2. Zidentyfikuj powtarzające się motywy w komentarzach, cytując po jednym krótkim przykładzie z pliku. Zwróć uwagę na pozytywne wypowiedzi. Przygotuj 5 działań naprawczych i zaznacz, że zbieżność komentarza i oceny nie wyjaśnia przyczyny. Nie wymyślaj wypowiedzi klientów.
```

**Rezultat:** Zestawienie i plan poprawy doświadczenia klientów.

---

## 17. Zespół i obciążenie: analiza bez wchodzenia w prywatność

**Plik:** `dane/09_zespoly.csv`  
**Orientacyjny czas:** 12 min

### Prompt do wklejenia

```text
Dla każdego działu zsumuj godziny planowane, absencji i szkoleń w całym okresie. Oblicz wskaźnik absencji = godziny absencji / godziny planowane × 100 oraz godziny szkoleniowe na osobomiesiąc = godziny szkoleń / suma miesięcznych liczebności. Pokaż wykres absencji i tabelę. Wskaż, o co warto zapytać kierowników. Nie oceniaj osób i nie wnioskuj o przyczynach zdrowotnych.
```

**Rezultat:** Zestawienie działów oraz pytania do kierowników.

---

## 18. Plan szkoleń dla firmy: ile czasu możemy przeznaczyć?

**Plik:** `dane/09_zespoly.csv`  
**Orientacyjny czas:** 12 min

### Prompt do wklejenia

```text
Użyj tylko listopada 2026. Przyjmij nowy program 4 godzin szkolenia dla każdej osoby w dziale. Oblicz godziny programu, udział godzin programu w godzinach planowanych oraz uproszczone godziny pozostające po absencjach i nowym programie (planowane - absencje - nowy program). Zestaw działy i przygotuj propozycję harmonogramu w dwóch turach. Nie traktuj obliczenia jako pomiaru produktywności; zaznacz, że nie uwzględnia już odbytych szkoleń ani innych nieobecności.
```

**Rezultat:** Tabela obciążenia i proponowany harmonogram.

---

## 19. Z chaotycznych notatek do protokołu spotkania

**Plik:** `dane/10_notatki_spotkania.csv`  
**Orientacyjny czas:** 12 min

### Prompt do wklejenia

```text
Na podstawie załączonych notatek przygotuj protokół spotkania z sekcjami: potwierdzone ustalenia, hipotezy, ryzyka, kwestie otwarte i lista zadań. Dla każdego zadania podaj identyfikator źródłowy, temat, odpowiedzialnego i termin. Jeśli osoby lub terminu nie ustalono, napisz BRAK. Wskaż wszystkie zadania z brakującymi informacjami. Nie zmieniaj hipotez w uzgodnione decyzje i nie wymyślaj dat.
```

**Rezultat:** Protokół i tabela zadań z brakami oznaczonymi wprost.

---

## 20. Mail do klienta i kontrola obietnic

**Plik:** `dane/10_notatki_spotkania.csv`  
**Orientacyjny czas:** 15 min

### Prompt do wklejenia

```text
Napisz krótki profesjonalny e-mail do klienta po spotkaniu. Podsumuj tylko potwierdzone ustalenia, zapowiedz dalsze działania i osobno zapytaj o decyzje, które pozostają otwarte. Przy kwocie budżetu i liczbie uczestników użyj języka szacunkowego. Nie potwierdzaj zaproponowanej daty kolejnego spotkania. Po napisaniu wiadomości sporządź poza jej treścią tabelę kontroli: twierdzenie z maila, identyfikator notatki, status (potwierdzone / zadanie / niepotwierdzone).
```

**Rezultat:** Mail gotowy do przeczytania i tabela weryfikacji.

---

## Pliki ćwiczeniowe

| Plik | Zakres |
|---|---|
| `dane/01_sprzedaz.csv` | 182 wierszy danych; ćw. 1, 2 |
| `dane/02_marketing.csv` | 24 wierszy danych; ćw. 3, 4 |
| `dane/03_klienci.csv` | 120 wierszy danych; ćw. 5, 6 |
| `dane/04_dostawy.csv` | 160 wierszy danych; ćw. 7, 8 |
| `dane/05_magazyn.csv` | 60 wierszy danych; ćw. 9, 10 |
| `dane/06_finanse.csv` | 24 wierszy danych; ćw. 11, 12 |
| `dane/07_oferty.csv` | 6 wierszy danych; ćw. 13, 14 |
| `dane/08_obsluga.csv` | 120 wierszy danych; ćw. 15, 16 |
| `dane/09_zespoly.csv` | 36 wierszy danych; ćw. 17, 18 |
| `dane/10_notatki_spotkania.csv` | 10 wierszy danych; ćw. 19, 20 |
