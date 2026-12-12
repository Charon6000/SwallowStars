# SwallowStars

Terminalowa gra zręcznościowa napisana w C z użyciem biblioteki `ncurses`. Sterujesz jaskółką, która zbiera spadające gwiazdy, unika myśliwych i bossa, a w razie kłopotów może wezwać albatrosa-taksówkarza. Wyniki są zapisywane w osobnych rankingach dla każdego poziomu trudności.

## Spis treści

- [Rozgrywka](#rozgrywka)
- [Sterowanie](#sterowanie)
- [Wymagania i kompilacja](#wymagania-i-kompilacja)
- [Uruchomienie](#uruchomienie)
- [Poziomy trudności i konfiguracja](#poziomy-trudności-i-konfiguracja)
- [Rankingi](#rankingi)
- [Struktura repozytorium](#struktura-repozytorium)

## Rozgrywka

- **Cel:** zdobyć jak najwięcej gwiazd, zanim skończy się czas lub życie jaskółki.
- **Gwiazdy** spadają z góry ekranu. Po zebraniu zwiększają wynik (waga punktowa gwiazdy jest ustawiana w konfiguracji).
- **Myśliwi** pojawiają się stopniowo w trakcie gry. Odbijają się od krawędzi, a po chwili zatrzymują się i lecą na przechwycenie jaskółki. Każde zderzenie odbiera 1 punkt życia.
- **Boss** wchodzi do gry w określonej części rozgrywki i zadaje obrażenia zależne od konfiguracji.
- **Albatros-taksówka** ratuje jaskółkę: zabiera ją do bezpiecznej strefy na środku planszy. Myśliwi i boss, którzy do niej wlecą, są odsyłani na początek. Taksówkę można wezwać dopiero po zakończeniu poprzedniego kursu.
- **Koniec gry** następuje, gdy skończy się czas, jaskółka straci całe życie albo naciśniesz `q`. Po rozgrywce możesz od razu zagrać ponownie.

## Sterowanie

| Klawisz | Akcja |
| --- | --- |
| `w` / `s` / `a` / `d` | lot w górę / w dół / w lewo / w prawo |
| `o` | zwolnienie jaskółki (min. 1) |
| `p` | przyspieszenie jaskółki (maks. 5) |
| spacja | wezwanie albatrosa-taksówki |
| `r` | zagraj ponownie (po zakończeniu gry) |
| `q` | wyjście z gry |

## Wymagania i kompilacja

- kompilator C (`gcc`)
- biblioteka `ncurses` (na Debianie/Ubuntu pakiet `libncurses-dev`)
- terminal z obsługą kolorów

```bash
gcc main.c -lncurses -lm -o main
```

## Uruchomienie

```bash
./main
```

Na starcie gra poprosi w terminalu o:

1. **nazwę gracza** (jedno słowo),
2. **poziom trudności**: wpisz nazwę jednego z plików z katalogu `levels/` (`baby`, `easy`, `medium`, `hard`, `hell`).

Jeśli wpiszesz nieistniejący poziom, gra użyje domyślnej konfiguracji z pliku `.conf` (poziom `default`).

Okno gry wymaga dużego terminalu. Przybliżone minimum to `cols + 25` kolumn i `rows + 10` wierszy, gdzie `rows` i `cols` pochodzą z wybranej konfiguracji (np. poziom `baby` ma 160 kolumn, więc potrzebuje terminala o szerokości ok. 185 znaków).

## Poziomy trudności i konfiguracja

Każdy poziom to plik tekstowy w katalogu `levels/`. Domyślna konfiguracja jest w pliku `.conf`. Poziomy różnią się m.in. czasem gry, liczbą gwiazd, liczbą i prędkością myśliwych oraz zdrowiem jaskółki.

| Parametr | Znaczenie |
| --- | --- |
| `start time` | czas gry w sekundach |
| `seed` | ziarno generatora losowego (ta sama wartość daje tę samą rozgrywkę) |
| `window rows` / `window cols` | wysokość i szerokość pola gry |
| `max stars count` | maksymalna liczba gwiazd naraz |
| `max stars speed` | maksymalna prędkość gwiazd |
| `stars scoring weight` | liczba punktów za jedną gwiazdę |
| `max hunters size` | maksymalny rozmiar myśliwego (1-3) |
| `max hunters count` | liczba myśliwych w grze |
| `max hunters speed` | maksymalna prędkość myśliwych |
| `max hunters bounds` | maksymalna liczba odbić myśliwego od krawędzi |
| `max swallow health` | początkowe zdrowie jaskółki |
| `hunter attack after time` | czas (s) między zatrzymaniem myśliwego a atakiem |
| `albatros taxi speed` | prędkość albatrosa-taksówki |
| `max boss speed` | maksymalna prędkość bossa |
| `boss enter part` | w której części gry pojawia się boss (np. 2 = w połowie, 3 = po 2/3 czasu) |
| `boss damage` | obrażenia zadawane przez bossa |

Własny poziom stworzysz, kopiując istniejący plik w `levels/` i zmieniając wartości. Linie zaczynające się od `#` są komentarzami. Gra wczytuje maksymalnie 5 poziomów z katalogu.

Przykład (`.conf`):

```
start time = 60
seed = 42
window rows = 40
window cols = 120
max stars count = 10
max hunters count = 10
max swallow health = 3
...
```

## Rankingi

Wyniki każdego poziomu zapisują się w pliku o tej samej nazwie w katalogu `rankings/`. Każda linia ma format:

```
<miejsce> <nick> <punkty> <wykorzystany czas> <pozostałe życie>
```

Ranking jest wyświetlany obok planszy podczas gry.

## Struktura repozytorium

```
.
├── main.c        # cały kod gry
├── .conf         # domyślna konfiguracja
├── levels/       # konfiguracje poziomów: baby, easy, medium, hard, hell
└── rankings/     # tabele wyników poszczególnych poziomów
```
