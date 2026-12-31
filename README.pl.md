<!-- lang: pl -->
![Skanolia · Z kartki do PDF. Szukaj po treści. · Windows x64](docs/obrazy/okladka-pl.png)

[English](README.md) · **Polski** · [Deutsch](README.de.md) · [Русский](README.ru.md)

**[Wydania](https://github.com/xakune/skanolia/releases)**　·　[Podręcznik](podrecznik/pl.md)　·　[Jak działa program](ENGINEERING.pl.md)　·　[Pomoc](SUPPORT.pl.md)

## Skanuj, sprawdzaj i wyszukuj na swoim komputerze.

Skanolia zamienia papierowe dokumenty w pliki PDF z wyszukiwaniem. Skany zostają na Twoim dysku. W domu i w firmie korzystasz z programu bezpłatnie, bez reklam i zakładania konta.

> **Skanolia 1.0.1 Public Preview** · **[Pobierz dla Windows x64](https://github.com/xakune/skanolia/releases/tag/v1.0.1)**

### 01　Zeskanuj umowę najmu

Przed pierwszym skanem widzisz wybrane urządzenie i format kartki. Z tego samego ekranu otworzysz ostatnie dokumenty i narzędzia.

![Skanowanie i ostatnie dokumenty w ciemnym motywie morskim](docs/obrazy/1-skanuj-pl.png)

*Zrzuty pokazują program na przykładowych danych. Kliknij obraz, aby zobaczyć szczegóły.*

### 02　Trzy strony, jeden plik

Sprawdź kolejność stron, obróć kartkę lub popraw kadr. Przy zapisie włącz rozpoznawanie tekstu, żeby móc wyszukiwać słowa w pliku PDF.

![Podgląd trzech stron przed zapisaniem umowy w jasnym motywie](docs/obrazy/2-sprawdz-pl.png)

### 03　Odszukaj zapis o kaucji

Wpisz **kaucja**, a znajdziesz umowę po treści. Możesz też filtrować dokumenty według daty i zaczernić dane na osobnej kopii przed wysłaniem.

![Biblioteka przykładowych dokumentów z miniaturami i datami](docs/obrazy/3-dokumenty-pl.png)

<details>
<summary>Zobacz wynik wyszukiwania</summary>

![Wyszukiwanie słowa kaucja zwraca przykładową umowę najmu](docs/obrazy/4-szukaj-pl.png)

</details>

## Jak działa program

Skanolia odczytuje tekst lokalnie. Jeśli nie znajdzie słów, może ponowić próbę na tymczasowej kopii o podwyższonym kontraście. Oryginalny skan pozostaje bez zmian.

**[Architektura i wyniki testów](ENGINEERING.pl.md)** · [Historia zmian](CHANGELOG.pl.md) · [Prywatność](PRIVACY.pl.md)

## Instalacja w Windows

**Który plik wybrać?**

- Na własny komputer　**`Skanolia-Setup.exe`**
- Dla administratorów　**[`Skanolia.msi`](DEPLOY.md)**

**Wymagania**

- Komputer z 64-bitowym Windows 11 i procesorem Intel lub AMD. Instalator przyjmuje też Windows 10 (wersja 22H2), ale zgodność z tym systemem nie została jeszcze sprawdzona.
- Drukarka ze skanerem podłączona kablem USB albo do tej samej sieci domowej. Niektóre potrzebują sterownika od producenta.

Nie zakładasz konta i nie podajesz hasła administratora.

**Instalatory EXE i MSI nie mają podpisu cyfrowego. Windows może wyświetlić ostrzeżenie o nieznanym wydawcy.** Przed otwarciem pliku [sprawdź sumę SHA-256](SECURITY.pl.md#czy-to-właściwy-plik). Suma pozwala porównać zawartość pliku. Nie potwierdza tożsamości wydawcy. Jeśli wynik się różni, Windows blokuje instalację lub masz wątpliwości, przerwij instalację. Nie wyłączaj zabezpieczeń.

1. Pobierz `Skanolia-Setup.exe` z [listy wydań](https://github.com/xakune/skanolia/releases/tag/v1.0.1).
2. Otwórz plik i kliknij „Zainstaluj”.
3. Przeczytaj warunki. Możesz zapisać kopię. Jeśli się zgadzasz, zaznacz pole akceptacji i kliknij **Kontynuuj**.
4. Znajdź Skanolię w menu Start.

Instalujesz na wielu komputerach? Do tego jest plik `Skanolia.msi`. [Instrukcja dla administratora](DEPLOY.md).

## Prywatność i ograniczenia

Skanolia zapisuje skany na Twoim dysku. Pliki nie są szyfrowane przez program. Dostęp do nich chroni Twoje konto Windows.

Połączony program AI może wysłać strony do swojej firmy. Skanolia zasłania rozpoznane numery, ale może któryś przeoczyć, a nazwisk nie zasłania. Więcej w [informacji o prywatności](PRIVACY.pl.md).

W próbach z Canon TS3300 pobraliśmy obraz z szyby przez nieszyfrowane połączenie HTTP. Przed poprawką OCR przy 300 dpi odczytał wszystkie 9 fraz kontrolnych na prostym wydruku, ale na innej stronie nie wykrył słów. Po poprawce testy na sztucznych przykładach nadal wykazują błędy na paskowanym tle. Sprawdź odczyt przed użyciem i zachowaj oryginał.

<details>
<summary>Zakres testów przed wydaniem</summary>

- Na Windows 11 sprawdziliśmy skanowanie z szyby jednego urządzenia sieciowego Canon TS3300. Podajnika i kabla USB nie sprawdzono.
- Pozostają testy na Windows 10 i z zewnętrznymi programami AI.
- Wersja na macOS nie była testowana na sprzęcie Apple. Ma też mniej funkcji: skanuje tylko skanerem w sieci, nie odczytuje tekstu i nie łączy się z AI.
- Obserwowaliśmy zdarzenia sieciowe .NET w testach syntetycznych oraz podczas trzech osobnych prób pobierania strony ze skanera Canon TS3300 przez HTTP. To częściowy pomiar.
- Teksty niemieckie i rosyjskie czekają na weryfikację przez rodzimych użytkowników tych języków.

Przechowuj osobną kopię zapasową ważnych dokumentów.

</details>

## Pomoc i warunki

Zajrzyj do [podręcznika](podrecznik/pl.md), a potem [napisz do nas](SUPPORT.pl.md). Nigdy nie dołączaj prawdziwego skanu.

Kod źródłowy pozostaje zamknięty. Programu nie wolno modyfikować ani sprzedawać. Udostępniaj link do oficjalnych wydań. [Warunki korzystania](EULA.pl.md)

---

Autor i wydawca **Sebastian Tylkowski** · support@xakune.com
