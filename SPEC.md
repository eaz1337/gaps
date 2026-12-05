# gaps: skaner luk na Allegro

## Po co
Pierwsze narzędzie projektu „import z Chin + sprzedaż w Polsce”. Zanim wydam pieniądze na towar, skaner ma pokazać,
czy na Allegro istnieją nisze ze stałym popytem i małą konkurencją.

Dla każdej frazy lub kategorii skaner zbiera codziennie: liczbę ofert, medianę ceny, sprzedaż liderów i koncentrację
sprzedawców, a potem liczy „wynik luki” i układa ranking kandydatów.

Wzorce (SQLite + historia SCD2 + warstwa gold z rankingiem) są przeniesione z ai-love-cars. Kod i baza są osobne.

## Zakres
- W zakresie: Allegro REST API → baza SQLite → wynik luki → ranking.
- Poza zakresem na razie: monitor trendów (Google Trends, Amazon), analiza opinii przez LLM, kalkulator marży,
  raport na Telegramie, Docker i VPS. Dochodzą dopiero po etapie 3.

## Struktura

```
gaps/
├── CLAUDE.md               # zasady pracy z kodem
├── SPEC.md                 # ten plik
├── requirements.txt        # requests, pandas, numpy
├── requirements-dev.txt    # + pytest
├── .env.example            # ALLEGRO_CLIENT_ID, ALLEGRO_CLIENT_SECRET, GAPS_DB
├── phrases.csv             # frazy do skanowania: phrase, category_id, niche
├── collectors/
│   ├── db.py               # DB_PATH (GAPS_DB), OPEN_END, SCD2_COLUMNS, CREATE TABLE
│   ├── allegro_api.py      # OAuth2, odstępy między zapytaniami, ponawianie, stronicowanie
│   └── scan_allegro.py     # frazy → oferty → SCD2 + dzienny agregat
├── analysis/
│   ├── settings.py         # wszystkie progi i wagi
│   └── gold.py             # wynik luki i tabela gap_ranking
└── tests/
    ├── conftest.py         # baza w pamięci
    ├── fixtures/           # nagrane odpowiedzi API (JSON)
    ├── test_allegro_api.py
    ├── test_scan_allegro.py
    └── test_gold.py
```

Później: `run_all.sh`, `Dockerfile`, `docker-compose.yml`, `collectors/trends.py`, `analysis/margin.py`,
`analysis/report.py`.

## Baza (`collectors/db.py`)

```sql
CREATE TABLE IF NOT EXISTS phrases (
    phrase_id   INTEGER PRIMARY KEY,
    phrase      TEXT NOT NULL,
    category_id TEXT,
    niche       TEXT,
    active      INTEGER NOT NULL DEFAULT 1,
    UNIQUE (phrase, category_id)
);

-- historia ofert: nowa wersja wiersza tylko wtedy, gdy zmieni się któreś pole z SCD2_COLUMNS
CREATE TABLE IF NOT EXISTS offers_scd2 (
    offer_id    TEXT NOT NULL,
    phrase_id   INTEGER NOT NULL REFERENCES phrases,
    title       TEXT,
    seller_id   TEXT,
    price_pln   REAL,
    sold_count  INTEGER,      -- licznik „kupiło X osób”, jeśli API go zwraca
    stock       INTEGER,
    is_smart    INTEGER,
    valid_from  TEXT NOT NULL,
    valid_to    TEXT NOT NULL DEFAULT '9999-12-31 23:59:59',
    PRIMARY KEY (offer_id, phrase_id, valid_from)
);

-- dzienny agregat na frazę: tanie zapytania o trend bez przeliczania SCD2
CREATE TABLE IF NOT EXISTS phrase_daily (
    phrase_id      INTEGER NOT NULL REFERENCES phrases,
    day            TEXT NOT NULL,
    offers_count   INTEGER,      -- łączna liczba wyników z API
    median_price   REAL,
    top_sold_sum   INTEGER,      -- suma sold_count u 10 liderów
    sellers_count  INTEGER,
    top3_share     REAL,         -- udział 3 największych sprzedawców w sprzedaży
    PRIMARY KEY (phrase_id, day)
);
```

