<!-- lang: pl -->
# Bezpieczeństwo

[English](SECURITY.md)

## Jak zgłosić lukę w bezpieczeństwie?

Napisz prywatnie na support@xakune.com. W temacie wpisz „Bezpieczeństwo Skanolii”. Nie publikuj szczegółów luki.

Podaj wersję, swoje kroki i skutek. Używaj wymyślonych stron, nigdy prawdziwego skanu.

Po sprawdzeniu zgłoszenia odpowiemy e-mailem. Informację o poprawce znajdziesz w oficjalnym wydaniu. Nie publikujemy danych zgłaszającego.

## Która wersja dostaje poprawki?

Najnowsza. Skanolia sama nie szuka nowych wersji, więc co jakiś czas zajrzyj do [listy wydań](https://github.com/xakune/skanolia/releases). Powiadomienia e-mail włączysz na tej stronie: Watch › Custom › Releases (potrzebne konto GitHub).

## Czy to właściwy plik?

Każdy plik ma sumę kontrolną, czyli długi ciąg 64 liter i cyfr. Porównaj dwa takie ciągi.

1. Ze strony wydania pobierz i otwórz plik `SHA256SUMS.txt`. Znajdź w nim wiersz z nazwą `Skanolia-Setup.exe`.
2. Otwórz menu Start, wpisz PowerShell i naciśnij Enter.
3. Skopiuj poniższą linię, wklej ją w nowym oknie i naciśnij Enter.
4. Porównaj wynik z wierszem znalezionym w kroku 1. Wielkość liter nie ma znaczenia.

```powershell
(Get-FileHash -Algorithm SHA256 -LiteralPath "$env:USERPROFILE\Downloads\Skanolia-Setup.exe").Hash
```

Dla instalacji MSI wykonaj te same kroki z nazwą `Skanolia.msi`. Sprawdź również `EULA.txt` przed akceptacją. Wybierz wiersz odpowiadający każdej nazwie pliku.

Czerwony napis zwykle oznacza, że pliku nie ma w folderze Pobrane. Ciągi się różnią? Nie otwieraj pliku i pobierz go jeszcze raz.

Nie wiesz, jak to zrobić? Poproś kogoś, kto się na tym zna, albo poczekaj na wersję z podpisem.

Suma pozwala porównać zawartość pliku. Nie potwierdza tożsamości wydawcy. Jeśli wynik się różni, Windows blokuje instalację lub masz wątpliwości, przerwij instalację. Nie wyłączaj zabezpieczeń.

## Jakie są znane ograniczenia?

**Na komputerze**

- Skanolia nie szyfruje skanów, dokumentów ani ustawień. Tekst do szukania szyfruje Windows, ale programy na Twoim koncie nadal mogą go otworzyć.
- Części, które czytają strony i kody, działają osobno od okna, z limitem czasu i pamięci. Mają jednak te same prawa do plików co Twoje konto.
- Kopię zapasową bez kodu ktoś może uszkodzić albo podmienić. Skanolia zauważy uszkodzenie, a podróbki nie. Przywracaj tylko kopie, którym ufasz.
- Podpowiedzi do zaczerniania mogą przeoczyć numer. Nazwisk, adresów i pisma ręcznego program nie szuka. Oryginał zostaje.

**Ze skanerami**

- Skanolia zapamiętuje klucz skanera w sieci, gdy pierwszy raz z niego korzystasz. Tego pierwszego połączenia nie da się sprawdzić.
- Gdy pod adresem Twojego skanera odezwie się urządzenie z innym kluczem, Skanolia je odrzuca i pyta. Do Twojej odpowiedzi nic z niego nie skanuje. Tak samo wygląda Twój skaner po naprawie lub resecie. Jeśli nic takiego się nie działo, kliknij „Nie łącz”.
- Nazwę urządzenia w sieci może podać każdy, więc sama nazwa niczego nie dowodzi. Skaner zresetowany może pojawić się na liście jako nowy.
- Skaner bez szyfrowania wysyła strony, które inne osoby w tej samej sieci mogą odczytać lub zmienić. Skanolia łączy się z nim dopiero, gdy wpiszesz jego adres i się zgodzisz. Poznaje go tylko po adresie i po tym, co sam o sobie mówi.
- Gdy skaner odmówi Skanolii, a jest też dodany w Windows, stronę może odebrać Windows przez sterownik. Czy idzie zaszyfrowana, zależy wtedy od Windows i sterownika. Skanolia tego nie sprawdza.
- Tych zabezpieczeń nikt nie próbował jeszcze na prawdziwych skanerach.

**Z programami AI**

- Zasłanianie numerów może coś przeoczyć. To nie jest gwarancja. Nazwiska, adresy i kwoty zostają widoczne, jeśli ich nie zasłonisz. Pytanie o dokument wyślesz dopiero po obejrzeniu albo pominięciu każdej strony.
- Gdy pokażesz całą bibliotekę, program AI sam wybiera strony dokumentów z listy „Moje dokumenty”, a podglądu nie ma. Jeśli dokument zaczerniono w osobnej kopii, AI może zobaczyć jego pełną stronę.
- Ukryty tekst na skanie może próbować zmylić połączony program. Skanolia tego nie wykluczy.
- Program, który umie wykonywać polecenia, może otworzyć skany z pominięciem Skanolii.

**W tej wersji**

- Nie ma podpisu cyfrowego.
- Kodu nie przeglądał nikt spoza projektu.
- Wersja na Maca nie była jeszcze uruchomiona na prawdziwym Macu. Skanuje tylko skanerem w sieci, nie odczytuje tekstu i nie łączy się z AI.
