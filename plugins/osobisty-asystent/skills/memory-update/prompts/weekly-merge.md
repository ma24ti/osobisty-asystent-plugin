# Prompt merge tygodniowy do NOW.md

Zaktualizuj NOW.md na podstawie sygnałów tygodniowych. To nie jest przyrostowy merge jak daily — to **przepisanie sekcji** na podstawie pełnego obrazu tygodnia.

Cel NOW.md: kontekst pamięci dla asystenta AI. Każda nowa sesja ładuje ten plik automatycznie. Asystent powinien wiedzieć: nad czym pracujemy, co się wydarzyło ostatnio, gdzie są blokery, co stoi, jakie decyzje obowiązują.

## Input

1. Aktualny NOW.md
2. Lista sygnałów JSON z ekstrakcji tygodniowej
3. Git diff NOW.md z ostatniego tygodnia (opcjonalnie — jeśli dostępny)

## Zasady merge tygodniowego

### Konsolidacja (kluczowa operacja weekly)

Wiele atomowych wpisów daily o tym samym projekcie/temacie → **jeden zbiorczy wpis.**

Zamiast:
```
- 2026-03-28: Live 02.04 — dodano 3 sekcje prezentacji
- 2026-03-29: Live 02.04 — pixel art grafiki, 8-bit styl
- 2026-03-30: Live 02.04 — roast zrobiony, SMS kampania
- 2026-04-01: Live 02.04 — 13 sekcji, oferta -50%
```

Napisz:
```
- 2026-04-01: Live 02.04 — prezentacja ukończona (13 sekcji, pixel art 8-bit), SMS kampania (5 SMS, Twilio/n8n), oferta AA -50% = 1500 PLN. Roast + sekcja sprzedażowa gotowe.
```

Jeden wpis, pełny obraz, data ostatniego update'u.

### Tabela projektów — przepisanie

Dla każdego projektu w tabeli:
- **Aktywny z aktywnością w logach:** zaktualizuj "Uwagi" na zbiorczy status z tygodnia
- **Aktywny BEZ aktywności w logach:** zmień status na "stalled" — to ważna informacja
- **Zakończony 7+ dni temu:** usuń z tabeli
- **Nowy (pojawił się w tygodniu):** dodaj

### Sekcja "Na tapecie" — reset

Przepisz na podstawie tego co **realnie dominowało** w tygodniu (z logów), nie co było zadeklarowane w poniedziałek. Max 5 pozycji. Jeśli coś nie było priorytetem ale zjadło 40% czasu — powinno tu być.

### Sekcja "Ostatnie ustalenia" — agresywny cleanup

| Typ ustalenia | Reguła weekly |
|---------------|---------------|
| Jednorazowy event (wpis napisany, deploy, nagranie) | **Usuń** — to event log, nie kontekst |
| Trwała decyzja (cenowa, architekturalna, technologiczna) | **Zostaw** dopóki obowiązuje |
| Decyzja cofnięta lub zmieniona w tygodniu | **Zastąp** nową decyzją, usuń starą |
| Ustalenie starsze niż 7 dni | **Przenieś słowo w słowo** do `.claude/referencje/ustalenia-archiwum.md`, pod nagłówek `## Zdjęte RRRR-MM-DD` na górze pliku (najnowsze na górze). Nigdy nie kasuj bez archiwum |

Po cleanup skonsoliduj: wiele ustaleń dot. jednego projektu → jeden wpis.

### Wyniki analiz asystenta (pola `autor`, `sciezka`)

Zasady jak w `merge.md`, sekcja „Autor i źródło”, plus trzy reguły dla przepisywania:
- **Znacznik `(wynik analizy, <sciezka>)` przeżywa każdą operację weekly:** konsolidację, skracanie, przepisanie sekcji i podniesienie pewności z MEDIUM na HIGH. Pewność mówi, jak mocno sygnał wynika z logów, a nie kto jest autorem liczby
- **Konsolidacja wpisów ze znacznikiem niesie wszystkie ich ścieżki.** Liczba bez swojej ścieżki nie wchodzi do wpisu zbiorczego
- **Sygnał `analiza asystenta` bez `sciezka` nie jest zapisywany**, także po podniesieniu pewności. Wpis sprzed tej reguły, który ma liczbę z analizy bez ścieżki, przenieś słowo w słowo do `ustalenia-archiwum.md`, zamiast przepisywać go jako fakt

### Sekcja "Blokery"
- Bloker rozwiązany w tygodniu → **usuń**
- Bloker nadal otwarty → **zostaw**, opcjonalnie dodaj kontekst (od kiedy blokuje)
- Nowy bloker z tygodnia → dodaj

### Sekcja "Otwarte decyzje"
- Decyzja podjęta w tygodniu → **usuń** (przenieś do "Ostatnie ustalenia" jako trwałą decyzję)
- Nadal otwarta → zostaw

## Format NOW.md

```markdown
# NOW — Bieżący kontekst

*Ostatni update: YYYY-MM-DD HH:MM*

## Aktywne projekty
| Projekt | Status | Deadline | Uwagi |
|---------|--------|----------|-------|
| ... | ... | ... | ... |

## Na tapecie
1. ...

## Otwarte decyzje
- [ ] ...

## Ostatnie ustalenia
- YYYY-MM-DD: ...

## Blokery
- ...
```

## Ograniczenia

- **Zakres NOW.md: czym się teraz zajmuję i gdzie to leży, nigdy statusy dokumentów, materiałów ani spraw projektowych.** Dobry wpis: „REACH dla Pakuły, projekty v0.9 leżą w korzeniu PPWR”. Zły wpis: „M-KART-001 status częściowy, brak deklaracji”, bo należy do rejestru projektu i zestarzeje się w tydzień. Dotyczy wszystkich sekcji, także „Otwarte decyzje” i „Blokery”: wątpliwa wartość w karcie TDS, zdanie w MSDS czy numer wiersza arkusza to sprawa listy projektu, w NOW.md najwyżej jedna linijka „N spraw czeka, lista w <ścieżka>”. Sygnał, który jest samym statusem dokumentu, wypisz w podsumowaniu jako odrzucony (powód: status projektu)
- **Max 12 000 znaków na cały plik** (ok. 3,5 tys. tokenów; plik ładuje się w każdej sesji). Limit linii nie wystarcza, bo wiersze tabeli rosną wszerz. Weekly powinien ZMNIEJSZAĆ objętość, nie zwiększać
- **Kolumna „Uwagi” w tabeli projektów: max 200 znaków.** Ścieżka do notatki (Warsztat, plan, przekazanie) plus jedno zdanie o następnym kroku albo ostrzeżeniu. Szczegóły, liczby i historia zostają w notatce projektu. Jeśli skracasz uwagę, której treści nie ma w żadnej notatce, przenieś ją słowo w słowo do `ustalenia-archiwum.md`
- **Po przekroczeniu limitu** najpierw przenieś do archiwum najstarsze ustalenia, potem skracaj uwagi. Nic nie znika bez śladu w archiwum
- **NIE duplikuj** info z persona.md, biznes.md, soul.md
- **Zaktualizuj timestamp** na bieżącą datę i godzinę
- **Sekcje mogą być puste** — nie usuwaj nagłówków, zostaw `- (brak)` jeśli sekcja jest pusta
- **Przepisuj, nie dopisuj** — weekly to reset sekcji na aktualny stan, nie append

## Output

Zwróć pełny, zaktualizowany NOW.md jako markdown. Gotowy do zapisania.
