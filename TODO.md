# Refaktoryzacja frontendu

- Przejrzeć skrypty JS, zapewne większość do przepisania. Szczególnie radiotablecolumnsui.
- Nazwy klas CSS z minusami zamiast camelCase.
- Foremki z |fieldset| i |div| zamiast |dl|.
- Rozwiązać kwestię ekranów logowania i rejestracji pod oddzielnymi URL-ami i jako karty.
- Czytelniejsze tytuły stron aplikacji. Np. edycja stacji — ale jakiej, gdzie, skąd.

# Panel administracyjny

- Dziennik błędów. Konfiguracja logowania ich.
- Lista użytkowników, usuwanie. Zmiana hasła.
- Lista wykazów, usuwanie, podgląd niepublicznych/prywatnych.
- CLI?

# Do przeportowania

- Komunikaty błędów walidacji.
- Ciemne błędy (404, 500 itp.). Przerwa techniczna.
- CKEditor.
- Sitemap.xml.
- Cache: wykazów, publicznych list wykazów.
- Statystyki Piwik.

# Inne

- ValidationFlashErrorExtension: etykieta błędnego pola w komunikacie.
- Wynieść komunikaty UI do pliku tłumaczeń. Tłumaczenie UI na angielski.
- Testy automatyczne.
- Przykładowe dane DB.
- Przejrzeć i dobrać starannie zależności projektu, composer.