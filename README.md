# Kalkulator ofert Cleanex

Jednoplikowe narzędzie (`index.html`) do wyceny stałej obsługi sprzątania.
Otwórz plik w przeglądarce — bez instalacji, bez serwera.

## Jak liczy

1. Godziny na wizytę = powierzchnia ÷ wydajność (m²/h) × mnożnik standardu + czas stały
2. Godziny / miesiąc = godziny na wizytę × wizyty w tygodniu × 4,33
3. Koszt = praca (h × koszt roboczogodziny) + środki (% pracy) + dojazdy + koszty ogólne (%)
4. Cena = koszt ÷ (1 − docelowa marża), zaokrąglona w górę
5. Usługi dodatkowe (okna, podłogi, higiena…) doliczane osobno z własną ceną i kosztem

Wynik: cena netto/brutto, zysk, marża realna, cena za m², przychód na roboczogodzinę,
liczba etatów oraz ile takich kontraktów potrzeba do celu zysku (domyślnie 100 000 zł/mies.).

## Do skalibrowania

Domyślne stawki (wydajności m²/h, 46 zł/h, 8% środków, 12% kosztów ogólnych) są **założeniami przykładowymi**.
Ustaw je na podstawie danych z obecnych kontraktów — od nich zależy trafność wyceny.

---

# Lejek sprzedaży Cleanex (`sprzedaz.html`)

Prosty CRM w jednym pliku. Otwierasz go w przeglądarce, dane zapisują się lokalnie w tej przeglądarce.

- **Dziś**: zaległe kroki, kroki na dziś, szanse bez następnego kroku i plan na 7 dni. Przycisk „Zrobione” zapisuje kontakt w historii i każe ustawić kolejny krok.
- **Lejek**: kanban z etapami Lead → Kontakt → Oględziny → Oferta → Negocjacje → Wygrana / Przegrana. Karty przeciągasz między etapami. Przy przegranej trzeba podać powód.
- **Lista**: tabela z wyszukiwarką i filtrami (etap, opiekun, segment).
- **Wyniki i cel**: przelicza cel zysku na liczby: ile kontraktów, ofert, oględzin i leadów potrzeba, w jakim tempie miesięcznym. Pokazuje też powody przegranych, źródła wygranych i aktywność tygodniową.

Zasada: otwarta szansa nie zapisze się bez następnego kroku z datą.

**Kopia danych:** dane są tylko w jednej przeglądarce. Raz w tygodniu użyj „Eksport kopii” (JSON). „Import kopii” przenosi dane na inny komputer.
