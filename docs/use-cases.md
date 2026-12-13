# Nestumi — przypadki użycia v1

Przypadek użycia opisuje, jak aktor osiąga cel i co się dzieje, gdy coś idzie inaczej (wg Alistaira Cockburna). Pojęcia jak w `docs/glossary.md`, decyzje w `docs/decisions.md`.

## Lista celów

| #   | Aktor                          | Cel                                       |
| --- | ------------------------------ | ----------------------------------------- |
| 1   | Anonimowy odwiedzający / osoba | znaleźć ofertę w katalogu                 |
| 2   | Anonimowy odwiedzający         | zarejestrować się                         |
| 3   | Osoba                          | zarezerwować wolny termin                 |
| 4   | Uczestnik / prowadzący         | anulować rezerwację                       |
| 5   | Osoba                          | przejrzeć swoje rezerwacje                |
| 6   | Osoba                          | założyć profil zawodowy                   |
| 7   | Prowadzący                     | utworzyć szkic oferty                     |
| 8   | Prowadzący                     | opublikować ofertę                        |
| 9   | Prowadzący                     | edytować ofertę                           |
| 10  | Prowadzący                     | wycofać ofertę                            |
| 11  | Prowadzący                     | ustawić grafik z przedziałami dostępności |
| 12  | Prowadzący                     | zmienić lub usunąć przedział dostępności  |
| 13  | Prowadzący                     | skopiować grafik na wybrane tygodnie      |

Nie są osobnymi celami: logowanie (krok wewnątrz innych celów), zmiana miejsca spotkania (R-009: anulowanie + zmiana grafiku).

Poza v1: zapoznać się z powiadomieniami (R-038), dodać lub zmienić link do spotkania online (R-039).

Pełne opisy mają UC-3, UC-4 i UC-11. Pozostałe cele dostają pełny opis przed implementacją; do tego czasu ich reguły są w `docs/decisions.md` (np. UC-1: R-013, R-073; UC-12: R-063, R-072).

## Pełne opisy

### UC-3: zarezerwować wolny termin

Aktor: Osoba

Cel: Zarezerwować wolny termin

Warunki wstępne: Oferta musi być opublikowana

Wynik: Osoba rezerwuje wolny termin; Prowadzącemu ten termin staje się zajęty; Prowadzący i Osoba widzą szczegóły rezerwacji; Inne osoby nie mogą zarezerwować tego terminu; Rezerwacja jest potwierdzona; Po rezerwacji Osoba staje się uczestnikiem; Znikają wszystkie wolne terminy Prowadzącego (także innych jego ofert), które nakładają się na czas spotkania razem z przerwą po nim

1. Osoba wybiera konkretną ofertę u konkretnego Prowadzącego.
2. Osoba wybiera wolny termin, który jej pasuje, oraz formę spotkania.
3. System pokazuje podsumowanie rezerwacji i pyta o chęć dokonania rezerwacji
4. Osoba składa rezerwację
5. System sprawdza, czy termin jest nadal wolny oraz czy Osoba nie ma wtedy innej rezerwacji i czy nie umawia się sama do siebie. Tworzy potwierdzoną rezerwację.
6. Osoba widzi potwierdzenie rezerwacji

Rozszerzenia:
2a. Oferta nie ma wolnych terminów
2a1. System informuje o braku wolnych terminów i niemożliwości dokonania rezerwacji wybranej oferty u konkretnego Prowadzącego i zachęca do sprawdzenia innym razem
2a2. Osoba widzi komunikat i przyjmuje do wiadomości
2a3. Przypadek kończy się bez rezerwacji

3a. Anonimowy odwiedzający nie jest zalogowany
3a1. System prosi o zalogowanie.
3a2. Anonimowy odwiedzający loguje się (albo zakłada konto).
3a3. Scenariusz wraca do kroku 3 z zachowanym wyborem

