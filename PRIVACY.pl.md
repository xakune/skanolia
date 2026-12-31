<!-- lang: pl -->
# Prywatność

[English](PRIVACY.md) · Wersja 1.0.1, kandydat do wydania, **30 grudnia 2026 r.**

Skany zostają na Twoim komputerze, chyba że Ty lub wybrany przez Ciebie program umieści je gdzie indziej. Program nie przekazuje skanów wydawcy w ramach zwykłego skanowania. Nie dołączaj ich do zgłoszeń.

Ten tekst opisuje program w Windows. Wersja na Maca nie była jeszcze uruchomiona na prawdziwym Macu. Ma też mniej funkcji: skanuje tylko skanerem w sieci, nie odczytuje tekstu i nie łączy się z AI.

## Co przechowuje Skanolia?

| Co | Gdzie | Zaszyfrowane? |
|---|---|---|
| Twoje dokumenty | wybrany folder, na początku Dokumenty › Skanolia | nie |
| Oryginały skanów, niezapisane strony, listy, zapamiętane skanery, ustawienia, przypomnienia, spis tego, co widziało AI | `%LOCALAPPDATA%\Skanolia\Documents` | nie |
| Tekst odczytany z kartek, potrzebny do szukania | to samo miejsce, plik `texts-v1.bin` | tak, przez Windows |
| Dziennik błędów, bez nazw plików i bez treści dokumentów | `%LOCALAPPDATA%\Skanolia\Logs` | nie |

Pliki chroni Twoje konto Windows. Programy uruchomione na tym koncie mogą je odczytać, także zaszyfrowany tekst.

### Tekst do szukania

Gdy Skanolia odczyta tekst strony, zapamiętuje słowa, żeby można było znaleźć po nich dokument. Tak jest od początku, najwyżej dla 10 000 stron. Windows szyfruje ten plik kluczem Twojego konta. Nie otworzy go inne konto ani inny komputer z kopią pliku. Tekst nie trafia do kopii zapasowych, do dziennika błędów ani przez Skanolię do programów AI.

Otwórz Ustawienia › Prywatność, żeby wyłączyć „Szukanie po słowach z kartek”. To usuwa tekst. Przycisk „Usuń tekst” usuwa go i zostawia szukanie włączone. Jak przy innych usuniętych plikach, ślady mogą zostać na dysku.

### Pliki PDF i narzędzia

- PDF z wyszukiwaniem i plik TXT zawierają tekst strony. Może je przeszukiwać wyszukiwarka Windows.
- Kopia z zaczernionymi danymi to nowy PDF z samych obrazów, bez tekstu pod spodem. Dane nadal są w oryginale, wcześniejszych plikach, kopiach zapasowych i zapamiętanym tekście. Podpowiedzi mogą przeoczyć numer. Nazwisk, adresów i pisma ręcznego program nie szuka, więc obejrzyj każdą stronę.
- Skopiowany tekst trafia do schowka. Skanolia prosi Windows, żeby nie zapisywał go w historii schowka. Inne programy nadal mogą go odczytać.
- Przy drukowaniu Skanolia przekazuje plik programowi, w którym Windows otwiera takie pliki. Może to być przeglądarka albo program innej firmy, z własnymi zasadami.
- Po przerwanym zapisie obok dokumentów może zostać folder o nazwie podobnej do `.skanolia-….part`. Bywa w nim cały dokument. Usunie go następny zapis w tym samym miejscu.

### Usuwanie

Usunięty skan lub dokument od razu znika z listy. Do Kosza trafia przy następnym usunięciu, po wyjściu z listy albo po zamknięciu programu. Do tej chwili działa „Cofnij”. Tak samo działa narzędzie „Znajdź takie same skany”, które usuwa wszystkie zbędne skany naraz. Po usunięciu dokumentu oryginały jego skanów zostają. Chcesz usunąć pojedynczy oryginał? Otwórz Ustawienia › Zaawansowane i włącz „Pokaż rzadsze opcje”. Potem usuń go na karcie „Moje dokumenty”.

Przycisk „Usuń dane” (Ustawienia › Prywatność) służy do usuwania lokalnych danych programu. Sprawdź wynik operacji i komunikaty o błędach. Nie usuwa kopii u innych dostawców. Zapisane dokumenty i kopie zapasowe zostają. O te same dane pyta deinstalator; pole jest na początku puste.

## Co idzie przez sieć?

Skanolia rozmawia ze skanerami w sieci domowej, także w tle: szuka ich, pyta, czy są gotowe, i odbiera strony. Nie ma konta, śledzenia ani raportów o awariach i sama nie sprawdza nowych wersji. Obserwowaliśmy zdarzenia sieciowe .NET w testach syntetycznych oraz podczas trzech osobnych prób pobierania strony ze skanera Canon TS3300 przez HTTP. To częściowy pomiar.

