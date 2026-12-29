# PM Claude App – Dokumentacja aplikacji

## 1. Opis i cel aplikacji
Aplikacja **PM Claude App** to prywatne, lokalne narzędzie analityczne (Business Intelligence) wykorzystywane wyłącznie na potrzeby własnego konta firmowego Allegro (**smart-protect**). Służy do monitorowania sprzedaży, ofert, kosztów/prowizji oraz skuteczności kampanii Allegro Ads w jednym lokalnym panelu.

## 2. Zakres funkcjonalny aplikacji
- Pobieranie podstawowych danych o koncie (test połączenia).
- Odczyt listy ofert oraz ich cen.
- Odczyt informacji o zamówieniach i zwrotach na potrzeby statystyk wewnętrznych.
- Odczyt opłat i prowizji (billing) do analizy rentowności (P&L).
- Odczyt danych kampanii Allegro Ads.

## 3. Sposób połączenia z Allegro
Aplikacja korzysta ze standardu **OAuth 2.0 (grant_type: authorization_code)** z przekierowaniem na lokalny adres (`http://localhost:8501`). Tokeny są autoryzowane jednorazowo w przeglądarce przez właściciela konta i automatycznie odświeżane przy użyciu `refresh_token`.

## 4. Wykorzystanie Allegro API i wymagane uprawnienia
| Scope | Funkcja aplikacji | Wykorzystanie |
|---|---|---|
| `allegro:api:sale:offers:read` | Import ofert | Odczyt danych o ofertach i cenach |
| `allegro:api:ads:read` | Analiza Allegro Ads | Odczyt statystyk kampanii reklamowych |
| `allegro:api:orders:read` | Statystyki sprzedaży | Odczyt zamówień i zwrotów |
| `allegro:api:billing:read` | Koszty i P&L | Odczyt opłat, prowizji i salda |
| `allegro:api:payments:read` | Kontrola płatności | Odczyt historii płatności |

## 5. Dostęp i bezpieczeństwo danych
Aplikacja uruchamiana jest wyłącznie lokalnie na komputerze właściciela. Klucze API (`Client ID`, `Client Secret`) oraz tokeny OAuth przechowywane są lokalnie w plikach chronionych przed udostępnianiem (`.env` / lokalna baza danych SQLite) i nie są przekazywane osobom trzecim ani na inne platformy.

## 6. Dane kontaktowe
- Kontakt w sprawach technicznych i weryfikacji aplikacji: **smartprotectallegro@gmail.com**