4a. Osoba rezygnuje z rezerwacji
4a1. System nic nie sprawdza i nie tworzy rezerwacji
4a2. Przypadek kończy się bez rezerwacji

4b. Osoba klika „Zarezerwuj” dwa razy albo internet się zrywa i przeglądarka wysyła żądanie ponownie
4b1. System traktuje to jako jedno żądanie. Świadome ponowne złożenie po powrocie do wyboru terminu to nowe złożenie — rozszerzenie 5b (R-053)
4b2. Osoba widzi potwierdzenie tej samej rezerwacji; scenariusz wraca do kroku 6

4c. Sesja wygasła, gdy podsumowanie było otwarte
4c1. System traktuje Osobę jak anonimowego odwiedzającego
4c2. Scenariusz przechodzi do rozszerzenia 3a

5a. Termin nie jest już dostępny
5a1. System pokazuje informację o tym, że termin nie jest już dostępny
5a2. Osoba widzi komunikat i przyjmuje do wiadomości
5a3. Scenariusz wraca do kroku 2

5b. Osoba ma w tym czasie inną rezerwację jako uczestnik lub prowadzący
5b1. System pokazuje informację o tym, że osoba ma w tym czasie inną rezerwację
5b2. Osoba widzi komunikat i przyjmuje do wiadomości
5b3. Scenariusz wraca do kroku 2

5c. Osoba próbuje się umówić na własne zajęcia (R-025; sprawdzane dopiero tutaj, R-052)
5c1. System pokazuje informację o tym, że takiej akcji nie można wykonać
5c2. Osoba widzi komunikat i przyjmuje do wiadomości
5c3. Scenariusz wraca do kroku 1

5d. Warunki oferty widoczne w podsumowaniu zmieniły się przed złożeniem rezerwacji (R-047)
5d1. System pokazuje informację o tym, że warunki oferty się zmieniły
5d2. Osoba widzi komunikat i przyjmuje do wiadomości
5d3. Scenariusz wraca do kroku 2

5e. Forma wybrana w podsumowaniu nie jest już możliwa w tym terminie, a ten sam czas jest nadal wolnym terminem w innej formie (R-049)
5e1. System pokazuje informację o tym, że wybrana forma nie jest już możliwa w tym terminie
5e2. Osoba widzi komunikat i przyjmuje do wiadomości
5e3. Scenariusz wraca do kroku 2

5f. Prowadzący wycofał ofertę przed złożeniem rezerwacji (R-051)
5f1. System pokazuje informację o tym, że oferta została wycofana
5f2. Osoba widzi komunikat i przyjmuje do wiadomości
5f3. Osoba wraca do katalogu z filtrami, których używała, albo do całego katalogu; przypadek kończy się bez rezerwacji

Gdy naraz zachodzi kilka powodów odmowy z kroku 5, Osoba widzi jedną informację w kolejności z R-054.

6a. Osoba nie widzi potwierdzenia (np. zerwało się połączenie)
6a1. Osoba otwiera listę swoich rezerwacji i widzi nową rezerwację.
6a2. Przypadek kończy się sukcesem.

### UC-4: anulować rezerwację
Aktor: Osoba
Cel: Anulować rezerwację
Warunki wstępne: Osoba jest uczestnikiem albo prowadzącym tej rezerwacji; Spotkanie jeszcze się nie zaczęło; Rezerwacja musi być aktywna
Wynik: Rezerwacja jest anulowana i zostaje w historii, a obie strony nadal widzą jej szczegóły (R-058); czas spotkania z przerwą przestaje być zajęty dla obu osób, niezależnie od tego, kto anulował; druga strona widzi anulowanie na swojej liście razem z tym, kto anulował (R-060)

