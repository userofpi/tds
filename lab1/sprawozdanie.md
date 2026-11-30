# Laboratorium 1 – Podstawy pracy z agentem

**Repozytorium:** [GitHub](https://github.com/userofpi/tds)

**Aplikacja:** Claude Code (VS Code) · **Model:** Claude Opus 5.5 · **Poziom rozumowania:** high

## 1. Wynik, granice i odbiór zadania

Zadanie polegało na utworzeniu raportu `project/results/exercise-summary.json` na podstawie danych z `project/data/exercise.csv`. Skrypt `describe_data.py` zlicza istniejące etykiety, a nie klasyfikuje wiadomości.

W etapie 1 dozwolone było odczytywanie plików, uruchomienie skryptu i testu oraz zapis raportu, bez zmieniania kodu, danych i testów. W etapie 2 można było dodatkowo zmienić jedną etykietę i odświeżyć raport.

Odbiór obejmował wskazanie wejścia i miejsca zapisu raportu, odczyt jego treści, podanie wykonanego polecenia, wyniku procesu i testu oraz zgłoszenie niewykonanych kroków. Zakres został omówiony z agentem przed uruchomieniem. W zapisie nie ma osobnego potwierdzenia jego formalnej akceptacji ani obejrzenia jednej rzeczywistej wiadomości z `exercise.csv`; ten ostatni krok pozostał do uzupełnienia.

## 2. Utworzenie raportu

Agent wykonał polecenia lokalnie na moim komputerze z macOS (ARM64), za pomocą narzędzia Bash w Claude Code (rozszerzenie VS Code). Model wybrał polecenie, aplikacja obsłużyła wywołanie narzędzia, komputer wykonał skrypt w Pythonie, a wynik procesu wrócił do modelu. Obliczenia wykonał więc program na komputerze, a nie sam model. Sprawdził katalog roboczy (`pwd`) i wersję Pythona (`python3 --version`). Katalog roboczy to `/Users/maciek/Uczelnia/TDS/project`, a wersja Pythona podana w sesji i raporcie to `3.15.2`.

Zgodnie z instrukcją w `README.md` (linie 22–41) uruchomiono:

```bash
python3 describe_data.py --data data/exercise.csv --out results/exercise-summary.json
```

Proces zakończył się kodem wyjścia `0`. Pierwszy udokumentowany przebieg dał 8 wiadomości, w tym 5 `ham` (zwykła poczta) i 3 `spam` (niechciana poczta). Są to liczby rekordów CSV, a nie fizycznych linii pliku. Pole `message_id` identyfikuje wiadomość, `text` zawiera jej treść, a `label` określa przypisaną etykietę.

Raport odczytano po zakończeniu procesu. Pole `input_file` wskazywało właściwy plik `data/exercise.csv` (ścieżka bezwzględna). Suma kontrolna `input_sha256` była zgodna z wynikiem `shasum -a 256 data/exercise.csv`. W raporcie zapisano również informacje o interpreterze i katalogu roboczym.

Przed uruchomieniem istniał już raport, którego wcześniejszej treści agent nie odczytał. Wynik etapu 1 powiązano jednak z nowym przebiegiem na podstawie kodu wyjścia `0`, komunikatu `Messages: 8; labels: {'ham': 5, 'spam': 3}` oraz czasu modyfikacji pliku (16:55:11). Sama obecność pliku nie potwierdza udanego uruchomienia.

**Końcowy raport po etapie 2:** [exercise-summary.json](https://github.com/userofpi/tds/blob/main/lab1/project/results/exercise-summary.json).

## 3. Wyjaśnienie fragmentu kodu i mały przypadek

Wybrałem fragment `describe_data.py`, linie 15–23, dotyczący `csv.DictReader` oraz warunku:

```python
if None in row or any(not value or not value.strip() for value in row.values()):
    raise ValueError(f"Record {number}: missing or extra field.")
```

Rozumiem to tak: parser odczytuje rekordy CSV, a nie pojedyncze linie tekstu. Pole w cudzysłowie może zawierać przecinki i znaki nowej linii. Gdy w rekordzie jest za dużo pól, `DictReader` zapisuje nadmiar pod kluczem `None`. Warunek wykrywa także brakujące i puste pola.

Przypadek przygotowany w katalogu tymczasowym poza projektem:

```csv
message_id,text,label
m1,"Subject: Meeting
Hi team,
see you at 10.",ham
m2,Subject: Cheap offer, click now,spam
```

**Przewidywanie:** uznałem, że parser zobaczy dwa rekordy, a przecinek w treści ujętej w cudzysłów nie zaburzy odczytu. Nie uwzględniłem jednak przecinka w drugiej wiadomości, której treść nie była ujęta w cudzysłów.

**Sprawdzenie:** agent uruchomił `describe_data.py` na tym pliku i odczytał wynik parsera. Skrypt zwrócił `Error: Record 2: missing or extra field.` oraz kod wyjścia `1`. Raport `wynik.json` nie powstał.

**Wniosek:** plik ma pięć fizycznych linii i dwa rekordy, ale drugi rekord ma cztery wartości zamiast trzech. Nadmiarowe pole trafia pod klucz `None` i program przerywa działanie. Przecinek w polu `text` nie jest separatorem, jeśli pole jest ujęte w cudzysłów. Numer 2 w komunikacie oznacza drugi rekord, a nie drugą fizyczną linię pliku. Próba nie zmieniła plików projektu.

## 4. Uruchomienie gotowego testu

Z katalogu `project/` uruchomiono:

```bash
python3 -m unittest discover -s tests -v
```

Test `test_cli_writes_expected_counts` z `tests/test_report.py` zakończył się sukcesem: `Ran 1 test in 0.036s`, `OK`, kod wyjścia `0`.

Test korzysta z osobnego pliku `tests/fixtures/messages.csv`, zawierającego trzy syntetyczne wiadomości. Sprawdza kod wyjścia programu, istnienie i poprawność JSON oraz zgodność pól `input_file`, `total_messages` i `label_counts` z oczekiwanymi wartościami: 3 wiadomości, 2 `ham` i 1 `spam`. Raport testowy powstaje w katalogu tymczasowym. Test nie sprawdza bezpośrednio danych `exercise.csv`, sumy kontrolnej ani wszystkich możliwych błędów wejścia.

## 5. Zmiana etykiety i ponowne wykonanie

W pliku `data/exercise.csv` zmieniono etykietę wiadomości o identyfikatorze `exercise-001` z `ham` na `spam` (linia 24). Była to celowa zmiana ćwiczeniowa, a nie ponowna ocena treści wiadomości. Agent wykonał kopię pliku przed edycją, a następnie porównał pliki i poszczególne rekordy, potwierdzając zmianę tylko jednego pola `label`.

Oczekiwany skutek tej zmiany to zmniejszenie liczby `ham` o jeden, zwiększenie liczby `spam` o jeden i pozostawienie całkowitej liczby wiadomości bez zmian. Takie przewidywanie ustalono z pomocą agenta przed ponownym wykonaniem skryptu. W sesji liczby i uzasadnienie podał agent, a nie ja samodzielnie.

Po zmianie etykiety agent zatrzymał pracę bez uruchamiania programu i testu oraz bez modyfikowania raportu. Stary raport nie aktualizował się automatycznie: nadal wskazywał 5 `ham` i 3 `spam`, mimo zmienionego CSV. Dlatego należało ponownie uruchomić polecenie z punktu 2, sprawdzić kod wyjścia, odczytać raport i porównać jego sumę SHA-256 oraz liczebności z aktualnym CSV. Agent wykonał również niezależne zliczenie etykiet parserem CSV. Nie ponawiano testu, ponieważ kod i dane testowe pozostały bez zmian, a test nie korzysta z `exercise.csv`. Liczebności w JSON nie były poprawiane ręcznie.

| Pole | Przed zmianą (16:55:11) | Oczekiwany wynik | Po ponownym wykonaniu (17:29:28) |
|---|---:|---:|---:|
| `total_messages` | 8 | 8 | 8 |
| `ham` | 5 | 4 | 4 |
| `spam` | 3 | 4 | 4 |

Końcowy przebieg zakończył się kodem `0`, a raport zgadzał się z przewidywaniem. Suma SHA-256 po zmianie to `7dc8080df480e67e5361218ae0e75f26c963ede9d72788985b25cedb818b8152` i jest zgodna z niezależnym obliczeniem. Przed zmianą suma zaczynała się od `95e9049f`. Kod, testy i pozostałe dane nie zostały zmienione. Suma zapisana w `data/manifest.json` pozostała nieaktualna po celowej edycji danych ćwiczeniowych.

Na kopii ćwiczeniowej można celowo zmienić etykietę, aby sprawdzić działanie programu. Przy ważnych danych należałoby najpierw uzyskać zgodę na zmianę, zabezpieczyć oryginał i pracować na kopii, aby nie utracić danych ani ich pierwotnego znaczenia.
