# Etap 3, krok 4 — cykle życia, stany i przejścia

## Po co to jest

Żeby na pytanie „czy da się X, gdy rezerwacja (albo oferta) jest w sytuacji Y?” była jedna odpowiedź w jednym miejscu. Przy okazji wychodzą pytania, których nikt jeszcze nie rozstrzygnął.

## W skrócie

- **Stan:** w jakiej sytuacji jest rzecz. Oferta jest szkicem albo jest opublikowana.
- **Akcja:** ktoś coś robi, np. „anuluj”. **Zdarzenie:** coś dzieje się samo, np. mija czas.
- **Przejście:** akcja zmienia stan. **Warunek:** „ale tylko jeśli…”.
- **Tabela przejść:** każda para stan × akcja dostaje wpis i żadna nie zostaje pusta.
- **Czas:** jeśli coś wynika tylko z zegara, zwykle nie zapisujesz tego jako stanu, tylko liczysz na bieżąco.

## Pojęcia

### 1. Stan

Sytuacja rzeczy, od której zależy, co wolno z nią dalej zrobić.

- **Nestumi:** szkicu oferty nie widać w katalogu i nie da się go zarezerwować (R-006). Po publikacji oferta jest w katalogu i można ją rezerwować (słownik: Oferta). To dwa stany, bo wolno w nich co innego.
- **Stan końcowy:** stan, z którego nie da się już wyjść. Anulowanej rezerwacji nie da się przywrócić (R-042).
- **To nie jest:** każda zmiana danych. Jeśli po zmianie wolno robić to samo co przedtem, stan się nie zmienił. Tak jest np. przy edycji opisu oferty (R-007).
- **To nie jest też:** usunięcie. Anulowana rezerwacja zostaje w historii (słownik: Anulowanie).

### 2. Akcja i zdarzenie

To, co powoduje zmianę stanu. **Akcja** to ktoś coś robi. **Zdarzenie** to coś, co dzieje się samo.

- **Nestumi:**
  - anulowanie to akcja uczestnika albo prowadzącego (R-041),
  - potwierdzenie robi system (słownik: Potwierdzenie),
  - rozpoczęcie spotkania to moment w czasie, którego nikt nie klika (R-043).
- **To nie jest:** krok na ekranie. „Otwiera okno ze szczegółami” to jeszcze nie akcja. Akcją jest zatwierdzone anulowanie.

**Front:** akcja to czasownik (`dispatch({ type: 'CANCEL' })`), stan to przymiotnik (*anulowana*).

### 3. Przejście i warunek

**Przejście:** stan przed + akcja → stan po. **Warunek:** to, co musi być prawdą w chwili akcji, żeby przejście się udało.

- **Nestumi:** R-043. Aktywną rezerwację można anulować tylko do rozpoczęcia spotkania.
- Jeśli warunek nie jest spełniony, nic się nie zmienia. Rezerwacja zostaje w tym samym stanie (por. R-023: nieudana próba niczego nie tworzy).
- **To nie jest:** skutek. To, że anulowanie zwalnia czas prowadzącego, dzieje się *po* przejściu i nie jest jego warunkiem.

### 4. Tabela przejść

Wiersze to stany, kolumny to akcje. W każdej komórce jest jeden z trzech wpisów:

1. **→ nowy stan**, z warunkiem, jeśli jakiś jest,
2. **niedozwolone, bo …**,
3. **otwarte**, czyli jeszcze nie wiem i wracam do tego w kroku X.

**Kto** może wykonać akcję, wpisujesz w nagłówku kolumny, gdy zawsze robi to ta sama rola. Jeśli zależy to od sytuacji, wpisujesz to w komórce, np. „→ X, tylko prowadzący”. Ważne, żeby przy każdym przejściu dało się odczytać, kto je wykonuje.

**Przykład na innej domenie (biblioteka, zamówienie książki do odbioru):**