```mermaid
flowchart TD
  A["Osoba wybiera konkretną rezerwację do anulowania"]
  N2(["System pokazuje szczegóły rezerwacji (data, godzina, oferta, druga osoba) i pyta o zatwierdzenie anulowania (R-042)"])
  N3["Osoba zatwierdza anulowanie rezerwacji"]
  N4(["System anuluje rezerwację, czas spotkania z przerwą przestaje być zajęty dla obydwu stron. System pokazuje potwierdzenie"])
  N5["Osoba przyjmuje do wiadomości informację"]
  N6{{"Przypadek kończy się sukcesem"}}
  N7["Osoba otwiera listę swoich rezerwacji (UC-5)"]
  N8["Osoba nie zatwierdza anulowania rezerwacji"]
  N9(["System nie anuluje rezerwacji"])
  N10{{"Przypadek kończy się brakiem sukcesu"}}
  n1(["System informuje, że rezerwacja została już anulowana"])
  n3(["System nie anuluje rezerwacji i informuje, że spotkanie już się zaczęło"])

  A --> N2
  N2 --> N3
  N3 -->|rezerwacja nadal aktywna| N4
  N5 --> N6
  N7 --> A
  N4 --> N5
  N2 -->|Osoba rezygnuje| N8
  N8 --> N9
  N9 --> N10
  N3 -->|rezerwacja już anulowana| n1
  n1 --> N6
  n3 --> N10
  N3 -->|"w międzyczasie zaczęło się spotkanie"| n3
```

### UC-11: ustawić grafik z przedziałami dostępności
Aktor: Prowadzący
Cel: ustawić grafik z przedziałami dostępności
Warunki wstępne: Prowadzący ma co najmniej jeden profil zawodowy
Wynik: Nowe przedziały dostępności (z miejscem i formami) są zapisane w grafiku profilu — wszystkie albo żaden (R-044); Prowadzący widzi je w grafiku profilu; odwiedzający i osoby widzą wynikające z nich wolne terminy w opublikowanych ofertach tego profilu

```mermaid
flowchart TD
  n1["Prowadzący wybiera profil, dla którego chce ustalić grafik"]
  n2(["System pokazuje grafik dla wybranego profilu"])
  n3["Prowadzący dodaje przedziały dostępności: chwilę rozpoczęcia i chwilę zakończenia (data i godzina; przedział może przechodzić przez północ, R-018), miejsce i formy"]
  n4(["System sprawdza, czy profil należy do prowadzącego (R-048), czy nowe przedziały nie nakładają się z innymi przedziałami prowadzącego (R-012), czy każdy kończy się po swoim początku, czy żaden nie leży w całości w przeszłości (R-045), czy każdy ma co najmniej jedną formę i czy ma miejsce, gdy wśród form jest stacjonarna; zapisuje wszystkie (R-044) i pokazuje potwierdzenie"])
  n5["Prowadzący zapisuje zmiany w grafiku"]
  n7["Prowadzący przyjmuje do wiadomości informację"]
  n8{{"Przypadek zakończony sukcesem"}}
  n9["Prowadzący nie zapisuje grafiku"]
  n10(["System nie zapisuje zmian"])
  n11{{"Przypadek zakończony brakiem sukcesu"}}
  n12(["System nie zapisuje żadnego przedziału (R-044), zachowuje wpisane i pokazuje, który przedział jest niepoprawny i dlaczego"])
  n13["Prowadzący poprawia dodane przedziały"]
  n14(["System nie zapisuje żadnego przedziału i informuje, że grafik profilu ustawia tylko jego właściciel (R-048)"])

  n1 --> n2
  n2 --> n3
  n3 --> n5
  n5 --> n4
  n7 --> n8
  n4 -->|"zmiany są poprawne"| n7
  n3 -->|"Prowadzący rezygnuje"| n9
  n9 --> n10
  n10 --> n11
  n4 -->|"przedział nakłada się z innym przedziałem prowadzącego, nie kończy się po swoim początku (także koniec = początek), leży w całości w przeszłości, nie ma żadnej formy albo ma formę stacjonarną bez miejsca"| n12
  n12 --> n13
  n13 --> n5
  n4 -->|"profil nie należy do prowadzącego"| n14
  n14 --> n11
```