`SCD2_COLUMNS = ["title", "seller_id", "price_pln", "sold_count", "stock", "is_smart"]`

## Zbieranie danych (`collectors/`)

`allegro_api.py`
- token przez `client_credentials` (`https://allegro.pl/auth/oauth/token`), trzymany w pamięci, odświeżany po wygaśnięciu,
- `get(path, params)`: odstęp między zapytaniami, ponawianie przy 429 i 5xx,
  nagłówek `Accept: application/vnd.allegro.public.v1+json`,
- `iter_listing(phrase, category_id, limit)`: stronicowanie po `offset`.

`scan_allegro.py`
1. Wczytuje aktywne frazy z `phrases` (pierwsze uruchomienie: wypełnia tabelę z `phrases.csv`).
2. Dla każdej frazy pobiera oferty (np. pierwsze 200 posortowane po popularności).
3. SCD2: zamyka zmienione wiersze i dopisuje nową wersję; ofertom, które zniknęły, ustawia `valid_to = now`.
4. Liczy agregat i zapisuje go do `phrase_daily`.

## Wynik luki (`analysis/gold.py`)

```
demand      = przyrost top_sold_sum w ostatnich 30 dniach   (albo sama suma, dopóki nie ma historii)
competition = offers_count
crowding    = top3_share                                    (wysoki = rynek zajęty przez liderów)

gap_score = log1p(demand) / log1p(competition) * (1 - crowding)
```

Filtry przed rankingiem (`analysis/settings.py`):
- `MIN_MEDIAN_PRICE = 40`: poniżej tej ceny marża po prowizjach przestaje mieć sens,
- `MAX_OFFERS = 2000`,
- `MIN_DEMAND = 20`,
- `MIN_HISTORY_DAYS = 7`: trend nie z jednego dnia.

Wynik trafia do tabeli `gap_ranking` (phrase, niche, metryki, gap_score, day).

## Testy
- `test_allegro_api.py`: odświeżanie tokenu, ponawianie po 429, stronicowanie (podstawiony `requests` + `fixtures/`).
- `test_scan_allegro.py`: SCD2 (bez zmian nic nie dopisuje, zmiana ceny dodaje wersję, zniknięcie oferty ją zamyka)
  i poprawność agregatu.
- `test_gold.py`: wzór, filtry i kolejność rankingu na ręcznie przygotowanych danych.

## Plan
0. **Weryfikacja API, zanim powstanie reszta kodu.** Zarejestrować aplikację na apps.developer.allegro.pl,
   ręcznie wywołać `GET /offers/listing?phrase=...`, sprawdzić, czy jest dostęp i które pola wracają
   (cena, sprzedawca, licznik sprzedaży, liczba wyników). Zapisać kilka odpowiedzi do `tests/fixtures/`.
   Dostęp do tego endpointu bywał ograniczany: niezweryfikowane. Jeśli nie ma licznika sprzedaży,
   popyt liczymy ze spadku `stock` w czasie (stąd SCD2).
1. `db.py`, `allegro_api.py`, `scan_allegro.py` z testami. 20–50 fraz z niszy, którą znam, w `phrases.csv`.
2. Uruchamianie raz dziennie z crona na laptopie, zbieranie historii przez 2–3 tygodnie.
3. `gold.py` i ranking, potem ręczny przegląd: czy ranking wskazuje sensowne kandydatury?
4. Dopiero potem: trendy, kalkulator marży, raport na Telegramie, przeniesienie na VPS.

## Status
- 2026-12-05: utworzony szkielet (puste pliki), `CLAUDE.md`, `SPEC.md`. Następny krok: etap 0.