Gdy Skanolia łączy się ze skanerem sama, strony zwykle idą zaszyfrowane. Gdy pierwszy raz korzystasz ze skanera w sieci, Skanolia zapisuje na tym komputerze odcisk jego klucza. Potem poznaje skaner po tym kluczu. Urządzenie z innym kluczem pod tym samym adresem odrzuca, dopóki nie klikniesz „Ufaj temu skanerowi”. Do tego czasu nic z niego nie skanuje. Pierwszego połączenia nie da się sprawdzić.

Ze skanerem bez szyfrowania Skanolia łączy się dopiero, gdy wpiszesz jego adres i się zgodzisz. Zapisuje wtedy ten adres. Inne osoby w sieci mogą odczytać lub zmienić takie strony.

Stronę może też odebrać Windows, przez sterownik skanera. Tak jest, gdy skaner działa tylko przez Windows albo odmówi Skanolii skanowania i jest dodany w Windows. Wtedy to Windows i sterownik decydują, czy strona idzie zaszyfrowana. Skanolia tego nie sprawdza. Zapamiętuje tylko, że ostatnia strona przyszła tą drogą.

Sterowniki skanerów i sam Windows to osobne programy z własnymi zasadami.

**Foldery w chmurze.** Plik zapisany w folderze OneDrive, Dropbox, Google Drive lub iCloud wyśle do chmury ta usługa. Skanolia pyta raz o każdy taki folder, który rozpozna. O kopię zapasową bez kodu i o stronę z kodem pyta tam za każdym razem. Nie rozpozna wszystkich folderów.

## Czy kopia zapasowa jest zaszyfrowana?

To Twój wybór.

- **„Każdy, bez kodu”** nie jest zaszyfrowana. Otworzy ją każdy, kto ma plik. Gdy zapisujesz ją w folderze, który Skanolia rozpozna jako chmurę, najpierw zapyta i zaproponuje kopię z kodem.
- **„Tylko osoba z kodem”** jest zaszyfrowana. Otwiera ją kod z kartki albo hasło, jeśli je ustawisz. Bez nich otworzy ją tylko konto Windows, na którym powstała, i tylko do chwili, gdy usuniesz tam dane programu. My nie pomożemy.

Strona z kodem do wydrukowania to zwykły PDF. Usuń ten plik po wydrukowaniu. Nie trzymaj go w chmurze razem z kopią. Numer kartki, daty oraz liczbę i rozmiary skanów widać bez kodu.

Kopia nie robi się sama. Są w niej oryginały skanów, dokumenty, przypomnienia i ustawienia. Są w niej też pełne skany dokumentów z zaczernionymi danymi. Nie dawaj jej komuś, kto ma zobaczyć tylko zaczernioną kopię.

Po przywróceniu kopii dostęp dla AI jest wyłączony, a Skanolia ponownie prosi o zgodę.

## Co widzi program AI?

Przez Skanolię nic, dopóki go nie połączysz i czegoś mu nie pokażesz. Program, który sam otwiera pliki, może przeczytać skany także bez połączenia. Skanolia nie ma własnego AI. Jej łącznik działa na Twoim komputerze i nie ma kodu sieciowego.

- Program dostaje pokazany dokument na 60 minut albo do kliknięcia „Zakończ dostęp”: tekst, pomniejszone obrazy, tytuł i dzień. To najwyżej 30 stron. Dostęp działa także przy zamkniętej Skanolii.
- Programy, do których wklejono skopiowane ustawienia, mają wspólny dostęp. Pojedynczego dokumentu nie da się im pokazać, tylko całą bibliotekę, wszystkim naraz.
- Pokazanie całej biblioteki to osobny wybór. Przez 24 godziny program sam wybiera strony dokumentów z listy „Moje dokumenty”, a podglądu nie ma. Zobaczy najwyżej 200 tytułów i 60 stron, do 30 na godzinę. Po wyczerpaniu limitu możesz kliknąć „Pozwól na więcej”. To nowa zgoda: znów 24 godziny i limit liczony od początku.
- W bibliotece nie ma stron niezapisanych, oryginałów dokumentów usuniętych z listy ani zaczernionych kopii. Jeśli dokument z listy zaczerniono w osobnej kopii, AI może zobaczyć jego pełną stronę. Gdy ma jej nie widzieć, pokaż tylko jeden dokument albo ukryj ten skan przed AI. Skanolia nie poda skanów ukrytych ani stron, które uzna za medyczne lub słabo odczytane. Może jakąś przeoczyć.
- **Program, który umie wykonywać polecenia, na przykład ChatGPT z Codex, Claude Code, VS Code, Cursor lub Gemini CLI, może otworzyć niezaszyfrowane pliki skanów bezpośrednio, z pominięciem Skanolii.** Powyższe ograniczenia go wtedy nie dotyczą.

AI w chmurze wysyła to, co dostanie, do swojej firmy. Ta firma może przechowywać dane poza Europejskim Obszarem Gospodarczym i, zależnie od planu i ustawień, ulepszać na nich swoje modele. Najpierw przeczytaj jej zasady. Skanolia nie ograniczy ani nie usunie tego, co zostało wysłane.

