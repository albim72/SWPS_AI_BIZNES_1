# GLOBAL LIVE INTELLIGENCE — SWPS | AI w biznesie

**Zadanie zespołowe: 35–45 minut.** Wasza firma ma centra operacyjne w różnych częściach świata. Dzisiaj stworzycie prototyp centrum monitorowania zdarzeń na podstawie autentycznych, aktualizowanych danych sejsmicznych. Nie piszecie kodu samodzielnie: polecenia wykonujecie w ChatGPT, ale sprawdzacie wyniki. To ćwiczenie analityczne, nie system ostrzegania ani podstawa prawdziwych decyzji o bezpieczeństwie.

## Źródła — dane na żywo

- **USGS — ostatnie 7 dni (GeoJSON):** https://earthquake.usgs.gov/earthquakes/feed/v1.0/summary/all_week.geojson
- **USGS — ostatnie 24 godziny (CSV):** https://earthquake.usgs.gov/earthquakes/feed/v1.0/summary/all_day.csv
- **Wersja CSV ostatnich 7 dni:** https://earthquake.usgs.gov/earthquakes/feed/v1.0/summary/all_week.csv
- Dokumentacja: https://earthquake.usgs.gov/earthquakes/feed/v1.0/geojson.php oraz https://earthquake.usgs.gov/earthquakes/feed/v1.0/csv.php

USGS odświeża strumienie co minutę. Opóźnienia i korekty są możliwe. Zacznijcie od siedmiodniowego strumienia GeoJSON. Jeżeli ChatGPT nie może pobrać pliku z sieci, otwórzcie adres CSV w przeglądarce, pobierzcie plik i załączcie go do rozmowy. Zapiszcie czas pobrania (UTC). Nie używajcie przykładowych lub wymyślonych danych jako rzeczywistych.

## Krok 1 — Przechwyć dane (5 min)

> Pobierz aktualny plik GeoJSON z https://earthquake.usgs.gov/earthquakes/feed/v1.0/summary/all_week.geojson i użyj Pandas do zamiany go na tabelę. Zapisz snapshot A w CSV. Podaj czas pobrania UTC, czas wygenerowania feedu (metadata.generated, jeśli dostępny), liczbę zdarzeń, zakres dat, przykładowe 5 rekordów, listę kolumn, braki, duplikaty ID. Zachowaj id, time, updated, mag, place, type, latitude, longitude, depth. W GeoJSON kolejność współrzędnych to longitude, latitude, depth. Jeśli nie możesz pobrać danych, poproś o aktualny plik CSV. Nie wymyślaj wyników.

Rezultat: działający plik snapshot_A.csv i potwierdzony czas pobrania. Jeśli jest CSV, czas wygenerowania feedu może być niedostępny; odnotuj to.

## Krok 2 — Obraz świata (5 min)

> Na podstawie snapshot A wybierz tylko zdarzenia typu earthquake. Nie imputuj brakującej magnitudy. Pokaż liczbę trzęsień, liczbę z magnitudą co najmniej 4,5, trzy najwyższe magnitudy z miejscem i czasem UTC, rozkład liczby zdarzeń według dnia UTC oraz głębokości. Oblicz też zdarzenia z ostatnich 24 godzin względem czasu A. Podaj liczbę rekordów wykluczonych i wyjaśnij, że brak danych nie jest zerem. Utwórz dwa czytelne wykresy. Wszystkie liczby muszą wynikać z danych.

Rezultat: trzy najważniejsze liczby i dwa wykresy. Magnituda opisuje wielkość zdarzenia, nie przesądza o jego skutkach.

## Krok 3 — Zbuduj interaktywny radar (10 min)

