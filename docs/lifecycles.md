# Cykle życia obiektów

Ten plik opisuje, w jakich stanach mogą być rezerwacja i oferta oraz jak przechodzą z jednego stanu w drugi. Na grafie są tylko przejścia, które wolno wykonać, opisane jako `akcja — kto [warunek]`. Tabela pod grafem odpowiada na każdą parę stanu i akcji: podaje nowy stan, zakaz z powodem albo zaznacza, że sprawa jest otwarta. Akcje, które nie zmieniają stanu, na przykład edycja, są tylko w tabeli.

Pojęcia wyjaśnia `docs/glossary.md`, a decyzje `docs/decisions.md`.

## Rezerwacja

Rezerwacja ma dwa stany: aktywną i anulowaną. Nie ma rezerwacji niepotwierdzonej (R-064) ani stanów zależnych od czasu. To, czy spotkanie trwa albo już się odbyło, system liczy z dat (R-065).

```mermaid
stateDiagram-v2
  [*] --> Aktywna : złożenie — uczestnik, potwierdzenie — Nestumi [w chwili złożenia termin jest nadal wolny]
  Aktywna --> Anulowana : anulowanie — prowadzący lub uczestnik [przed rozpoczęciem spotkania]
```

Anulowana rezerwacja zostaje w historii i nie przechodzi już do żadnego innego stanu (R-042).

| Stan \ akcja | złożenie (uczestnik) + potwierdzenie (Nestumi) | anulowanie (prowadzący lub uczestnik) |
| --- | --- | --- |
| Aktywna | → aktywna (bez zmian) — złożenie tworzy nową, osobną rezerwację; ta zostaje bez zmian. Nowa nie powstanie, jeśli koliduje z tą (R-053). | → anulowana [przed rozpoczęciem spotkania] (R-043) |
| Anulowana (końcowy) | niedozwolone, bo nie da się przywrócić anulowanej rezerwacji (R-042) | → anulowana (bez zmian) — rezerwacja jest już anulowana; UC-4 kończy się sukcesem |

W v1 z istniejącą rezerwacją można zrobić tylko jedno: anulować ją. Gdy prowadzący zmienia miejsce, anuluje rezerwację, a uczestnik rezerwuje ponownie (R-009). Edycja oferty nie zmienia rezerwacji (R-007), przełożenie spotkania jest poza v1 (project-brief), a rezerwacje anuluje się pojedynczo (R-059).

## Oferta

Oferta jest szkicem, opublikowaną albo wycofaną, a wycofaną można opublikować ponownie (R-066). Usunąć można tylko szkic (R-067).

```mermaid
stateDiagram-v2
  [*] --> Szkic : utworzenie — prowadzący [przypisana do profilu]
  Szkic --> Opublikowana : opublikowanie — prowadzący [wypełnione wymagane dane]
  Szkic --> [*] : usunięcie — prowadzący
  Opublikowana --> Wycofana : wycofanie — prowadzący
  Wycofana --> Opublikowana : opublikowanie — prowadzący [wypełnione wymagane dane]
```

Usunięty szkic przestaje istnieć i nic po nim nie zostaje. Oferta nie ma stanu końcowego, bo z każdego stanu da się przejść dalej.

| Stan \ akcja | opublikowanie (prowadzący) | wycofanie (prowadzący) | usunięcie (prowadzący) | edycja (prowadzący) |
| --- | --- | --- | --- | --- |
| Szkic | → opublikowana [wypełnione wymagane dane] | niedozwolone, bo szkicu nie ma w katalogu, więc nie ma czego wycofać (R-006) | → koniec życia (oferta przestaje istnieć) | → szkic (bez zmian) |
| Opublikowana | niedozwolone, bo oferta jest już opublikowana | → wycofana | niedozwolone, bo istniejące rezerwacje straciłyby punkt odniesienia w historii (R-006); zamiast tego można ofertę wycofać (R-050) | → opublikowana (bez zmian) — istniejące rezerwacje zachowują dawne warunki, nowe dostają nowe (R-007) |
| Wycofana | → opublikowana [wypełnione wymagane dane] | niedozwolone, bo oferta jest już wycofana | niedozwolone, bo mogą do niej prowadzić istniejące rezerwacje — straciłyby punkt odniesienia w historii (R-006, R-050) | → wycofana (bez zmian) — można poprawić dane przed ponowną publikacją; istniejące rezerwacje bez zmian (R-007) |

## Przedział dostępności

Przedział dostępności nie ma stanów (R-068). Istnieje od dodania (UC-11) do usunięcia, a to, czy wolno go zmienić, skopiować albo usunąć, nie zależy od jego sytuacji (R-049, R-059, R-063). To, czy przedział jest przyszły, trwający czy miniony, wynika z dat, a to, czy jest zajęty, z rezerwacji.

## Otwarte (krok 5)

- Które dane oferty są wymagane do publikacji? Od tego zależy warunek przejścia ze szkicu i z wycofanej do opublikowanej.
- Czy wolno zmieniać albo usuwać przedział dostępności, który już minął albo właśnie trwa? R-045 mówi tylko o dodawaniu. Jeśli nie wolno, wystarczy warunek czasowy na czynności, bez nowego stanu.

## Tablica

Grafy i tabele powstały na tablicy w FigJamie: [Nestumi — cykle życia (etap 3, krok 4)](https://www.figma.com/board/VNYO13p0i2DKWXxfX22uXN/Nestumi?node-id=97-518).
