# Skanolia od środka

[English](ENGINEERING.md) · [Powrót do programu](README.pl.md)

**1.0.1 · Windows x64**　/　C# · .NET 10 · Avalonia

## Co dzieje się ze stroną

**Skanowanie**

Warstwa urządzeń oddziela komunikację ze skanerem od interfejsu. W testach można wprowadzić przykładową stronę bez dostępu do urządzeń użytkownika.

**Edycja**

Obrót i kadrowanie zmieniają widok dokumentu. Oryginał pozostaje dostępny. Zaczernienia trafiają do osobnej kopii.

**Odczyt**

Lokalny proces OCR zwraca słowa i ich położenie. Skanolia zachowuje powiązanie tekstu z obrazem również po obrocie.

**Zapis**

Użytkownik wybiera PDF z warstwą tekstową. Jeśli nazwa pliku jest zajęta, program dodaje numer.

## Jak sprawdziliśmy poprawkę OCR

Na jednolitym polu z ciemnym tekstem silnik potrafił zwrócić pusty wynik. Gdy tak się stanie, program porównuje jasność pikseli z ich otoczeniem i może odczytać kopię roboczą jeszcze raz. Pierwszy niepusty wynik pozostaje bez zmian. Obie próby dzielą limit 90 sekund. Odpowiedź procesu jest ograniczona do 2 MiB na próbę. Ta zmiana dotyczy odczytu dokumentu. Ścieżka dla AI zachowuje pojedynczy przebieg.

**24 obrazy syntetyczne × 2 języki OCR**. Na każdym obrazie umieszczono tę samą frazę. Sprawdziliśmy, czy cały napis po normalizacji znalazł się w wyniku. Każde tło występuje w trzech odcieniach i dwóch rozmiarach pisma.

| Tło | Przed | Po |
| --- | ---: | ---: |
| Jednolite pole | 2/12 | 11/12 |
| Gradient | 2/12 | 12/12 |
| Paski | 2/12 | 4/12 |
| Jasny tekst na ciemnym tle | 12/12 | 12/12 |
| **Razem** | 18/48 | 39/48 |

Na paskowanym tle poprawnie odczytano tylko 4 z 12 przykładów. To mała próba rozpoznawania jednej frazy. Nie określa skuteczności OCR dla innych dokumentów. Zawsze porównuj odczyt z oryginałem.

## Zakres weryfikacji

- Zaliczyliśmy 251 wybranych sprawdzeń w 21 grupach, między innymi anulowanie, błędne odpowiedzi OCR, eksport oraz ograniczenia dostępu do dokumentów. To część zestawu testów.
- W 105 dodatkowych próbach na danych syntetycznych wynik filtra kontrastu był zgodny piksel po pikselu z niezależnym obliczeniem. Sprawdzono też decyzję o ponowieniu odczytu. Próba nie mierzy skuteczności rozpoznawania słów.
- Przed zmianą OCR sprawdziliśmy skaner sieciowy Canon TS3300 w Windows 11. Po zmianie użyliśmy wyłącznie obrazów syntetycznych. Nie potwierdziliśmy obsługi USB ani podajnika na sprzęcie.
- Przygotowany MSI zawierał 277 plików zgodnych bajt po bajcie ze zbiorem wejściowym. Pełny cykl instalacji na czystym Windows pozostaje do sprawdzenia.

## Materiały wydania

Wykaz składników w formacie CycloneDX to `skanolia.cdx.json`. Informacje o bibliotekach znajdują się w `THIRD_PARTY_NOTICES.md`. Instalatory nie mają podpisu cyfrowego. Porównanie SHA-256 nie potwierdza tożsamości wydawcy.

[Weryfikacja plików](SECURITY.pl.md) · [Prywatność](PRIVACY.pl.md) · [Warunki](EULA.pl.md)