> Utwórz samodzielny plik HTML z interaktywną mapą świata na podstawie snapshot A. Zaznacz każdy poprawnie zlokalizowany wstrząs. Rozmiar i kolor punktu niech zależą od magnitudy: poniżej 3, 3 do poniżej 4,5, 4,5 do poniżej 6, 6 i więcej, brak osobno. Po kliknięciu pokaż miejsce, UTC, magnitudę i głębokość w km. Dodaj filtr minimalnej magnitudy, licznik widocznych zdarzeń i znacznik czasu danych. Jeżeli możesz, dodaj suwak czasu lub animację. Nie wysyłaj danych do zewnętrznego serwisu analitycznego. Udostępnij HTML i opisz sposób otwarcia. Jeśli tło mapy wymaga internetu, powiedz to wprost.

Rezultat: radar_swiata.html. Otwórzcie go w przeglądarce, przybliżcie mapę i kliknijcie wybrane zdarzenie.

## Krok 4 — Z perspektywy biznesu (7 min)

Przyjmijcie pięć umownych punktów referencyjnych firmy (współrzędne przybliżone): Tokio 35,68 N / 139,69 E; Los Angeles 34,05 N / 118,24 W; Stambuł 41,01 N / 28,98 E; Santiago 33,45 S / 70,67 W; Wellington 41,29 S / 174,78 E.

> Użyj NumPy i Pandas. Dla każdej z pięciu lokalizacji oblicz odległość po powierzchni Ziemi do wszystkich trzęsień ze snapshot A (wzór haversine, promień Ziemi 6371 km). Zlicz zdarzenia w promieniu 500 km, w tym z magnitudą co najmniej 4,5. Wskaż najbliższe zdarzenie i największą magnitudę w promieniu 500 km, jeśli jest dostępna. Pokaż tabelę oraz punkty referencyjne na mapie. Wyjaśnij, że odległość i magnituda to jedynie wskaźniki do dalszej weryfikacji, a nie ocena zagrożenia ani szkód. Nie sugeruj zamknięcia obiektów na tej podstawie.

Rezultat: pięć wierszy w tabeli, porównanie lokalizacji, 2 pytania do lokalnych zespołów operacyjnych. Próg 500 km jest umownym parametrem ćwiczenia, nie granicą zagrożenia.

## Krok 5 — Aktualizacja na żywo (5 min)

> Pobierz PONOWNIE bieżący siedmiodniowy strumień USGS, zapisz snapshot B razem z czasem pobrania UTC. Porównaj A i B po ID. Wypisz nowe ID, ID nieobecne w B i zmienione rekordy (mag, place, depth, updated). Rozróżnij nowe zdarzenie od korekty wcześniej opublikowanych danych i od wypadnięcia z ruchomego okna. Nie traktuj braku różnic jako błędu. Aktualizuj mapę z B i wyróżnij nowe punkty. Podaj dokładnie, co się zmieniło. Gdy nie masz dostępu do sieci, poproś o drugą świeżo pobraną kopię CSV.

Rezultat: rzeczywisty monitoring zmian. Jeżeli w trakcie ćwiczenia nie było zmian, pokażcie komunikat „Brak zmian między snapshotami”, nie wymyślajcie zdarzeń.

## Krok 6 — Finał: produkt dla zarządu (3 min)

> Przygotuj raport Excel: źródło i godziny pobrania, podsumowanie ostatnich 24 h i 7 dni, pięć lokalizacji, nowe/zmienione zdarzenia oraz oczyszczone dane. Dodaj trzy wnioski do dalszej weryfikacji oraz dwie istotne luki informacyjne. Udostępnij XLSX. Zakończ jednozdaniowym objaśnieniem, dlaczego bieżący strumień i mapa nie są samodzielnym systemem ostrzegania.

**Oddajcie:** mapę HTML, raport XLSX i 90-sekundową prezentację: co zobaczyliście, co się zmieniło, czego nie wiadomo. Nie przesyłajcie prywatnych danych firmy.

---

Dane: U.S. Geological Survey (USGS), Earthquake Hazards Program. Strumienie: bezpłatny publiczny dostęp. Wnioski wyłącznie w ramach ćwiczenia.
