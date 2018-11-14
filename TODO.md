# Strony

- Strona główna
- Wyszukiwarka wykazów
- Moje konto
- Kopiuj stację
- Usuwanie wykazu i stacji
- Eksport wykazu
- Kontakt

# Do przeportowania

- Kompatybilność: /wykaz, /wszystkie-wykazy, /profil.
- Walidacja niezmapowanych foremek.
- Ciemne błędy (404, 500 itp.). Przerwa techniczna.
- CKEditor.
- Sitemap.xml.
- Cache: wykazów, publicznych list wykazów.
- Statystyki Piwik.
- Panel administracyjny.

# Konwersja DB z RLv2

- Wszystkie stringi nie-HTML: odescape'ować.
- RadioTable.appearance: uzupełnić brakujące klucze tablicy.
- RadioTable.columns: tylko widoczne kolumny zamiast wszystkich, kolumny jako wartości nie jako klucze.
- RadioStation.privateNumber/power: konwersja z 0 na NULL.

# Refaktoryzacja frontendu

- Przejrzeć skrypty JS, zapewne większość do przepisania. Szczególnie radiotablecolumnsui.
- Nazwy klas CSS z minusami zamiast camelCase.
- Foremki z |fieldset| i |div| zamiast |dl|.
- Rozwiązać kwestię ekranów logowania i rejestracji pod oddzielnymi URL-ami i jako karty.
- Czytelniejsze tytuły stron aplikacji. Np. edycja stacji — ale jakiej, gdzie, skąd.

# Inne

- Czytelniejsze komunikaty błędów walidacji. ValidationFlashErrorExtension: etykieta błędnego pola w komunikacie.
- Wynieść komunikaty UI do pliku tłumaczeń. Tłumaczenie UI na angielski.
- Testy.
- Przykładowe dane DB.