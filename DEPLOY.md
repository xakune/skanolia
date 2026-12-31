# Skanolia 1.0.1 · Windows x64

## Wdrożenie wewnętrzne

**Instalatory EXE i MSI nie mają podpisu cyfrowego. Windows może wyświetlić ostrzeżenie o nieznanym wydawcy.** Suma pozwala porównać zawartość pliku. Nie potwierdza tożsamości wydawcy. Jeśli wynik się różni, Windows blokuje instalację lub masz wątpliwości, przerwij instalację. Nie wyłączaj zabezpieczeń.

Pobierz instalator i EULA.txt z tego samego [oficjalnego wydania](https://github.com/xakune/skanolia/releases). Sprawdź sumy plików. Przeczytaj warunki przed instalacją. Działaj w imieniu organizacji tylko wtedy, gdy masz takie upoważnienie. Jeśli je przyjmujesz, użyj jednego z poniższych poleceń dla bieżącego użytkownika. Instalacja bez okna wymaga jawnego potwierdzenia. Nie generuj zgody automatycznie z pobranego pliku.

## Internal deployment

**The EXE and MSI installers are unsigned. Windows may show an unknown publisher warning.** A checksum lets you compare file contents. It does not authenticate the publisher. Stop if the values differ, Windows blocks the installation or you are unsure. Keep security features enabled.

Download the installer and EULA.txt from the same [official release](https://github.com/xakune/skanolia/releases). Verify both files and read the terms first. Only an authorised administrator may accept on behalf of an organisation. If you agree, choose one command below for the current user. Silent installation requires explicit acceptance. Never generate consent automatically from a download.

~~~powershell
Get-FileHash .\EULA.txt -Algorithm SHA256
~~~

~~~text
msiexec.exe /i Skanolia.msi /qn /norestart SKANOLIA_ACCEPT_TERMS=EF7426B83BD0E5E9503BF6B0538B07C85C3C4380F86D0EC0A1F02DFA4F750460
Skanolia-Setup.exe /VERYSILENT /SUPPRESSMSGBOXES /NORESTART /SKANOLIA_ACCEPT_TERMS=EF7426B83BD0E5E9503BF6B0538B07C85C3C4380F86D0EC0A1F02DFA4F750460
~~~

Zmiana warunków wymaga ponownego przeczytania i potwierdzenia. Odinstalowanie nie wymaga zgody. Zachowaj kopię EULA.txt i zapis decyzji we własnej dokumentacji wdrożenia.

Read and accept revised terms before deploying an update. Removal does not require acceptance. Retain the text and your decision in your own deployment records.