| Stan \ akcja | przygotuj (bibliotekarz) | odbierz (czytelnik) | zwróć (czytelnik) | anuluj (czytelnik) |
| --- | --- | --- | --- | --- |
| złożone | → gotowe do odbioru | niedozwolone: książki nie ma jeszcze na półce | niedozwolone: nic nie wypożyczono | → anulowane |
| gotowe do odbioru | niedozwolone: już przygotowane | → wypożyczone, jeśli konto nie jest zablokowane | niedozwolone: nic nie wypożyczono | → anulowane |
| wypożyczone | niedozwolone: książka jest u czytelnika | niedozwolone: już odebrane | → zwrócone | otwarte: czy pomyłkowe wypożyczenie da się cofnąć? (kierownik) |
| zwrócone (końcowy) | niedozwolone: zakończone | niedozwolone: zakończone | niedozwolone: już zwrócone | niedozwolone: zakończone |
| anulowane (końcowy) | niedozwolone: anulowane | niedozwolone: anulowane | niedozwolone: nic nie wypożyczono | niedozwolone: już anulowane |

- **To nie jest:** tabela w bazie danych (to etap 4).
- **To nie jest też:** ukryty przycisk. „Niedozwolone” obowiązuje także wtedy, gdy ktoś ominie UI.

### 5. Stan zapisany a fakt z czasu

**Stan zapisany** zmienia się tylko wtedy, gdy ktoś coś zrobi. **Fakt z czasu** wynika z daty i z „teraz” i liczysz go na bieżąco.

- **Nestumi:** wolny termin musi zaczynać się w przyszłości (słownik: Wolny termin). Nikt go nie oznacza jako „przeszły”. O 10:00 po prostu przestaje być wolny.
- **Biblioteka:** „przetrzymane” to wypożyczone plus miniony termin zwrotu. To fakt z czasu, bo wolno dalej to samo: zwrócić.
- **Kiedy czas jednak tworzy stan:** gdy sam moment musi coś zmienić, np. nieodebraną po 3 dniach książkę trzeba zwolnić dla kolejnej osoby. To zdarzenie czasowe zmienia stan na „wygasłe”.
- Pytanie z planu o „spotkanie się odbyło” rozstrzygasz sama w praktyce.

## Typowe błędy

1. **Ekran jako stan.** „Rezerwacja w podsumowaniu” nie jest stanem, bo przed złożeniem rezerwacja nie istnieje (R-003, R-023).
2. **Kilka flag zamiast jednego stanu.** Przy flagach `wypożyczone`, `zwrócone`, `anulowane` może wyjść „wypożyczone i anulowane naraz”. Jeden stan z listy na to nie pozwala. Na froncie to ten sam problem co `isLoading` i `isError` naraz.
3. **Puste komórki albo „niedozwolone” bez powodu.** Pustą komórkę ktoś później wypełni po swojemu. Bez powodu nie wiadomo, jaki komunikat pokazać.
4. **Fakt z czasu zapisany jako stan.** Jeśli „przetrzymane” przelicza się raz na dobę o północy, a termin minął o 9:00, to przez 15 godzin dane mówią nieprawdę.

## Pytania sprawdzające

1. Biblioteka: czytelnik przedłuża wypożyczenie o tydzień. To przejście czy zmiana danych w tym samym stanie? Po czym to poznajesz?
2. Dlaczego nieudana próba anulowania (po rozpoczęciu spotkania, R-043) nie zmienia stanu? Co by się popsuło, gdyby tworzyła stan „nieudane anulowanie”?
3. Tabela ma 4 stany i 3 akcje. Ile komórek trzeba wypełnić i jakie trzy rodzaje wpisów może mieć komórka?

## Skąd to wiem

Przeczytane: `temp/etap3-plan.md` (krok 4), `docs/roadmap.md` (etap 3), `docs/glossary.md` (Oferta, Rezerwacja, Wolny termin, Zajętość, Potwierdzenie, Anulowanie), `docs/decisions.md` (R-006, R-042, R-043, R-050). R-003, R-007, R-023, R-041 tylko z tabeli rozstrzygnięć w planie. Terminologia maszyn stanów z pamięci. Przykład biblioteki wymyślony.