Przed przekazaniem strony Skanolia zasłania rozpoznane numery i kody oraz miejsca, których nie odczytała. Może coś pominąć. Nie zasłania nazwisk, adresów, kwot ani diagnoz. AI je zobaczy, jeśli ich nie zasłonisz. AI widzi cały skan z zasłoniętymi miejscami, także brzegi przycięte w dokumencie. Pytanie o dokument wyślesz dopiero wtedy, gdy każda strona była na ekranie albo została pominięta. Strony całej biblioteki idą bez podglądu.

Tekst ukryty na skanie może próbować zmylić program AI. Skanolia temu nie zapobiegnie.

„Co widziało AI” pokazuje przez 30 dni, które strony zostały przekazane, bez ich treści. Przy łączeniu Skanolia dopisuje się do pliku ustawień programu AI i zostawia obok kopie poprzedniego pliku, trzy ostatnie. W takiej kopii mogą być hasła, które program tam trzymał. Kopie zostają, dopóki ich nie usuniesz. Claude Code zmienia swój plik własnym poleceniem, więc przy nim kopii nie ma. Po rozłączeniu dostęp od razu się kończy. Wpis dodany przez odnośnik (VS Code, LM Studio) albo ręcznie zostaje w tamtym programie, dopóki go tam nie usuniesz.

Nazwy programów są znakami towarowymi ich właścicieli. Skanolia nie jest z nimi powiązana.

## Gdy do nas piszesz

Administratorem danych związanych z obsługą Twojej wiadomości jest Sebastian Tylkowski. Kontakt w sprawach prywatności i pomocy technicznej — support@xakune.com.

Zgłoszenia przyjmujemy wyłącznie e-mailem. Podanie danych jest dobrowolne. Potrzebujemy adresu zwrotnego, treści sprawy i tych informacji technicznych, które pozwolą ją rozwiązać. Nie wysyłaj prawdziwych skanów, haseł, kluczy ani danych innych osób. Nie publikujemy danych zgłaszających.

Pomoc, analizę błędów i zabezpieczanie programu opieramy na uzasadnionym interesie administratora w rozwiązywaniu problemów i ochronie użytkowników (art. 6 ust. 1 lit. f RODO). Gdy rozpatrzenie reklamacji jest niezbędne do wykonania umowy z Tobą, podstawą jest art. 6 ust. 1 lit. b. Gdy przepis wymaga podjęcia działań lub zachowania dokumentacji, stosujemy art. 6 ust. 1 lit. c w zakresie tego obowiązku. Ustalenie, dochodzenie lub obrona roszczeń służą ochronie praw administratora (art. 6 ust. 1 lit. f).

### Odbiorcy i czas przechowywania

Pocztę obsługuje OVHcloud w usłudze Zimbra. Nie przekierowujemy wiadomości na inną skrzynkę. Sprawa kończy się po udzieleniu końcowej odpowiedzi lub zakończeniu działań. Korespondencję dotyczącą pomocy, reklamacji i zgłoszeń bezpieczeństwa przechowujemy przez 12 miesięcy od zamknięcia sprawy, aby móc wrócić do rozwiązania, jeśli problem się powtórzy.

Okres 12 miesięcy odnosi się do naszej korespondencji w sprawie. System pocztowy filtruje wiadomości pod kątem spamu i złośliwego oprogramowania. Zgłoszenie pomyłki filtra może prowadzić do analizy treści i metadanych przez dostawcę i jego partnerów. Wiadomości zablokowane przez filtry podlegają odrębnym zasadom opisanym w [warunkach Zimbry OVHcloud](https://contract.eu.ovhapis.com/1.0/pdf/Zimbra-pl.pdf).

Jeśli sprawa wymaga udokumentowania incydentu, rozstrzygnięcia sporu albo wykonania obowiązku prawnego, zachowujemy tylko potrzebne informacje. Okres zależy od czasu niezbędnego do udokumentowania i obsługi incydentu, zakończenia postępowania, właściwego terminu przedawnienia roszczeń lub okresu wskazanego w przepisach. Po ustaniu przyczyny usuwamy zbędne dane.

W przypadkach określonych w RODO przysługuje Ci także prawo do przenoszenia danych. Możesz poprosić o dostęp do danych, sprostowanie, usunięcie lub ograniczenie przetwarzania na zasadach określonych w RODO. **Gdy podstawą jest uzasadniony interes, możesz wnieść sprzeciw z przyczyn związanych z Twoją szczególną sytuacją.** Napisz na adres podany wyżej. Możesz również złożyć skargę do właściwego organu nadzorczego, w Polsce do Prezesa UODO.

## Strona pobierania

Pobranie instalatora lub poprawek z GitHub Releases łączy przeglądarkę z usługą GitHub. Informacje o przetwarzaniu danych znajdziesz w [zasadach prywatności GitHub](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement).
