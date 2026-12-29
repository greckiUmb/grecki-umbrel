\# BookOrbit na Umbrel



Osobista biblioteka do czytania e-booków, komiksów i słuchania audiobooków.



\## Pierwsze uruchomienie



1\. Zainstaluj BookOrbit ze sklepu Denny’s Community Store i uruchom aplikację z pulpitu Umbrel. W kreatorze konfiguracji wklej domyślne hasło wyświetlane przez Umbrel w polu tokenu konfiguracji. Następnie wybierz własną nazwę użytkownika administratora, adres e-mail i hasło. Tego konta będziesz używać przy kolejnych logowaniach.



2\. W aplikacji Umbrel Files skopiuj książki do folderu Downloads → BookOrbit → Books. Następnie utwórz bibliotekę w BookOrbit, wybierz ścieżkę /books i rozpocznij skanowanie. Nowe pliki umieszczaj w folderze Downloads → BookOrbit → Inbox, aby móc je przejrzeć w sekcji Library Dock przed dodaniem ich do biblioteki.



3\. Możesz wskazać inne lokalizacje dla obu folderów w Umbrel, przechodząc do BookOrbit → Settings → Folder access. Wybierz osobne lokalizacje dla biblioteki i skrzynki odbiorczej (Inbox). BookOrbit może porządkować pliki i zapisywać dane w wybranych folderach.



Lokalny adres HTTPS korzysta z portu 6061. Aby używać Kobo, KOReader lub OPDS, postępuj zgodnie z instrukcjami integracji w BookOrbit i użyj certyfikatu serwera, któremu Twoje urządzenie ufa.



Jeśli korzystasz z własnej domeny HTTPS, ustaw zmienną APP\_URL na ten adres w ustawieniach środowiska aplikacji Umbrel. Dzięki temu generowane linki i wywołania zwrotne (callbacks) będą korzystać z właściwego adresu.



\## Migracja z BookLore



BookOrbit korzysta z własnej bazy danych PostgreSQL i własnych folderów z książkami. Możesz go przetestować, pozostawiając BookLore i jego bazę danych MariaDB bez zmian.



1\. Wykonaj kopię zapasową BookLore i skopiuj pliki książek do nowej biblioteki. W pakiecie BookLore dostępnym w tym sklepie domyślny katalog z książkami znajduje się w lokalizacji app-data/denny-booklore/data/books w katalogu danych Umbrel.



Przed edycją metadanych lub rozpoczęciem importu przeskanuj skopiowane pliki w BookOrbit. Utwórz konta BookOrbit dla użytkowników, których postępy w czytaniu mają zostać przeniesione.



2\. Przed importem metadanych sprawdź wersję źródłową BookLore.



Wersja 1.2.1 BookLore dostępna w tym sklepie przechowuje nazwy plików w tabeli book. Importer BookOrbit wymaga tabeli book\_file.



W przypadku tej wersji należy przywrócić kopię zapasową BookLore w osobnej instancji, a następnie zaktualizować tę kopię do zgodnej wersji BookLore. W oficjalnym przewodniku migracji jako przetestowaną wskazano wersję 2.2.2.



Jeśli chcesz po prostu czytać książki, samo skanowanie wykonane w kroku 1 jest wystarczające.



3\. Przejdź do Settings → Maintenance → Import from Booklore i połącz kreator z kompatybilną bazą danych MariaDB, używając konta z uprawnieniami tylko do odczytu.



Jeśli przywrócona baza danych działa w Dockerze na tym samym Umbrel, możesz tymczasowo podłączyć jej kontener do sieci denny-bookorbit\_library, nadając mu unikalny alias sieciowy. Następnie wpisz ten alias jako adres hosta bazy danych.



Użyj wewnętrznego portu 3306. Opcjonalna ścieżka katalogu multimediów (media root) jest potrzebna wyłącznie wtedy, gdy chcesz zaimportować oryginalne obrazy okładek.



4\. Przyporządkuj użytkowników i ścieżki bibliotek ze źródłowego BookLore do ich odpowiedników w BookOrbit.



Uruchom import próbny (dry run) i sprawdź dopasowane książki, niedopasowane pliki oraz ostrzeżenia.



Rozpocznij właściwy import, gdy podgląd będzie zgodny z zawartością Twojej kolekcji.



Zachowaj kopię zapasową do czasu sprawdzenia kilku książek, wyróżnień tekstu (highlights) i pozycji czytania. Adnotacje w plikach PDF oraz niektóre preferencje czytnika nie zostaną przeniesione.



\[BookOrbit migration guide](https://bookorbit.app/migration/) · \[BookLore releases](https://github.com/booklore-app/booklore/releases)



\## Kopia zapasowa



Wykonuj kopię zapasową danych aplikacji, obu wybranych folderów z plikami multimedialnymi oraz klucza seed Umbrel.



Dane aplikacji zawierają bazę danych oraz okładki i ustawienia BookOrbit.



Klucz seed zabezpiecza dane uwierzytelniające przechowywane na potrzeby migracji i opcjonalnych integracji.



Przed ręcznym kopiowaniem bazy danych z systemu plików zatrzymaj BookOrbit.



\[BookOrbit 3.11.0 source](https://github.com/bookorbit/bookorbit/tree/v3.11.0) · \[Reader and device guides](https://bookorbit.app/) · \[Community request](https://github.com/dennysubke/dennys-umbrel-app-store/issues/99)



