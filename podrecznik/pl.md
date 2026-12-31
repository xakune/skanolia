# Podręcznik Skanolii

Skanolia skanuje kartki i zapisuje je jako PDF na Twoim komputerze. Każdy temat to jedno zadanie. Znajdź swoje i zacznij od pierwszego kroku.

**Pogrubione** słowa to napisy, które widzisz na ekranie.

**Skanolia 1.0.1 · Windows x64** · Aktualizacja podręcznika 2026-12-31

Skanujesz pierwszy raz? Przeczytaj tylko dwa tematy: [Jak zainstalować program?](#install) i [Zeskanuj jedną kartkę](#one-page).

Zaczynasz

- [Jak zainstalować program?](#install)
- [Co jest gdzie w oknie?](#window)
- [Zeskanuj jedną kartkę](#one-page)

Więcej kartek

- [Kilka kartek w jednym pliku PDF](#many-pages)
- [Zeskanuj stos kartek z podajnika](#feeder)
- [Zmień kolor, jakość i rozmiar papieru](#scan-settings)

Popraw stronę

- [Strona jest do góry nogami](#rotate)
- [Strona jest krzywa albo ma brzydkie brzegi](#crooked)
- [Program pyta, czy poprawić stronę](#question)
- [Usuń stronę albo zacznij od nowa](#remove-page)

Zapis i dokumenty

- [Nazwij i zapisz dokument](#save)
- [Gdzie jest mój plik?](#where-file)
- [Znajdź dokument sprzed miesiąca](#find)
- [Otwórz i przeczytaj dokument](#read)
- [Wydrukuj dokument](#print)
- [Wyślij dokument e-mailem](#email)
- [Usuń dokument i cofnij](#delete)

Narzędzia

- [Gdzie są narzędzia?](#tools)
- [Skopiuj tekst ze skanu](#text)
- [Rozdziel dokument na osobne pliki](#split)
- [Zaczernij dane na kopii](#black-out)
- [Odczytaj kod QR lub kreskowy](#codes)
- [Znajdź takie same skany](#same)
- [Ustaw przypomnienie](#reminders)
- [Zrób kopię zapasową](#backup)
- [Zrób kopię z kodem](#backup-code)
- [Przywróć dane z kopii](#restore)

Pytania do AI

- [Połącz program AI](#connect-ai)
- [Zapytaj AI o dokument](#ask-ai)
- [Strona czeka na Twoją decyzję](#ai-waits)
- [Co widzi AI?](#what-ai-sees)
- [Zakończ dostęp AI](#end-ai)
- [Pokaż AI wszystkie dokumenty](#whole-library)

Ustawienia i prywatność

- [Zmień język i wielkość tekstu](#language)
- [Czy moje skany trafiają do internetu?](#privacy)
- [Usuń dane programu](#erase)
- [Klawisze zamiast myszy](#keys)
- [Odinstaluj i sprawdź, co zostaje](#uninstall)

Coś nie działa

- [Komputer nie widzi skanera](#no-scanner)
- [Program pyta, czy to na pewno mój skaner](#trust)
- [Papier się zaciął](#jam)
- [Program zamknął się przed zapisaniem](#recovered)
- [Program nie może znaleźć pliku](#missing-file)
- [Nic nie pomogło](#no-help)

Czego jeszcze nie sprawdziliśmy?

- [Czy działa na Macu?](#mac)
- [Jakie są inne niewiadome?](#unknown)

## Zaczynasz

<a id="install"></a>
### Jak zainstalować program?

![Okno instalatora z przyciskiem do instalowania i polem ikony na pulpicie](obrazy/pl/01-installer.png)

Przed otwarciem pliku [sprawdź sumę SHA-256](../SECURITY.pl.md#czy-to-właściwy-plik).

1. Otwórz pobrany plik `Skanolia-Setup.exe`.
2. Windows pokazuje ostrzeżenie? Przeczytaj, co zrobić, pod tymi krokami.
3. Zostaw zaznaczone **Ikona na pulpicie**, jeśli chcesz mieć skrót.
4. Kliknij **Zainstaluj**.
5. Przeczytaj warunki. Możesz zapisać kopię. Jeśli się zgadzasz, zaznacz pole akceptacji i kliknij **Kontynuuj**.
6. Na końcu kliknij **Otwórz Skanolię**.

**Instalatory EXE i MSI nie mają podpisu cyfrowego. Windows może wyświetlić ostrzeżenie o nieznanym wydawcy.** Przed otwarciem pliku [sprawdź sumę SHA-256](../SECURITY.pl.md#czy-to-właściwy-plik). Suma pozwala porównać zawartość pliku. Nie potwierdza tożsamości wydawcy. Jeśli wynik się różni, Windows blokuje instalację lub masz wątpliwości, przerwij instalację. Nie wyłączaj zabezpieczeń.

Potrzebny jest komputer z 64-bitowym Windows 11. Instalator przyjmuje też Windows 10 (wersja 22H2), ale tam programu jeszcze nikt nie sprawdził. Hasło administratora nie jest potrzebne.

Skanolia nie szuka sama nowszych wersji. Gdy pobierzesz nowszą, uruchom jej instalator. Dokumenty i ustawienia zostaną.

[GitHub Releases](https://github.com/xakune/skanolia/releases)

<a id="window"></a>
### Co jest gdzie w oknie?

![Karta Start: rysunek skanera, zielony przycisk Skanuj, ostatnie dokumenty i lista narzędzi](obrazy/pl/00-start.png)

Nazwy kart są u góry okna.

| Karta | Co tam zrobisz |
|---|---|
| **Start** | zeskanujesz kartkę, otworzysz ostatni dokument albo narzędzie |
| **Moje dokumenty** | znajdziesz, przeczytasz i usuniesz zapisany dokument |
| **Narzędzia** | skopiujesz tekst, zaczernisz dane, zrobisz kopię zapasową |
| **Pomoc** | znajdziesz krótkie porady i sprawdzisz skaner |
| **Ustawienia** | powiększysz litery, zmienisz język i folder |

Przy dużych literach **Pomoc** i **Ustawienia** mogą stać w drugim rzędzie. Przyciski do poprawiania strony mogą być wtedy pod napisem **Zmień tę stronę**. Widzisz **Niżej jest więcej**? Kliknij ten napis, a okno się przewinie.

<a id="one-page"></a>
### Zeskanuj jedną kartkę

![Otwarty skaner z kartką i podpisanym znacznikiem, obok zielony przycisk Skanuj](obrazy/pl/02-place-page.png)

1. Połóż kartkę na szybie, drukiem w dół, rogiem do znacznika.
2. Zamknij pokrywę i kliknij **Skanuj**.
3. Obejrzyj stronę i kliknij **Zapisz 1 stronę**.
4. Wpisz nazwę, na przykład „Rachunek za prąd”.
5. Kliknij **Zapisz PDF**.

Gdy zobaczysz **Zapisane**, plik jest na dysku. Zabierz kartkę z szyby.

Zamiast przycisku **Skanuj** widzisz **Użyj tego skanera**? Kliknij go. Na następnym ekranie zeskanujesz kartkę.

Strona jest pusta? Kartka leżała pewnie drukiem do góry. Odwróć ją i kliknij **Zeskanuj ponownie**.

Skanowanie przerwiesz przyciskiem **Zatrzymaj**.

## Więcej kartek

<a id="many-pages"></a>
### Kilka kartek w jednym pliku PDF

![Trzy strony w pionowym rzędzie, w środku duża strona, obok przycisk zapisu](obrazy/pl/03-check-pages.png)

1. Zeskanuj pierwszą kartkę.
2. Kliknij **Zeskanuj następną stronę** i zmień kartkę na szybie.
3. Kliknij **Skanuj stronę 2**. Powtórz kroki 2 i 3 dla każdej kolejnej kartki.
4. Kolejność zmienisz, przeciągając strony na liście po lewej.
5. Kliknij **Zapisz 3 strony**, wpisz nazwę i zapisz.

W jednym dokumencie mieści się 100 stron.

Została jeszcze jedna kartka, a dokument jest już zapisany? Kliknij **Dodaj kolejne strony**. Wszystkie strony trafią do nowego pliku, a poprzedni zostanie.

<a id="feeder"></a>
### Zeskanuj stos kartek z podajnika

![Kartki w podajniku, obok wybór podajnika, stron kartki, kolorów, jakości i papieru](obrazy/pl/04-feeder.png)

1. Wyjmij zszywki i wyrównaj kartki.
2. Włóż je do podajnika tak, jak pokazuje rysunek na skanerze.
3. Na karcie **Start** kliknij **Ustawienia skanu** i wybierz **Podajnik**.
4. Kliknij **Skanuj wszystkie kartki**.
5. Sprawdź strony i zapisz dokument.

Wybór **Podajnik** widać, gdy skaner ma szybę i podajnik. Ma sam podajnik? Pomiń krok 3.

Niektóre skanery sieciowe czytają obie strony kartki. Wybierz wtedy **Obie strony**.

<a id="scan-settings"></a>
### Zmień kolor, jakość i rozmiar papieru

1. Na karcie **Start** kliknij **Ustawienia skanu**.
2. Wybierz kolory, jakość i rozmiar papieru.
3. Połóż kartkę i zeskanuj ją.

Na początku jest wybrana jakość **Wysoka**, dobra do drobnego druku i zdjęć. **Zwykła** daje mniejszy plik. Po wybraniu **Odcienie szarości** strona wygląda jak czarno-białe zdjęcie. Skanolia pokazuje tylko te ustawienia, które ma Twój skaner.

## Popraw stronę

<a id="rotate"></a>
### Strona jest do góry nogami

1. Kliknij miniaturę tej strony, czyli jej mały obrazek po lewej.
2. Klikaj **Obróć**, aż tekst da się czytać.

Nie widzisz tego przycisku? Kliknij najpierw **Zmień tę stronę**.

<a id="crooked"></a>
### Strona jest krzywa albo ma brzydkie brzegi

![Krzywa kartka z czterema uchwytami w rogach, obok pola wyboru poprawek](obrazy/pl/05-adjust.png)

1. Kliknij miniaturę strony (mały obrazek po lewej), a potem **Popraw**.
2. Przesuń cztery rogi na rogi kartki.
3. W razie potrzeby zaznacz **Przytnij białe brzegi** albo **Rozjaśnij papier**.
4. Porównaj **Przed** i **Po**.
5. Kliknij **Gotowe**.

Brakuje kawałka tekstu? Dosuń kartkę do znacznika i kliknij **Zeskanuj ponownie**. Przy kilku stronach na przycisku jest też numer strony. Stara strona zostaje, dopóki nie ma nowej.

Skaner ma tylko podajnik? Usuń tę stronę, kliknij **Zeskanuj kolejne kartki**, a potem **Skanuj wszystkie kartki**. Nowa strona będzie na końcu, więc przeciągnij ją na miejsce.

<a id="question"></a>
### Program pyta, czy poprawić stronę

![Pytanie, czy przyciąć stronę do kartki, z dwoma przyciskami i przełącznikiem pod stroną](obrazy/pl/26-crop-question.png)

1. Kliknij **Przed** i **Po** pod stroną, żeby porównać.
2. Zmiana jest dobra? Kliknij zielony przycisk, na przykład **Przytnij tak**.
3. Wolisz bez zmiany? Kliknij przycisk pod nim, na przykład **Zostaw całość**.

Gdy program ma pewność, poprawia stronę od razu i pisze o tym. Zmianę odwołasz przyciskiem **Cofnij**. Każdą stronę obejrzyj, także gdy program o nic nie pyta.

<a id="remove-page"></a>
### Usuń stronę albo zacznij od nowa

1. Kliknij miniaturę strony, czyli jej mały obrazek po lewej.
2. Kliknij **Usuń stronę 2**.
3. To była pomyłka? Kliknij **Przywróć stronę 2**.

Numer na przyciskach to numer tej strony. Gdy strona jest tylko jedna, przycisk nazywa się **Usuń stronę**.

Chcesz usunąć wszystkie strony i zacząć dokument jeszcze raz? Kliknij **Zacznij od nowa** i potwierdź. **Cofnij** odda strony, dopóki nie zeskanujesz następnej kartki i nie zamkniesz programu.

## Zapis i dokumenty

<a id="save"></a>
### Nazwij i zapisz dokument

![Pole nazwy, zaznaczone pole Chcę potem szukać po słowach z kartki i przycisk Zapisz PDF](obrazy/pl/17-save-name.png)

1. W polu **Nazwa** wpisz, co to jest.
2. Nie zapamiętasz nazwy ani daty? Zaznacz **Chcę potem szukać po słowach z kartki**.
3. Kliknij **Zapisz PDF**.

Datę program dopisze sam. Tekst z kartki czyta Twój komputer, bez internetu, i może się pomylić.

Inny folder wybierzesz przyciskiem **Zmień folder**. Gdy taka nazwa już jest, program doda numer. Starego pliku nie nadpisze.

<a id="where-file"></a>
### Gdzie jest mój plik?

![Napis Zapisane, nazwa pliku i folder, pod nimi przyciski do otwarcia, pokazania i skopiowania pliku](obrazy/pl/06-saved.png)

1. Po zapisaniu kliknij **Pokaż w folderze**. Plik będzie zaznaczony.
2. Później otwórz kartę **Moje dokumenty** i kliknij dokument.
3. Kliknij **Pokaż w folderze**.

Zwykle jest to folder Dokumenty › Skanolia. Na stałe zmienisz go tak: **Ustawienia** › **Zapisywanie** › **Zmień**.

Folder Dokumenty bywa połączony z OneDrive. Wtedy plik trafi też do chmury. Skanolia zapyta o to przed pierwszym zapisem.

<a id="find"></a>
### Znajdź dokument sprzed miesiąca

![Karta Moje dokumenty: duży najnowszy dokument, miniatury starszych i pole szukania u góry](obrazy/pl/07-documents.png)

1. Otwórz kartę **Moje dokumenty**.
2. W polu szukania u góry wpisz słowo z nazwy, datę albo słowo z kartki.
3. Zamiast tego możesz wybrać czas przyciskiem **Wszystkie daty**.
4. Kliknij znaleziony dokument, żeby go otworzyć.

Słowa z kartki program znajdzie tylko wtedy, gdy wcześniej odczytał jej tekst. Dlatego przy zapisie zaznacz **Chcę potem szukać po słowach z kartki**. Pod znalezionym dokumentem zobaczysz wtedy to słowo, na przykład **Na kartce: „kaucja”**.

![Po wpisaniu słowa z umowy widać jeden dokument, a pod nim szukane słowo](obrazy/pl/18-find-in-text.png)

Dzień wpisz na przykład tak: 19.12, 19/12/2026 albo „grudzień”. Liczy się dzień zapisania dokumentu. Słowo z kartki musi mieć co najmniej trzy znaki.

<a id="read"></a>
### Otwórz i przeczytaj dokument

![Otwarty dokument: miniatury stron po lewej, kartka w środku, przyciski po prawej](obrazy/pl/27-reader-light.png)

1. Na karcie **Moje dokumenty** kliknij dokument.
2. Stronę zmienisz, klikając jej miniaturę po lewej.
3. Litery powiększysz lupą z plusem pod kartką.
4. Kliknij **Czytaj na całym ekranie**, żeby widzieć samą kartkę.
5. Wyjdziesz przyciskiem **Zakończ czytanie**.

Skanolia otwiera tylko dokumenty, które sama zapisała.

<a id="print"></a>
### Wydrukuj dokument

1. Otwórz dokument na karcie **Moje dokumenty**.
2. Kliknij **Drukuj**.
3. Skanolia prosi o Ctrl + P? Naciśnij te klawisze w programie, który się otworzył.

Ten sam przycisk zobaczysz zaraz po zapisaniu dokumentu.

Drukuje program, w którym Twój komputer otwiera takie pliki. Chcesz wybrać drukarkę, strony albo liczbę kopii? Kliknij **Więcej**, a potem **Otwórz w innym programie**, i wydrukuj dokument stamtąd.

<a id="email"></a>
### Wyślij dokument e-mailem

1. Po zapisaniu kliknij **Skopiuj plik**.
2. W swojej poczcie zacznij nową wiadomość.
3. Kliknij w jej treść i naciśnij Ctrl + V.

Dokument jest zapisany wcześniej? Otwórz go, tam jest ten sam przycisk. Gdy załącznik się nie pojawi, kliknij **Pokaż w folderze** i przeciągnij plik do wiadomości.

Duży plik może nie przejść przez pocztę. Przy zapisie zaznacz wtedy **Zrób też mniejszą kopię do wysłania**. Możesz też zaraz po zapisie kliknąć **Zmniejsz do wysłania**, jeśli widzisz ten przycisk.

Gdy mniejsza kopia jest gotowa, kliknij **Skopiuj mniejszą kopię** i wklej ją do wiadomości. Pełny plik zostanie, a drobny druk w mniejszym obejrzyj przed wysłaniem.

<a id="delete"></a>
### Usuń dokument i cofnij

![Otwarty dokument w ciemnym wyglądzie, po prawej przycisk Usuń do Kosza](obrazy/pl/08-reader.png)

1. Otwórz dokument na karcie **Moje dokumenty**.
2. Kliknij **Usuń do Kosza**.
3. To była pomyłka? Od razu kliknij **Cofnij**.

**Cofnij** znika po następnym usunięciu, po przejściu na inną kartę i po zamknięciu programu. Potem szukaj pliku w Koszu systemu Windows.

Oryginał skanu zostaje w programie. Chcesz usunąć i jego? Otwórz **Ustawienia** › **Zaawansowane** i włącz **Pokaż rzadsze opcje**. Potem na karcie **Moje dokumenty** wybierz **Oryginały skanów**.

Otwórz tam skan i kliknij **Usuń do Kosza**. Każdą stronę usuń osobno. Wszystkie oryginały naraz usuwa [Usuń dane programu](#erase), razem z ustawieniami i przypomnieniami.

## Narzędzia

<a id="tools"></a>
### Gdzie są narzędzia?

![Lista narzędzi po lewej, po prawej strona, na której będą działać](obrazy/pl/20-tools.png)

1. Otwórz kartę **Narzędzia**. Po prawej zobaczysz stronę.
2. Potrzebna jest inna? Kliknij **Inna strona** i ją wybierz.
3. Kliknij narzędzie.

Te same narzędzia są na karcie **Start**. Działają też bez skanera.

<a id="text"></a>
### Skopiuj tekst ze skanu

![Odczytany tekst w polu po lewej, po prawej strona rachunku](obrazy/pl/11-text.png)

1. Na karcie **Narzędzia** wybierz stronę i kliknij **Skopiuj tekst ze skanu**.
2. Kliknij zielony przycisk **Odczytaj tekst**.
3. Porównaj tekst z kartką i popraw pomyłki.
4. Kliknij **Skopiuj tekst**.
5. W innym programie naciśnij Ctrl + V, żeby wkleić tekst.

Chcesz tekst wszystkich stron naraz? Zamiast kroku 2 kliknij **Weź cały dokument (3 strony)**.

Program czyta po polsku, angielsku, niemiecku i rosyjsku. Nie licz na to, że odczyta pismo ręczne. **Zapisz PDF z wyszukiwaniem** zapisze tylko tę jedną stronę.

<a id="split"></a>
### Rozdziel dokument na osobne pliki

![Strony podzielone na trzy pliki, obok nazwa folderu i przycisk zapisu trzech plików](obrazy/pl/28-split.png)

1. Otwórz dokument na karcie **Moje dokumenty**.
2. Kliknij **Więcej**, a potem **Rozdziel na osobne pliki**.
3. Kliknij między stronami tam, gdzie zaczyna się następne pismo.
4. To była pomyłka? Kliknij **Połącz z plikiem 1**.
5. Kliknij **Zapisz 3 pliki**.

Nowe pliki będą w nowym folderze. Dokument, który dzielisz, zostanie bez zmian. Musi mieć co najmniej 2 strony.

<a id="black-out"></a>
### Zaczernij dane na kopii

![Strona wyników badań z czarnymi polami, obok lista znalezionych numerów](obrazy/pl/12-black-out.png)

1. Otwórz dokument, kliknij **Więcej**, a potem **Zaczernij dane na kopii**.
2. Przy znalezionych numerach kliknij **Zaczernij wszystkie** albo **Zaczernij** przy wybranym.
3. Przeciągnij myszą po nazwiskach, adresach i innych danych.
4. Kliknij **Zobacz tę stronę w kopii**, obejrzyj ją i kliknij **Następna strona**.
5. Po ostatniej stronie kliknij **Zapisz kopię PDF**.

![Pytanie, czy coś jeszcze zaczernić, lista numerów, przycisk Zapisz kopię PDF i strona z czarnymi polami](obrazy/pl/21-black-out-copy.png)

Program szuka tylko długich numerów i może któryś pominąć. Nazwiska, adresy, podpisy, telefony, pismo ręczne i całą resztę zaznacz samodzielnie. Na stronie nic nie trzeba zaczerniać? Kliknij **Zostaw tę stronę bez zmian**.

Jakiś numer ma zostać widoczny? Kliknij **Zostaw numery widoczne**, żeby przejść dalej.

Powstaje nowy PDF z samych obrazów stron, a oryginał nadal zawiera wszystkie dane. Wyślij właściwy plik: ma w nazwie „Zaczerniona kopia”. Zaraz po zapisaniu skopiujesz go przyciskiem **Skopiuj plik**.

Zaczynasz od jednej strony na karcie **Narzędzia**? Resztę dołączy przycisk **Weź cały dokument (3 strony)**, jeśli go widzisz.

Strona jest uszkodzona i nie da się jej otworzyć? Kliknij **Zrób kopię bez tej strony**. Kopia będzie miała pozostałe strony, a w nazwie pliku będzie numer brakującej.

Widzisz pomyłkę po zapisaniu? Kliknij **Popraw i zapisz ponownie**. Powstanie następny plik, a ten z pomyłką zostanie w folderze. Usuń go, żeby go nie wysłać.

<a id="codes"></a>
### Odczytaj kod QR lub kreskowy

1. Na karcie **Narzędzia** wybierz stronę z kodem.
2. Kliknij **Odczytaj kod QR lub kreskowy**.
3. Kliknij **Skopiuj tekst**, jeśli chcesz użyć tekstu gdzie indziej.

Skanolia nie otwiera adresów z kodów. Sprawdź adres, zanim go użyjesz.

<a id="same"></a>
### Znajdź takie same skany

1. Na karcie **Narzędzia** kliknij **Znajdź takie same skany**.
2. Kliknij **Porównaj skany**.
3. Obejrzyj skany z napisem **Zostaje**. Resztę usunie przycisk **Usuń pozostałe (2)**.
4. To była pomyłka? Od razu kliknij **Cofnij**.

Z takich samych skanów zostaje po jednym. Zostaje też każdy, który jest stroną zapisanego dokumentu. Pozostałe trafią do Kosza wszystkie naraz, a **Cofnij** przywraca je razem.

Program znajduje tylko skany, które są dokładnie takie same. Ta sama kartka zeskanowana dwa razy zwykle daje dwa różne skany.

<a id="reminders"></a>
### Ustaw przypomnienie

![Pola na tytuł i dzień, obok kartka z kalendarza i lista zapisanych przypomnień](obrazy/pl/19-reminders.png)

1. Na karcie **Narzędzia** kliknij **Przypomnienia**.
2. W polu **Czego dotyczy** wpisz na przykład „Rachunek za prąd”.
3. Wpisz dzień, na przykład 15.01.2027, albo kliknij **Jutro**, **Za tydzień** lub **Za miesiąc**.
4. Kliknij **Dodaj przypomnienie**.
5. Gdy sprawa jest załatwiona, kliknij **Zrobione**.

Dzień możesz też wpisać słownie: 15 stycznia 2027. Data z ukośnikami nie zadziała.

Skanolia przypomina tylko wtedy, gdy ją uruchomisz: tego dnia albo później, aż klikniesz **Zrobione**. Ważny termin zapisz też w kalendarzu.

<a id="backup"></a>
### Zrób kopię zapasową

![Pytanie, kto otworzy kopię, przycisk Zrób kopię i lista tego, co w niej będzie](obrazy/pl/13-backup.png)

1. Podłącz pendrive albo drugi dysk.
2. Na karcie **Narzędzia** kliknij **Kopia zapasowa**.
3. Przy pytaniu **Kto otworzy tę kopię?** wybierz **Każdy, bez kodu**, jeśli kopia zostanie w domu.
4. Kliknij **Zrób kopię** i wskaż pendrive.
5. Poczekaj na napis **Kopia jest gotowa i sprawdzona**.

Okno pokazuje, co będzie w kopii, a czego w niej nie ma. Ta kopia nie jest zaszyfrowana, więc otworzy ją każdy, kto ją znajdzie. Folder jest w chmurze? Zrób [kopię z kodem](#backup-code).

Na pendrive wgraj też instalator Skanolii. Przyda się na nowym komputerze.

Program nie robi kopii sam. Powtarzaj ją, na przykład raz w miesiącu.

<a id="backup-code"></a>
### Zrób kopię z kodem

Taka kopia jest zaszyfrowana. Wybierz ją, gdy nosisz pendrive przy sobie albo trzymasz kopię w chmurze.

1. W **Kopia zapasowa** wybierz **Tylko osoba z kodem** i kliknij **Zrób kopię**.
2. Przepisz cały kod na kartkę. Nie rób mu zdjęcia.
3. Kliknij **Kod jest na kartce** i wpisz kod z kartki.
4. Kliknij **Zrób kopię** i wskaż miejsce.
5. Poczekaj na napis **Kopia jest gotowa i sprawdzona**.

Ta sama kartka otworzy też następne kopie. Trzymaj ją osobno od nich. Na tym komputerze, na Twoim koncie Windows, kopia otworzy się bez kodu, dopóki nie usuniesz danych programu.

Przy przepisywaniu kodu możesz też wybrać **Dodaj własne hasło**. Kopię otworzy wtedy kod albo hasło.

Wolisz wydruk? Zamiast przepisywać kod, kliknij **Zapisz kartkę do druku**, a potem **Otwórz do druku**. Po wydrukowaniu kliknij **Usuń ten plik**.

Widzisz pytanie **Kod trafi do chmury**? Kliknij **Nie zapisuj**, a potem jeszcze raz **Zapisz kartkę do druku**. Wybierz inny folder, na przykład na pendrivie, na którym nie ma kopii.

<a id="restore"></a>
### Przywróć dane z kopii

1. Podłącz pendrive z kopią.
2. Na karcie **Narzędzia** kliknij **Kopia zapasowa**, a potem **Przywróć z kopii**.
3. Wskaż plik kopii.
4. Jeśli program poprosi o kod, wpisz go z kartki i kliknij **Otwórz kopię**.
5. Kliknij **Przywróć brakujące**.

Wróci to, czego brakuje na tym komputerze. Obecne pliki zostaną bez zmian. Ustawienia z kopii wrócą tylko wtedy, gdy nie ma tu jeszcze dokumentów.

Połączenie z AI będzie potem wyłączone. Gdy znów zapytasz AI o dokument, program ponownie poprosi o zgodę.

Na nowym komputerze najpierw [zainstaluj Skanolię](#install). Po przywróceniu ustaw od nowa skaner, folder na dokumenty i dostęp dla AI.

O kod program zwykle nie prosi na komputerze, na którym kopia powstała. Na nowym komputerze przycisk **Przywróć z kopii** jest też na karcie **Start**, dopóki nie ma tam dokumentów.

## Pytania do AI

<a id="connect-ai"></a>
### Połącz program AI

![Lista programów AI z polami wyboru, przycisk Połącz programy AI i przykładowa strona, jaką zobaczy AI](obrazy/pl/22-connect-ai.png)

Skanolia nie ma własnego AI. Możesz połączyć program AI, który już jest na tym komputerze. Bez tego wszystko inne działa tak samo.

1. Otwórz **Ustawienia** › **Połącz z AI**.
2. Zaznacz swój program i kliknij **Połącz programy AI**.
3. Za pierwszym razem przeczytaj, co zobaczy AI. Zgadzasz się? Kliknij **Połącz**.
4. Zamknij program AI i otwórz go ponownie.
5. W Skanolii kliknij **Wybierz dokument do pokazania**.

Gdy programów jest kilka, na początku żaden nie jest zaznaczony. Przy programie, który sam może otwierać pliki na komputerze, zobaczysz ostrzeżenie. Nie masz programu AI? Ekran podpowie, co można zainstalować.

Twojego programu nie ma na liście? Pod napisem **Inny program** kliknij **Skopiuj ustawienia**. Wklej je w swoim programie tam, gdzie dodaje się połączenia MCP, i uruchom go ponownie.

Tym programom nie pokażesz pojedynczego dokumentu. Możesz im dać tylko [całą bibliotekę](#whole-library), i to wszystkim naraz.

Nazwy programów są znakami towarowymi ich właścicieli. Skanolia nie jest z nimi powiązana.

<a id="ask-ai"></a>
### Zapytaj AI o dokument

![Twoja kartka obok tej samej strony z czarnymi polami, po prawej pytania do wyboru](obrazy/pl/14-ask-ai.png)

1. Otwórz dokument na karcie **Moje dokumenty** i kliknij **Zapytaj AI**.
2. Obejrzyj kartkę **To zobaczy Claude Desktop**. Do następnej strony prowadzi **Sprawdź stronę 2**.
3. Zasłoń, co trzeba: przeciągnij myszą po tym miejscu.
4. Wybierz pytanie i kliknij **Zapytaj w Claude Desktop**.
5. W oknie programu AI naciśnij Enter.

Zamiast „Claude Desktop” zobaczysz nazwę swojego programu. Gdy nie jest jeszcze połączony, przycisk nazywa się **Połącz i zapytaj**. Do niektórych programów pytanie trzeba wkleić. Skanolia o tym napisze.

AI zobaczy cały skan z czarnymi polami, także brzegi, które zostały przycięte. Z długiego dokumentu zobaczy pierwsze 30 stron.

Nie widzisz przycisku **Zapytaj AI**? Wtedy na komputerze nie ma programu AI, który da się połączyć.

AI prosi o treść kartki, zamiast ją przeczytać? Odpisz: „To jest na stronach, które pokazuję w Skanolii”.

AI może się mylić. Kwoty, terminy i ważne sprawy sprawdź w piśmie.

<a id="ai-waits"></a>
### Strona czeka na Twoją decyzję

Pytanie zadasz dopiero wtedy, gdy każda strona była na ekranie albo została pominięta. Przycisk **Sprawdź stronę 2** prowadzi do strony, którą trzeba sprawdzić.

1. Strona jest słabo odczytana? Najlepiej zeskanuj ją wyraźniej.
2. AI ma ją zobaczyć mimo to? Kliknij **Pokaż mimo to**.
3. Wygląda na dokument medyczny i chcesz ją pokazać? Kliknij **Pokaż go AI**.
4. Stron jest więcej, a tej nie chcesz pokazać? Kliknij **Pomiń tę stronę**.

Po kliknięciu **Pokaż mimo to** AI zobaczy też miejsca, których Skanolia nie odczytała. Może być tam numer, więc najpierw obejrzyj stronę. Gdy Skanolia ostrzega przed zdaniem skierowanym do AI, sprawdź, kto przysłał pismo.

<a id="what-ai-sees"></a>
### Co widzi AI?

Przez Skanolię AI widzi strony, które pokażesz: ich obraz, tekst, tytuł i dzień. Inaczej jest z całą biblioteką. Wtedy program AI sam wybiera strony Twoich dokumentów, a podglądu nie ma.

Skanolia zasłania numery i kody, które rozpozna. Może coś przeoczyć. Nazwisk, adresów, kwot i diagnoz nie zasłania. Zasłoń je w podglądzie.

Program AI w chmurze wysyła pokazane strony do swojej firmy. Firma może na nich uczyć swoje AI. Wyłącza się to w ustawieniach prywatności tamtego programu. Tego, co już dostała, Skanolia nie usunie.

Niektóre programy AI same otwierają inne pliki na komputerze, także skany. Skanolia nie może im tego zabronić. Ostrzega o tym przy nazwie programu.

<a id="end-ai"></a>
### Zakończ dostęp AI

1. Otwórz **Ustawienia** › **Połącz z AI**.
2. Znajdź **To widzi teraz Claude Desktop** i kliknij **Zakończ dostęp**.
3. Nie używasz już tego programu? Rozwiń **Rozłącz program** i kliknij **Rozłącz**.

Ten sam przycisk jest na ekranie pytania do AI. Dostęp do dokumentu mija też sam, po godzinie. Do tego czasu działa także przy zamkniętej Skanolii.

To, co AI już przeczytało, zostaje w tamtym programie. Gdy pokażesz mu nowy dokument, dostęp do poprzedniego się kończy. Co AI obejrzało przez Skanolię, pokazuje lista **Co widziało AI**.

Jest dokument, którego AI nie ma widzieć przez Skanolię? Otwórz go, kliknij **Więcej**, a potem **Ukryj przed AI**.

<a id="whole-library"></a>
### Pokaż AI wszystkie dokumenty

Do większości pytań wystarczy jeden dokument. Tutaj program AI sam wybiera, które strony otworzy. Podglądu nie ma.

Biblioteka to strony dokumentów z karty **Moje dokumenty**. Nie ma w niej stron niezapisanych, dokumentów usuniętych z tej karty ani zaczernionych kopii.

Dane zaczernione w kopii są nadal widoczne w dokumencie na tej karcie. AI ma ich nie widzieć? Ukryj ten dokument przyciskiem **Ukryj przed AI** albo zamiast biblioteki pokaż jeden inny dokument.

1. Połącz program AI i otwórz **Ustawienia** › **Połącz z AI**.
2. Rozwiń **Cała biblioteka** i kliknij **Pokaż całą bibliotekę**.
3. Przeczytaj pytanie. Zgadzasz się? Kliknij jeszcze raz **Pokaż całą bibliotekę**.

Zgoda trwa 24 godziny. AI zobaczy tytuły i najwyżej 60 stron, do 30 na godzinę. Wcześniej zakończysz to przyciskiem **Zakończ dostęp**.

Gdy program AI wyczerpie limit, przy jego nazwie pojawi się przycisk **Pozwól na więcej**. Po potwierdzeniu daje on nowe 24 godziny i kolejne 60 stron.

Skany ukryte przyciskiem **Ukryj przed AI** pozostają ukryte. Skanolia nie poda też stron, które uzna za medyczne albo słabo odczytane. Może jednak którejś nie rozpoznać.

## Ustawienia i prywatność

<a id="language"></a>
### Zmień język i wielkość tekstu

![Ustawienia: wygląd okna, suwak wielkości tekstu i lista działów po prawej](obrazy/pl/15-settings.png)

1. Otwórz **Ustawienia**.
2. Przesuń suwak **Wielkość tekstu**. Zdanie pod nim pokaże nową wielkość.
3. Kliknij **Język** i wybierz polski, angielski, niemiecki albo rosyjski.

Na pierwszym ekranie ustawień wybierzesz jasny lub ciemny wygląd. **Spokojny ruch** wyłącza tam przesuwanie się elementów.

<a id="privacy"></a>
### Czy moje skany trafiają do internetu?

Skanolia nie ma funkcji, która wysyła skany do internetu. Nie zakładasz konta. Program łączy się tylko ze skanerami w Twojej sieci.

Plik może wyjść z komputera na trzy sposoby. Wyśle go chmura, na przykład OneDrive, gdy folder jest z nią połączony. Wyśle go program AI, gdy pokażesz mu strony. Możesz też wysłać go Ty.

Skany i dokumenty na dysku nie są zaszyfrowane. Otworzy je każdy, kto korzysta z Twojego konta Windows. Zaszyfrowany jest tylko tekst zapamiętany do szukania.

Obserwowaliśmy zdarzenia sieciowe .NET w testach syntetycznych oraz podczas trzech osobnych prób pobierania strony ze skanera Canon TS3300 przez HTTP. To częściowy pomiar.

<a id="erase"></a>
### Usuń dane programu

1. Otwórz **Ustawienia** › **Prywatność**.
2. Przy **Usuń dane programu** kliknij **Usuń dane**.
3. Przeczytaj pytanie i jeszcze raz kliknij **Usuń dane**.

Na zawsze znikną oryginały skanów, zapamiętany tekst, listy, nazwy skanerów, przypomnienia i ustawienia. Zapisane dokumenty i kopie zapasowe zostaną. Program się zamknie.

Możesz usunąć mniej. **Usuń tekst** usuwa tylko tekst do szukania. **Wyczyść listę** opróżnia kartę **Moje dokumenty** i usuwa zapamiętany tekst tych dokumentów. Pliki zostają w folderze.

Masz kopię zapasową z kodem? Najpierw znajdź kartkę albo hasło. Po usunięciu danych ten komputer nie otworzy jej bez nich.

<a id="keys"></a>
### Klawisze zamiast myszy

| Klawisze | Co robią |
|---|---|
| Ctrl + Enter | Skanuj |
| Ctrl + S | Zapisz dokument |
| Esc | Zatrzymaj skan, zamknij pytanie albo wróć |
| Ctrl + Z | Cofnij usunięcie strony |
| Alt + 1, Alt + 2, Alt + 3 | Start, Moje dokumenty, Narzędzia |
| F1, Ctrl + przecinek | Pomoc, Ustawienia |
| Ctrl + F | Szukaj, na karcie Moje dokumenty |
| Ctrl + plus, Ctrl + minus | Powiększ, pomniejsz |
| Ctrl + 0, Ctrl + 2 | Cała strona, Szerokość strony |
| F11 | Czytaj na całym ekranie, w otwartym dokumencie |
| Alt + ←, Alt + → | Przestaw wybraną stronę |

<a id="uninstall"></a>
### Odinstaluj i sprawdź, co zostaje

![Okno odinstalowania z niezaznaczonym polem usuwania danych](obrazy/pl/16-uninstall.png)

1. Zamknij Skanolię.
2. W Windows otwórz Ustawienia › Aplikacje › Zainstalowane aplikacje.
3. Znajdź Skanolię i wybierz „Odinstaluj”.
4. Zdecyduj, czy zaznaczyć **Usuń także moje dane z aplikacji**.
5. Kliknij **Odinstaluj**.

| Co | Bez zaznaczenia | Z zaznaczeniem |
|---|---|---|
| Zapisane dokumenty | zostają | zostają |
| Oryginały skanów, tekst do szukania, listy, przypomnienia, ustawienia | zostają | znikają na zawsze |
| Kopie zapasowe | zostają | zostają |

Dane, które zostają, są w folderze `%LOCALAPPDATA%\Skanolia`. Gdy znowu zainstalujesz program, zobaczysz je z powrotem.

Masz kopię zapasową z kodem? Zanim zaznaczysz to pole, znajdź kartkę albo hasło. Bez nich ten komputer już jej nie otworzy.

## Coś nie działa

<a id="no-scanner"></a>
### Komputer nie widzi skanera

![Skaner z odłączonym kablem, napis Nie widzę skanera i przycisk Szukaj ponownie](obrazy/pl/09-no-scanner.png)

1. Włącz drukarkę ze skanerem i poczekaj minutę.
2. Podłącz ją kablem USB albo do tej samej sieci Wi-Fi co komputer.
3. Jeśli masz włączony VPN, wyłącz go na chwilę.
4. Kliknij **Szukaj ponownie**.
5. Nadal nic? Kliknij **Pomóż mi znaleźć skaner**. Skanolia poda radę albo otworzy Pomoc.

Dokładniejsze sprawdzenie jest w **Pomoc** › **Sprawdź skaner i komputer**.

**Potrzebny sterownik skanera** oznacza, że Windows nie umie jeszcze rozmawiać ze skanerem. Pobierz sterownik ze strony producenta drukarki i zainstaluj go. Potem podłącz kabel ponownie.

Skaner sieciowy możesz też dodać samodzielnie: **Ustawienia** › **Skanery** › **Dodaj skaner po adresie**. Adres jest na wyświetlaczu drukarki.

**Skaner jest zajęty**, a nic nie robi? Anuluj skanowanie na jego panelu i skanuj ponownie.

**Ten skaner nie chroni połączenia** oznacza, że skaner wysyła skany bez szyfrowania. Możesz go mimo to dodać w tym samym miejscu, z `http://` przed adresem. Zgódź się tylko w sieci, której ufasz: inna osoba w tej sieci mogłaby zobaczyć skany.

<a id="trust"></a>
### Program pyta, czy to na pewno mój skaner

Urządzenie przedstawia się inaczej niż Twój skaner. Może to być obce urządzenie. Odpowiedź dotyczy tylko adresu, który jest w pytaniu.

1. Nie wiesz, co się zmieniło? Kliknij **Nie łącz**.
2. Skaner był naprawiany lub ustawiany od nowa? Kliknij **Ufaj temu skanerowi**.

<a id="jam"></a>
### Papier się zaciął

![Zgnieciona kartka w podajniku, napis Papier się zaciął i przycisk do dalszego skanowania](obrazy/pl/10-paper-jam.png)

1. Wyjmij kartkę tak, jak każe instrukcja drukarki.
2. Wyrównaj pozostałe kartki i włóż je do podajnika.
3. Kliknij **Skanuj dalej od kartki 4**. Numer podpowie program.
4. Na końcu sprawdź, czy są wszystkie strony.

Strony zeskanowane wcześniej zostają w dokumencie. Gdy zacięła się już pierwsza kartka, przycisk nazywa się **Zeskanuj ponownie**.

<a id="recovered"></a>
### Program zamknął się przed zapisaniem

1. Otwórz Skanolię jeszcze raz.
2. Na karcie **Start** zobaczysz **Dokończ dokument**.
3. Kliknij **Zobacz strony** i je sprawdź.
4. Zapisz dokument.

Nie potrzebujesz tych stron? Kliknij **Zacznij od nowa**. Program zapyta, a zaraz potem można to cofnąć.

<a id="missing-file"></a>
### Program nie może znaleźć pliku

Napis **Nie ma tego pliku** pojawia się, gdy plik zmienił miejsce lub nazwę poza Skanolią. Kliknij ten dokument, żeby zobaczyć przyciski.

1. Wiesz, gdzie jest plik? Kliknij **Znajdź plik** i go wskaż.
2. Pliku już nie ma? Kliknij **Zapisz ponownie**, jeśli widzisz ten przycisk.
3. Dokument jest niepotrzebny? Kliknij **Usuń z listy**.

<a id="no-help"></a>
### Nic nie pomogło

[Napisz do nas](../SUPPORT.pl.md). Podaj, co chcesz zrobić i co widzisz na ekranie. Nie dołączaj prawdziwego skanu ani zdjęcia pisma.

## Czego jeszcze nie sprawdziliśmy?

<a id="mac"></a>
### Czy działa na Macu?

Wersja na Maca nie była jeszcze uruchomiona na prawdziwym Macu. Ma też na razie mniej funkcji: skanuje tylko skanerem w sieci, nie odczytuje tekstu i nie łączy się z AI. Ten podręcznik opisuje Windows.



<a id="unknown"></a>
### Jakie są inne niewiadome?

Tę wersję wypróbowano tylko z jednym skanerem: Canon TS3300 w sieci, kartka na szybie, Windows 11. Podajnika, kabla USB, prawdziwego programu AI i Windows 10 jeszcze nie sprawdzono. Zacznij od kartki, na której nic ważnego nie ma.

<!-- Próba: Canon TS3300, sieć, szyba, Windows 11, 29.12.2026 -->
