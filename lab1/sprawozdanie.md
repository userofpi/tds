# Laboratorium 1 – Podstawy pracy z agentem

**Repozytorium:** [GitHub](https://github.com/userofpi/tds)

**Aplikacja:** Claude Code (VS Code) · **Model:** Claude Opus 5.5 · **Poziom rozumowania:** high (sesja 01), xhigh (sesja 02)

**Zapis sesji:** [01 – wykonanie zadania (30.11–1.12)](sesje/01-claude-code-lab1.txt), [02 – poprawki (9.12)](sesje/02-claude-code-lab1.txt)

## Poprawki z 9.12

- Zapis sesji 01 to teraz pełny eksport z Claude Code (`/export`). Wcześniej oddany plik JSONL był ucięty o 17:29 i nie obejmował przygotowania repozytorium ani uzupełnienia linków w sprawozdaniu. Samo sprawozdanie z 30.11 powstało poza sesją Claude Code (plik z 17:56). Na pytanie agenta o inne sesje z agentem odpowiedziałem, że ich nie było (sesja 01).
- Oba eksporty sesji zamaskowano już po ich wygenerowaniu. Podmieniono tylko nazwisko, nazwę klucza SSH i nazwę komputera, a w sesji 02 także fragment domeny mojego adresu e-mail. Reszta treści eksportów jest niezmieniona.
- Uzupełniłem brakujący krok etapu 1: obejrzenie jednej wiadomości z `exercise.csv` (punkt 2).
- Powtórzyłem etap 2, ponieważ 30.11 przewidywanie i wybór operacji podał agent, a nie ja (punkt 5). Końcowy raport pochodzi z przebiegu z 9.12.
- 1.12 folder `project/` przeniesiono do `lab1/project/`. Ścieżki z przebiegu z 30.11 w punkcie 2 wskazują dawne położenie.

## 1. Wynik, granice i odbiór zadania

Zadanie polegało na utworzeniu raportu `project/results/exercise-summary.json` na podstawie danych z `project/data/exercise.csv`. Skrypt `describe_data.py` zlicza istniejące etykiety, a nie klasyfikuje wiadomości.

W etapie 1 dozwolone było odczytywanie plików, uruchomienie skryptu i testu oraz zapis raportu, bez zmieniania kodu, danych i testów. W etapie 2 można było dodatkowo zmienić jedną etykietę i odświeżyć raport.

Odbiór obejmował wskazanie wejścia i miejsca zapisu raportu, odczyt jego treści, podanie wykonanego polecenia, wyniku procesu i testu oraz zgłoszenie niewykonanych kroków. Zakres został omówiony z agentem przed uruchomieniem. W zapisie nie ma osobnego potwierdzenia jego formalnej akceptacji. Obejrzenie jednej wiadomości z `exercise.csv` uzupełniłem 9.12 (punkt 2).

## 2. Utworzenie raportu

Agent wykonał polecenia lokalnie na moim komputerze z macOS (ARM64), za pomocą narzędzia Bash w Claude Code (rozszerzenie VS Code). Model wybrał polecenie, aplikacja obsłużyła wywołanie narzędzia, komputer wykonał skrypt w Pythonie, a wynik procesu wrócił do modelu. Obliczenia wykonał więc program na komputerze, a nie sam model. Sprawdził katalog roboczy (`pwd`) i wersję Pythona (`python3 --version`). Katalog roboczy to `/Users/maciek/Uczelnia/TDS/project`, a wersja Pythona podana w sesji i raporcie to `3.15.2`. Przebiegi z 9.12 wykonano po przeniesieniu folderu, w `/Users/maciek/Uczelnia/TDS/lab1/project`, z tą samą wersją Pythona.

Zgodnie z instrukcją w `README.md` (linie 22–41) uruchomiono:

```bash
python3 describe_data.py --data data/exercise.csv --out results/exercise-summary.json
```

Proces zakończył się kodem wyjścia `0`. Pierwszy udokumentowany przebieg dał 8 wiadomości, w tym 5 `ham` (zwykła poczta) i 3 `spam` (niechciana poczta). Są to liczby rekordów CSV, a nie fizycznych linii pliku.

9.12 obejrzałem jedną wiadomość: `exercise-008` (linie 187–203 w `data/exercise.csv`, etykieta `ham`, pytanie z listy dyskusyjnej o system Solaris). Moje wyjaśnienie pól: `message_id` to identyfikator wiadomości, `text` to jej zawartość, a `label` to etykieta, czyli informacja, czy wiadomość jest spamem, czy nie. Agent uzupełnił, że w tym rekordzie `text` obejmuje temat (`Subject:`) i treść oraz zajmuje 17 fizycznych linii, ale jest jedną wiadomością, bo stoi w cudzysłowie. Etykietę nadali autorzy zbioru, a program tylko ją liczy.

Raport odczytano po zakończeniu procesu. Pole `input_file` wskazywało właściwy plik `data/exercise.csv` (ścieżka bezwzględna). Suma kontrolna `input_sha256` była zgodna z wynikiem `shasum -a 256 data/exercise.csv`. W raporcie zapisano również informacje o interpreterze i katalogu roboczym.

Przed uruchomieniem istniał już raport z godziny 16:16, którego treści agent nie odczytał. Powstał poza zapisaną sesją i nie wiadomo, z jakiego przebiegu pochodził. Wynik etapu 1 powiązano jednak z nowym przebiegiem na podstawie kodu wyjścia `0`, komunikatu `Messages: 8; labels: {'ham': 5, 'spam': 3}` oraz czasu modyfikacji pliku (16:55:11). Sama obecność pliku nie potwierdza udanego uruchomienia.

**Końcowy raport po etapie 2:** [exercise-summary.json](https://github.com/userofpi/tds/blob/main/lab1/project/results/exercise-summary.json) (przebieg z 9.12, 16:03:59): 8 wiadomości, 4 `ham` i 4 `spam`.

## 3. Wyjaśnienie fragmentu kodu i mały przypadek

Poprosiłem agenta o krótki fragment „z jakimś mechanizmem”. Zaproponował `describe_data.py`, linie 15–23, a ja ten wybór przyjąłem. Fragment dotyczy `csv.DictReader` oraz warunku:

```python
if None in row or any(not value or not value.strip() for value in row.values()):
    raise ValueError(f"Record {number}: missing or extra field.")
```

Moimi słowami, z sesji 01: mechanizm CSV patrzy na cudzysłowy, więc to, co jest w cudzysłowie, uzna za całość. Dlatego będą 2 wiadomości, a przecinek tego nie zmienia.

Szczegóły wyjaśnił agent i przyjmuję jego wyjaśnienie: parser odczytuje rekordy CSV, a nie pojedyncze linie tekstu. Pole w cudzysłowie może zawierać przecinki i znaki nowej linii. Gdy w rekordzie jest za dużo pól, `DictReader` zapisuje nadmiar pod kluczem `None`. Warunek wykrywa także brakujące i puste pola.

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

**Wniosek**, sformułowany z pomocą agenta: plik ma pięć fizycznych linii i dwa rekordy, ale drugi rekord ma cztery wartości zamiast trzech. Nadmiarowe pole trafia pod klucz `None` i program przerywa działanie. Przecinek w polu `text` nie jest separatorem, jeśli pole jest ujęte w cudzysłów. Numer 2 w komunikacie oznacza drugi rekord, a nie drugą fizyczną linię pliku. Próba nie zmieniła plików projektu.

## 4. Uruchomienie gotowego testu

Z katalogu `project/` uruchomiono:

```bash
python3 -m unittest discover -s tests -v
```

Test `test_cli_writes_expected_counts` z `tests/test_report.py` zakończył się sukcesem: `Ran 1 test in 0.036s`, `OK`, kod wyjścia `0`.

Test korzysta z osobnego pliku `tests/fixtures/messages.csv`, zawierającego trzy syntetyczne wiadomości. Sprawdza kod wyjścia programu, istnienie i poprawność JSON oraz zgodność pól `input_file`, `total_messages` i `label_counts` z oczekiwanymi wartościami: 3 wiadomości, 2 `ham` i 1 `spam`. Raport testowy powstaje w katalogu tymczasowym. Test nie sprawdza bezpośrednio danych `exercise.csv`, sumy kontrolnej ani wszystkich możliwych błędów wejścia.

## 5. Zmiana etykiety i ponowne wykonanie

**30.11.** Zmieniono etykietę `exercise-001` z `ham` na `spam`, a raport po ponownym uruchomieniu (17:29:28) pokazał 8 wiadomości: 4 `ham` i 4 `spam`. Przewidywanie i wybór operacji podał jednak wtedy agent, zanim sam cokolwiek przewidziałem. Dlatego 9.12 powtórzyłem etap 2 (sesja 02).

**Powrót do stanu wyjściowego.** Agent przywrócił etykietę `exercise-001` na `ham`. Suma SHA-256 pliku wróciła do `95e9049f…` zapisanej w `data/manifest.json`, czyli plik jest identyczny z oryginałem. Skrypt uruchomiony o 15:49:06 zakończył się kodem `0` i zapisał raport: 8 wiadomości, 5 `ham`, 3 `spam`.

**Zmiana etykiety.** Wybrałem wiadomość `exercise-001` i zleciłem zmianę jej etykiety z `ham` na `spam` (15:53:09, linia 24). Była to celowa zmiana ćwiczeniowa, a nie ponowna ocena treści wiadomości. Agent wykonał kopię pliku przed edycją i porównał pliki: zmieniła się tylko linia 24 i tylko pole `label`, a pozostałe 7 rekordów jest bez zmian. Programu, testu ani raportu wtedy nie uruchamiano.

**Moje przewidywanie i wybór operacji, przed uruchomieniem.** Raport z 15:49:06 nie opisywał już aktualnych danych. Przewidziałem 4 `ham`, 4 `spam` i łącznie 8 wiadomości. Najpierw chciałem uruchomić test, ale test nie czyta `exercise.csv`, tylko swoje dane testowe, więc nie odświeżyłby raportu. Przyjąłem propozycję agenta: ponownie uruchomić skrypt i sprawdzić kod wyjścia, odczytać raport i porównać go z przewidywaniem, a następnie powiązać raport z tym uruchomieniem przez sumę SHA-256, godzinę zapisu i wyjście skryptu. Testu nie ponawiano, ponieważ kod i dane testowe pozostały bez zmian.

**Wynik.** Skrypt uruchomiony o 16:03:59 zakończył się kodem `0` i wypisał `Messages: 8; labels: {'ham': 4, 'spam': 4}`. Raport zapisano o 16:03:59, czyli po zmianie etykiety. Jego `input_sha256` to `7dc8080df480e67e5361218ae0e75f26c963ede9d72788985b25cedb818b8152` i zgadza się z `shasum -a 256` pliku po zmianie. Niezależne zliczenie etykiet parserem CSV dało 4 `ham` i 4 `spam`. Liczebności w JSON nie były poprawiane ręcznie.

| Pole | Przed zmianą (15:49:06) | Moje przewidywanie | Po ponownym wykonaniu (16:03:59) |
|---|---:|---:|---:|
| `total_messages` | 8 | 8 | 8 |
| `ham` | 5 | 4 | 4 |
| `spam` | 3 | 4 | 4 |

Kod, testy i pozostałe dane nie zostały zmienione. Suma zapisana w `data/manifest.json` pozostała nieaktualna po celowej edycji danych ćwiczeniowych.

Na kopii ćwiczeniowej można celowo zmienić etykietę, aby sprawdzić działanie programu. Przy ważnych danych należałoby najpierw uzyskać zgodę na zmianę, zabezpieczyć oryginał i pracować na kopii, aby nie utracić danych ani ich pierwotnego znaczenia.
