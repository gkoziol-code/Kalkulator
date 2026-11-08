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
