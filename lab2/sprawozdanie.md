# Laboratorium 2 – Od problemu do planu rozwiązania

**Repozytorium:** [GitHub](https://github.com/userofpi/tds)

**Aplikacja:** Claude Code (VS Code) · **Model:** Claude Opus 5.5 · **Poziom rozumowania:** high (1–2.12), xhigh (9.12)

**Zapis sesji:** [sesje/02-claude-code-lab2.txt](sesje/02-claude-code-lab2.txt), czyli właściwa sesja (1–9.12) w eksporcie `/export` z Claude Code. Sesja 01, pierwsza próba z 1.12 przerwana przeze mnie po kilku sekundach, nie została dołączona.

Po eksporcie podmieniono tylko nazwę komputera na `[usunięte]`. Zapis kończy się na poleceniu ponownego eksportu z 9.12, w tym samym miejscu co wcześniej oddany plik JSONL. Pominięto dalszą część dotyczącą zmiany formatu zapisu. Poza tym zapisy są niezmienione.

## 1. Cel i zakres

Prototyp otrzymuje tekst jednej wiadomości (temat i treść), a zwraca prawdopodobieństwo spamu oraz decyzję `spam` albo `ham`. Ma pomóc sprawdzić, czy na podstawie samego tekstu da się odróżnić spam od prawidłowej poczty. Działa lokalnie, nie łączy się ze skrzynką i nie usuwa wiadomości.

Plan opiera się na dostarczonym podziale: `train.csv` (180 wiadomości: 120 ham, 60 spam) i `validation.csv` (60: 40 ham, 20 spam). Pliki pozostają bez zmian. Dane są historyczne i mają ustalone proporcje klas, więc wynik nie potwierdzi skuteczności na współczesnej poczcie.

## 2. Wybrane podejście i uzasadnienie

**Podejście: lekka normalizacja tekstu → TF-IDF na słowach → regresja logistyczna z regularyzacją.**

### Dane i ich przygotowanie

Jeden wiersz to jedna wiadomość. Etykieta `label` jest poprawną odpowiedzią pochodzącą z korpusu. Służy do uczenia i oceny, ale nie jest wejściem modelu. `message_id` służy tylko do łączenia przewidywań z wiadomościami.

Sprawdzono oba pliki. Nie ma pustych pól, powtórzonych identyfikatorów ani identycznych tekstów, a sumy kontrolne, podział i etykiety zgadzają się z manifestem. Nie ma jednak nagłówków (nadawcy, serwerów), a wybrano tylko wiadomości o jednej części tekstowej. Prawie-duplikaty i wspólne wątki nie zostały usunięte (punkt 4).

| Przygotowanie | Dlaczego |
|---|---|
| Odczyt parserem CSV, kontrola sum, praca na kopii w pamięci | Treść zawiera przecinki i nowe linie, a oryginały mają pozostać bez zmian. |
| Małe litery i podział na słowa; `!` i `$` zostają jako osobne jednostki | W train `!` ma 41/60 spamu i 34/120 hamu, a `$` odpowiednio 33/60 i 10/120. |
| Zamiana adresów WWW, e-maili i liczb na wspólne znaczniki | Pojedynczy adres lub kwota rzadko się powtarza, a sama ich obecność jest informacją. Zamiana usuwa też adresy `taint.org` powstałe przy anonimizacji korpusu. |
| Dodatkowa liczba: udział wielkich liter | Zamiana na małe litery gubi ten sygnał, a linię pisaną wielkimi literami ma 29/60 spamu i 2/120 hamu. |
| Usunięcie linii `URL:` i `Date:` z początku treści | To format kanałów RSS: 33/120 hamu i 0/60 spamu. Model uczyłby się źródła wiadomości. |

Klas nie wyrównujemy, bo proporcja 2:1 jest umiarkowana. Nie usuwamy częstych słów, bo TF-IDF i tak zmniejsza ich wagę.

### Reprezentacja

Model przyjmuje liczby. W TF-IDF każde słowo ze słownika ma swoją pozycję w wektorze. Wartość rośnie, gdy słowo często występuje w wiadomości, a maleje, gdy występuje w wielu wiadomościach. Wektor jest skalowany do wspólnej długości, bo teksty mają od ok. 170 do ok. 20 000 znaków. Słownik obejmuje słowa obecne w co najmniej dwóch wiadomościach treningowych: 2698 z 6974, ponieważ 4276 słów wystąpiło tylko w jednej.

- **Zachowuje:** które słowa wystąpiły, jak często i jak są wyróżniające.
- **Pomija:** kolejność słów i kontekst (np. zasięg negacji), synonimy, konkretne adresy i kwoty oraz słowa spoza słownika. Na validation poza słownikiem jest ok. 19% wystąpień słów.

IDF nie korzysta z etykiet. O tym, czy słowo wskazuje na spam, decyduje dopiero model.

### Model i alternatywa

Regresja logistyczna przypisuje każdemu słowu wagę. Mnoży wagi przez wartości TF-IDF, sumuje je i zamienia wynik na liczbę od 0 do 1. Podczas uczenia porównuje odpowiedzi z etykietami i poprawia wagi tak, aby zmniejszyć błąd. Regularyzacja ogranicza duże wagi, co jest ważne przy 180 wiadomościach i ok. 2700 słowach.

| | Regresja logistyczna (wybrana) | Naiwny Bayes (alternatywa) |
|---|---|---|
| Uczenie | stopniowo poprawia wszystkie wagi razem | raz liczy częstości słów w każdej klasie |
| Mała liczba danych | wymaga regularyzacji | zwykle bardzo dobrze sobie radzi |
| Założenie | wkłady słów sumują się | słowa niezależne od siebie w ramach klasy |
| Prawdopodobieństwo | zwykle bardziej użyteczne do ustawienia progu | często przesadnie pewne |

Regresję wybrano, bo jej prawdopodobieństwa są zwykle mniej skrajne niż u naiwnego Bayesa. Dzięki temu łatwiej ustawić próg, który ogranicza błędne oznaczanie prawidłowej poczty. Regresja nie zakłada też niezależności słów, a jej wagi uczą się wspólnie, więc słowa często występujące razem nie są liczone podwójnie. Naiwny Bayes jest prostszy i może okazać się lepszy, dlatego porównamy oba modele (punkt 5).

Wykonano jedną małą próbę, tylko na train i z ustawieniami dobranymi na oko, aby zobaczyć, czego model się uczy. Wysokie wagi w stronę spamu dostały m.in. `!`, `you`, `$` i `free`, a w stronę hamu m.in. `date`, `url` i `re`. Dlatego linie `URL:` i `Date:` będą usuwane, a pozostałe ślady źródła sprawdzane. Próba nie mierzy jakości rozwiązania.

## 3. Kroki planu i ich zależności

| Krok | Potrzebuje | Powstaje | Do czego służy dalej |
|---|---|---|---|
| 1. Wczytanie i kontrola danych | pliki CSV, manifest | sprawdzone wiadomości, etykiety i identyfikatory | wejście do kroków 2, 3, 4, 7 i 8 |
| 2. Przygotowanie tekstu | tekst z kroku 1 | tekst po normalizacji; zapisane reguły | te same reguły działają przy ocenie i na nowych wiadomościach |
| 3. Grupy podobnych wiadomości | train i validation, bez etykiet | lista prawie-duplikatów i wspólnych wątków | podział w kroku 4 i dodatkowy wynik w kroku 8 |
| 4. Walidacja krzyżowa na train | kroki 2 i 3, etykiety train | wybrany model, regularyzacja, wariant tekstu i próg | ustawienia do kroku 5 |
| 5. Uczenie końcowe | cały train i ustawienia z kroku 4 | słownik z IDF, wagi i wyraz wolny | komplet zapisywany w kroku 6 |
| 6. Zapis | kroki 2, 4 i 5 | reguły tekstu, słownik z IDF, wagi, wyraz wolny i próg | bez nich nie da się powtórzyć klasyfikacji |
| 7. Klasyfikacja validation | krok 6, tekst validation | `message_id`, prawdopodobieństwo i decyzja | wejście do oceny |
| 8. Ocena | krok 7, etykiety validation | macierz pomyłek, miary, lista błędów | wnioski i korekty planu |

W kroku 4 train dzielimy na pięć części. Model uczy się na czterech, a sprawdzany jest na piątej, kolejno dla każdej z nich. Słownik i IDF za każdym razem budujemy tylko z czterech części. Podobne wiadomości muszą trafić do tej samej części, bo w samym train jest 9 par prawie-duplikatów.

**Uczenie a użycie.** Przy uczeniu potrzebne są etykiety, a słownik, IDF i wagi dopiero powstają. Przy klasyfikowaniu nowej wiadomości etykieta nie jest potrzebna, a wszystkie zapisane elementy pozostają niezmienione.

## 4. Planowana ocena

Validation pozostaje poza uczeniem, bo na wiadomościach, do których dopasowano wagi, wynik byłby zbyt dobry. Z tego samego powodu ustawień i progu nie dobieramy na validation. Ocenę końcową wykonujemy raz, łącząc decyzje z etykietami po `message_id`.

| | Decyzja: spam | Decyzja: ham |
|---|---|---|
| **Etykieta: spam (20)** | TP – wykryty spam | FN – przeoczony spam |
| **Etykieta: ham (40)** | FP – prawidłowa poczta oznaczona jako spam | TN – przepuszczona prawidłowa poczta |

- **Recall spamu**, TP/(TP+FN): jaką część spamu wykryto; reszta to spam przeoczony.
- **Odsetek fałszywych alarmów**, FP/(FP+TN): jaka część prawidłowej poczty została oznaczona jako spam. Ten błąd uznajemy za poważniejszy, bo można przegapić ważną wiadomość.
- **Precision spamu**, TP/(TP+FP): ile oznaczonych wiadomości to rzeczywiście spam. Zależy od proporcji klas, które są tu sztuczne.

Sama trafność nie wystarczy: odpowiedź „zawsze ham” daje 66,7% przy zerowym wykryciu spamu. Będzie ona punktem odniesienia.

**Próg** wybieramy w walidacji krzyżowej: najwyższy recall wśród progów dających najwyżej 2 fałszywe alarmy na 120 prawidłowych wiadomości. To przyjęte wymaganie, a nie wniosek z danych.

Wyniki podajemy także jako liczby, bo jeden przeoczony spam zmienia recall o 5 punktów procentowych, a jeden fałszywy alarm zmienia odsetek o 2,5 punktu. Różnic rzędu jednej lub dwóch wiadomości nie uznajemy za rozstrzygające.

**Dodatkowy wynik.** Pięć wiadomości validation (same spamy) ma prawie-duplikat w train (miara Jaccarda na ciągach pięciu kolejnych słów co najmniej 0,5, czyli wspólne ciągi stanowią co najmniej połowę wszystkich ciągów obu wiadomości), np. „Low Price Smokes” i „Discount Smokes”. Siedem ma w train wiadomość o tym samym temacie (6 ham, 1 spam). Łącznie to 11 różnych wiadomości. Te same miary policzymy też bez nich: na 15 spamach i 34 hamach. Podział pozostaje bez zmian.

## 5. Niewiadome i możliwe korekty

**Mają podstawę w danych lub dokumentacji:** zgodność etykiet z archiwami, rozłączność identyfikatorów i dokładnych tekstów, brak pustych pól, nienaruszone pliki, związek słów i znaków z klasą w train oraz ograniczenia opisane w README. Samych etykiet nie sprawdzano ręcznie.

| Wymaga sprawdzenia | Jak | Co zmieni plan |
|---|---|---|
| Czy model rozpoznaje spam, a nie źródło? `Re:` ma 50/120 hamu i 4/60 spamu, a cytaty `>` 56/120 i 3/60. | Walidacja krzyżowa z tymi śladami i bez nich; przegląd największych wag. | Wyraźny spadek bez śladów: raportujemy także wynik bez nich i zawężamy wnioski do poczty z list dyskusyjnych. |
| Czy regresja jest lepsza od naiwnego Bayesa? | Oba modele na tych samych częściach train i przy tym samym limicie fałszywych alarmów. | Bayes wykrywa o co najmniej 3 z 60 spamów więcej: wybieramy Bayesa. |
| Czy normalizacja i udział wielkich liter pomagają? | Walidacja krzyżowa z każdym z nich i bez niego. | Brak poprawy lub pogorszenie: wybieramy prostszy wariant. |
| Czy 180 wiadomości wystarczy? | Rozrzut wyników między częściami; uczenie na 50%, 75% i 100% train. | Duży rozrzut: silniejsza regularyzacja lub mniejszy słownik. Ciągły wzrost: potrzeba więcej danych. |
| Czy limit fałszywych alarmów da się spełnić? | Wyniki walidacji krzyżowej dla kolejnych progów. | Recall zbyt niski: uzgadniamy z zespołem inny kompromis albo zmieniamy reprezentację. |
| Czy podobne wiadomości zawyżają wynik? | Wynik na całym validation i bez 11 wiadomości. | Wyraźna różnica: za ważniejszy uznajemy wynik bez nich. |
| Czy pojedyncze słowa wystarczą? | Przegląd błędów z walidacji krzyżowej na train. | Przekręcone słowa: fragmenty znakowe. Błędy kontekstu: pary słów. |
| Czy wynik przeniesie się na współczesną pocztę? | Nie da się na tych danych; potrzebne nowe, oznaczone wiadomości. | Słaby wynik: ponowne uczenie i nowa ocena. |

Pierwsze pięć sprawdzeń oraz przegląd błędów wykonujemy przed oceną końcową, bo mogą zmienić model, próg lub przygotowanie danych. Jeśli błędy na validation skłonią do zmiany rozwiązania, rzetelna ocena nowej wersji będzie wymagała nowych danych.

**Zastrzeżenie.** Validation przeglądano już opisowo: braki, powtórzenia, liczebność cech i pokrycie słownika. Nie uczono na nim modelu ani nie mierzono jakości. Liczebności podane jako uzasadnienie przygotowania danych dotyczą wyłącznie train.
