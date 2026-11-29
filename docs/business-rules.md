# Reguły biznesowe

Każda reguła ma rodzaj (niezmiennik / warunek operacji / polityka) i przykłady w formacie `stan → próba → wynik`:

- **Zgodny:** reguła jest spełniona w chwili próby.
- **Naruszenie:** próba łamie regułę; wynik mówi, co robi system.
- **Brak naruszenia:** nie ma ścieżki biznesowej, która łamie regułę (z wyjaśnieniem).
- **→ Reguły wspólne:** reguła opisana raz w sekcji [Reguły wspólne](#reguły-wspólne); „Tu” mówi, czego dotyczy w tym UC.

## UC-3: zarezerwować wolny termin

### Rezerwację można złożyć tylko na opublikowaną ofertę

Rodzaj: warunek operacji

- **Zgodny:** Anna ma opublikowaną ofertę „Joga indywidualna, 60 min”. → Ola składa rezerwację na wolny termin wt 12:00. → Rezerwacja powstaje i jest potwierdzona.
- **Zgodny:** Anna publikuje ofertę jogi o 9:00. → O 9:05 Ola składa rezerwację na wolny termin śr 10:00. → Rezerwacja powstaje i jest potwierdzona. Wystarczy, że oferta jest opublikowana w chwili złożenia; nie ma znaczenia, od jak dawna.
- **Naruszenie:** Anna ma opublikowaną ofertę jogi. Ola czyta podsumowanie wt 12:00 (wolny termin nie jest blokowany, R-003). → W tym czasie Anna wycofuje ofertę. Ola składa rezerwację. → Rezerwacja nie powstaje (R-023). Ola widzi informację, że oferta została wycofana, i wraca do katalogu z filtrami, których używała (R-051, UC-3 5f).

### Osoba nie może złożyć rezerwacji na własną ofertę

Rodzaj: warunek operacji

- **Zgodny:** Anna ma opublikowaną ofertę „Joga indywidualna, 60 min”. → Ola składa rezerwację na wolny termin wt 12:00. → Rezerwacja powstaje i jest potwierdzona.
- **Zgodny:** Anna ma opublikowaną ofertę „Joga indywidualna, 60 min”. → Anna składa rezerwację u Marka na terapię schematów, na wolny termin wt 12:00. → Rezerwacja powstaje i jest potwierdzona.
- **Naruszenie:** Anna ma opublikowaną ofertę „Joga indywidualna, 60 min”. → Anna składa rezerwację na wolny termin wt 12:00 w tej ofercie. → Rezerwacja nie powstaje. Anna widzi informację, że nie może złożyć rezerwacji u samej siebie.
- **Naruszenie:** Anna ma dwa profile: „Joga” z ofertą „Joga indywidualna, 60 min” i „Psychiatria” z ofertą „Konsultacja psychiatryczna, 50 min” (założenie: nazwa i czas oferty). → Anna składa rezerwację na wolny termin wt 12:00 w „Konsultacji psychiatrycznej” ze swojego drugiego profilu. → Rezerwacja nie powstaje, bo każda oferta Anny jest jej własna, niezależnie od profilu (R-025). Anna widzi informację, że nie może złożyć rezerwacji u samej siebie.

### Aktywna rezerwacja tworzy zajętość prowadzącego na czas zajętości: czas trwania oferty i przerwę po spotkaniu

Rodzaj: niezmiennik

- **Zgodny:** Anna ma opublikowaną ofertę „Joga indywidualna, 60 min” z 15 min przerwy. → Ola składa rezerwację na wolny termin wt 12:00. → Rezerwacja powstaje i jest potwierdzona. Anna jest zajęta 12:00–13:15, więc ten czas znika z jej wolnych terminów.
- **Zgodny:** Anna ma opublikowaną ofertę „Joga indywidualna, 60 min” z przerwą 0 min. → Ola składa rezerwację na wolny termin wt 12:00. → Rezerwacja powstaje i jest potwierdzona. Anna jest zajęta 12:00–13:00, więc ten czas znika z jej wolnych terminów.
- **Zgodny:** Anna ma opublikowaną ofertę „Joga indywidualna, 60 min” z 15 min przerwy. Ola ma u niej rezerwację wt 12:00. → Ola chce mieć łącznie 2 h jogi i szuka wolnego terminu na wt 13:00. → Wt 13:00 nie jest wolnym terminem, bo przez przerwę Anna jest zajęta do 13:15. Najbliższy wolny termin tego dnia to 13:15.
- **Zgodny:** Anna ma opublikowaną ofertę „Joga indywidualna, 60 min” z 15 min przerwy i krokiem rozpoczęć 15 min. Ola ma u niej rezerwację wt 12:00, więc Anna jest zajęta 12:00–13:15. → Anna edytuje ofertę i zmienia przerwę na 0 min. → Rezerwacja Oli zachowuje przerwę 15 min (R-007), więc Anna nadal jest zajęta do 13:15. Wt 13:00 nie jest wolnym terminem tej jogi; najbliższy to 13:15.
- **Zgodny:** Anna ma opublikowaną ofertę „Joga indywidualna, 60 min” z 15 min przerwy i krokiem rozpoczęć 15 min. We wtorek ma przedział dostępności 8:00–13:00. → Ola składa rezerwację na wolny termin wt 12:00. → Rezerwacja powstaje i jest potwierdzona. Spotkanie mieści się w przedziale, a przerwa wychodzi poza jego koniec (R-021). Anna jest zajęta 12:00–13:15. W tym przedziale nie ma już wolnych terminów po 12:00.
- **Naruszenie:** Anna ma opublikowaną ofertę „Joga indywidualna, 60 min” z 15 min przerwy i krokiem rozpoczęć 15 min. → Ola czyta podsumowanie wt 12:00. W tym czasie Tomek składa rezerwację na wt 11:00 w tej ofercie. Potem Ola składa rezerwację na wt 12:00. → Rezerwacja Oli nie powstaje, bo Anna jest zajęta 11:00–12:15. Ola widzi informację, że termin nie jest już dostępny.

### Aktywna rezerwacja tworzy zajętość uczestnika na sam czas trwania oferty

Rodzaj: niezmiennik

- **Zgodny:** Anna ma opublikowaną ofertę „Joga indywidualna, 60 min” z 15 min przerwy. → Ola składa rezerwację na wolny termin wt 12:00. → Rezerwacja powstaje i jest potwierdzona. Ola jest zajęta 12:00–13:00.
- **Zgodny:** Anna ma opublikowaną ofertę „Joga indywidualna, 60 min” z 15 min przerwy, a Marek „Medytacja indywidualna, 60 min” z 15 min przerwy. Ola ma rezerwację jogi u Anny wt 12:00–13:00. → Ola składa rezerwację na wolny termin medytacji u Marka wt 13:00. → Rezerwacja powstaje i jest potwierdzona. Zajętość Oli z jogi kończy się o 13:00, bo przerwa należy do Anny (R-036), a styk o 13:00 nie jest kolizją (R-035). Ola jest zajęta 12:00–14:00.
- **Zgodny:** Ola ma rezerwację jogi u Anny wt 10:00–11:00. Anna ją anuluje. → Ola składa rezerwację na masaż u Marka na wt 10:00. → Rezerwacja powstaje i jest potwierdzona.
- **Naruszenie:** Anna ma opublikowaną ofertę „Joga indywidualna, 60 min” z 15 min przerwy, a Marek „Medytacja indywidualna, 60 min” z 15 min przerwy. Ola ma rezerwację jogi u Anny wt 12:00–13:00. → Ola składa rezerwację na wolny termin medytacji u Marka wt 12:00. → Rezerwacja nie powstaje. Ola widzi informację, że ma wtedy inną rezerwację.

### Osoba może złożyć rezerwację tylko na wolny termin prowadzącego

Rodzaj: warunek operacji

- **Zgodny:** Anna ma opublikowaną ofertę „Joga indywidualna, 60 min” i przedział dostępności wt 10:00–15:00. → Ola składa rezerwację na wolny termin wt 12:00. → Rezerwacja powstaje i jest potwierdzona.
- **Zgodny:** Anna ma opublikowaną ofertę „Joga indywidualna, 50 min” z 10 min przerwy i przedział dostępności wt 10:00–15:00. → Ola składa rezerwację na wolny termin wt 14:00. → Rezerwacja powstaje i jest potwierdzona. Ola jest zajęta 14:00–14:50, a Anna 14:00–15:00.
- **Naruszenie:** Anna ma opublikowaną ofertę „Joga indywidualna, 60 min”. → Ola czyta podsumowanie wolnego terminu wt 12:00. W tym czasie Marek składa rezerwację na wt 12:00. Potem Ola składa rezerwację na wt 12:00. → Rezerwacja Marka powstaje i jest potwierdzona. Rezerwacja Oli nie powstaje. Ola widzi informację, że termin nie jest już dostępny.
- **Naruszenie:** Anna ma opublikowaną ofertę „Joga indywidualna, 60 min” i przedział dostępności wt 10:00–15:00. → Ola czyta podsumowanie wolnego terminu wt 12:00. W tym czasie Anna zmienia przedział na wt 14:00–20:00. Potem Ola składa rezerwację na wt 12:00. → Rezerwacja nie powstaje. Ola widzi informację, że termin nie jest już dostępny.

### Osoba nie może złożyć rezerwacji, która koliduje z jej zajętością

Rodzaj: warunek operacji

- **Zgodny:** Ola ma rezerwację jogi u Anny wt 12:00–13:00. → Ola składa rezerwację na wolny termin masażu u Marka wt 13:00. → Rezerwacja powstaje i jest potwierdzona, bo styk o 13:00 nie jest kolizją (R-035).
- **Naruszenie:** Anna prowadzi konsultację wt 10:30–11:30, a Kasia jest jej uczestniczką. → Anna składa rezerwację na wolny termin masażu u Marka wt 10:00–11:00. → Rezerwacja nie powstaje, bo masaż koliduje z konsultacją, którą Anna prowadzi (R-036). Anna widzi informację, że ma wtedy inną rezerwację (R-037).
- **Naruszenie:** Anna prowadzi terapię wt 12:00–12:50 z 10 min przerwy, więc jest zajęta do 13:00. → Anna składa rezerwację na wolny termin masażu u Marka wt 12:50. → Rezerwacja nie powstaje, bo zajętość Anny jako prowadzącej obejmuje przerwę po spotkaniu. Anna widzi informację, że ma wtedy inną rezerwację (R-037).
- **Zgodny:** Anna ma w profilu „Joga” przedział dostępności wt 10:00–15:00 i nie ma wtedy rezerwacji. → Anna składa rezerwację na wolny termin masażu u Marka wt 12:00. → Rezerwacja powstaje i jest potwierdzona, bo przedział nie tworzy zajętości (R-036). Czas masażu przestaje dawać wolne terminy jogi u Anny.

### → Reguły wspólne: szczegóły rezerwacji widzą tylko jej prowadzący i uczestnik

Tu: rezerwacja po złożeniu

- **Zgodny:** Anna ma opublikowaną ofertę „Joga indywidualna, 60 min”. → Ola składa rezerwację na wolny termin wt 12:00. → Rezerwacja powstaje i jest potwierdzona. Ola widzi szczegóły rezerwacji poza przerwą po spotkaniu Anny.
- **Zgodny:** Anna ma opublikowaną ofertę „Joga indywidualna, 60 min”. → Ola składa rezerwację na wolny termin wt 12:00. → Rezerwacja powstaje i jest potwierdzona. Anna widzi wszystkie szczegóły rezerwacji.
- **Naruszenie:** Anna ma opublikowaną ofertę „Joga indywidualna, 60 min”. Ola ma u Anny rezerwację wt 12:00. → Marek, który nie jest stroną tej rezerwacji, otwiera ofertę jogi Anny i chce złożyć rezerwację na wt 12:00. → Marek nie widzi wt 12:00 wśród wolnych terminów. Nestumi nie pokazuje, że ten czas jest zarezerwowany, przez kogo, ani żadnych szczegółów rezerwacji Oli (R-036, R-037).

### → Reguły wspólne: czynności wykonuje zalogowana osoba

Tu: złożenie rezerwacji

- **Zgodny:** Anna ma opublikowaną ofertę „Joga indywidualna, 60 min”. → Ola (zalogowana) składa rezerwację na wolny termin wt 12:00. → Rezerwacja powstaje i jest potwierdzona.
- **Zgodny:** Anna ma opublikowaną ofertę „Joga indywidualna, 60 min”. → Anonimowy odwiedzający wybiera wolny termin wt 12:00. Przy podsumowaniu Nestumi prosi o zalogowanie, a on loguje się jako Ola. Ola wraca do podsumowania z zachowanym wyborem (UC-3 3a) i składa rezerwację. → Rezerwacja powstaje i jest potwierdzona.
- **Naruszenie:** Anna ma opublikowaną ofertę „Joga indywidualna, 60 min”. → Ola (zalogowana) wybiera wolny termin wt 12:00 i czyta podsumowanie. Odchodzi od komputera, a jej sesja wygasa. Wraca i składa rezerwację. → Rezerwacja nie powstaje. Nestumi traktuje Olę jak anonimowego odwiedzającego i prosi o zalogowanie. Po zalogowaniu Ola wraca do podsumowania z zachowanym wyborem (UC-3 4c, 3a).

### Nestumi potwierdza rezerwację automatycznie w chwili złożenia, jeśli wybrany czas jest nadal wolnym terminem, bez ręcznej akceptacji prowadzącego

Rodzaj: polityka

- **Zgodny:** Anna ma opublikowaną ofertę „Joga indywidualna, 60 min”. → Ola składa rezerwację na wolny termin wt 12:00. → Rezerwacja powstaje i jest potwierdzona automatycznie przez Nestumi.
- **Zgodny:** Anna ma opublikowaną ofertę „Joga indywidualna, 60 min” i od tygodnia się nie loguje. → Ola składa rezerwację na wolny termin wt 12:00. → Rezerwacja powstaje i jest potwierdzona automatycznie przez Nestumi, bez udziału Anny.
- **Naruszenie:** Anna ma opublikowaną ofertę „Joga indywidualna, 60 min”. Ola czyta podsumowanie wt 12:00, a w tym czasie Tomek składa rezerwację na wt 12:00. → Ola składa rezerwację na wt 12:00, które nie jest już wolnym terminem. → Rezerwacja nie powstaje i nie czeka na decyzję Anny; nie ma stanu „oczekuje na akceptację” (R-023). Ola widzi informację, że termin nie jest już dostępny (R-037).

### Zajętość prowadzącego obejmuje wszystkie jego oferty i profile

Rodzaj: niezmiennik

- **Zgodny:** Anna ma opublikowane oferty „Joga indywidualna, 60 min” z 15 min przerwy w profilu dobrostanu i „Psychoterapia terapia schematów, 60 min” w profilu psychologii (założenie: 15 min przerwy w jodze). We wtorek profil dobrostanu ma przedział dostępności 10:00–13:00, a profil psychologii 13:00–18:00. → Ola składa rezerwację na wolny termin jogi wt 12:00. → Rezerwacja powstaje i jest potwierdzona. Przerwa po jodze zajmuje Annę do 13:15, także w profilu psychologii (R-021). Marek, który chce złożyć rezerwację na terapię we wtorek, nie widzi wolnego terminu 13:00.
- **Zgodny:** Anna ma opublikowane oferty „Joga indywidualna, 60 min” i „Medytacja indywidualna, 60 min” w tym samym profilu. → Ola składa rezerwację na wolny termin jogi wt 12:00. → Rezerwacja powstaje i jest potwierdzona. Marek, który chce złożyć rezerwację na medytację we wtorek, nie widzi wolnych terminów między 12:00 a 13:00.
- **Naruszenie:** Anna ma opublikowane oferty „Joga indywidualna, 60 min” w profilu dobrostanu i „Psychoterapia terapia schematów, 60 min” z 15 min przerwy w profilu psychologii (założenie: 15 min przerwy w terapii). We wtorek profil psychologii ma przedział dostępności 8:00–12:00, a profil dobrostanu 12:00–16:00. → Ola czyta podsumowanie wolnego terminu jogi wt 12:00. W tym czasie Marek składa rezerwację na terapię wt 11:00. Potem Ola składa swoją rezerwację. → Rezerwacja Marka powstaje. Rezerwacja Oli nie powstaje, bo przerwa po terapii zajmuje Annę do 12:15 (R-021). Ola widzi informację, że termin nie jest już dostępny.

### Przy rezerwacji osoba wybiera formę spotkania, którą mają i oferta, i przedział dostępności

Rodzaj: warunek operacji (wybór biznesowy zapadł w R-011)

- **Zgodny:** Anna ma opublikowaną ofertę „Terapia indywidualna, 60 min”, online lub stacjonarnie. Jej przedział dostępności we wtorek ma obie formy. → Ola składa rezerwację na wolny termin wt 12:00 w formie online. → Rezerwacja powstaje i jest potwierdzona jako spotkanie online.
- **Zgodny:** Anna ma opublikowaną ofertę „Terapia indywidualna, 60 min”, online lub stacjonarnie. Jej przedział dostępności we wtorek ma obie formy. → Ola składa rezerwację na wolny termin wt 12:00 w formie stacjonarnej. → Rezerwacja powstaje i jest potwierdzona jako spotkanie stacjonarne.
- **Naruszenie:** Anna ma opublikowaną ofertę „Terapia indywidualna, 60 min”, online lub stacjonarnie. Przedział dostępności wt 10:00–15:00 ma obie formy. → Ola wybiera wolny termin wt 12:00 online i czyta podsumowanie. W tym czasie Anna zmienia formy tego przedziału na tylko stacjonarnie. Ola składa rezerwację. → Rezerwacja nie powstaje, bo online nie jest już formą przedziału (R-011). Ola widzi informację, że wybrana forma nie jest już możliwa w tym terminie, i wraca do wyboru terminu, gdzie wt 12:00 jest tylko stacjonarnie (R-049, UC-3 5e).

### → Reguły wspólne: edycja oferty nie zmienia istniejących rezerwacji

Tu: rezerwacja złożona przed edycją

- **Zgodny:** Anna ma opublikowaną ofertę „Joga indywidualna, 60 min”, 150 zł. Ola ma w niej rezerwację wt 12:00. → Anna zmienia cenę oferty na 180 zł. → Rezerwacja Oli zostaje z ceną 150 zł (R-007). Rezerwacje złożone po zmianie mają cenę 180 zł.
- **Zgodny:** Anna ma opublikowaną ofertę „Joga indywidualna, 60 min”, stacjonarnie lub online. Ola ma w niej rezerwację online wt 12:00. → Anna usuwa z oferty formę online. → Rezerwacja Oli zostaje online (R-007). Nowych rezerwacji online na tę ofertę nie da się złożyć.
- **Brak naruszenia:** edycja oferty nigdy nie zmienia istniejącej rezerwacji. Zmiana rezerwacji byłaby osobną czynnością (R-007).

### Wolny termin nie jest blokowany, dopóki osoba nie złoży rezerwacji

Rodzaj: polityka

- **Zgodny:** Anna ma opublikowaną ofertę „Joga indywidualna, 60 min”. → Ola czyta podsumowanie wolnego terminu wt 12:00. W tym czasie Tomek otwiera ofertę jogi Anny. → Tomek widzi wt 12:00 wśród wolnych terminów i może złożyć na niego rezerwację (R-003).
- **Zgodny:** Anna ma opublikowaną ofertę „Joga indywidualna, 60 min”. → Anonimowy odwiedzający wybiera wolny termin wt 12:00 i loguje się jako Ola. W tym czasie Tomek składa rezerwację na wt 12:00. Ola wraca do podsumowania z zachowanym wyborem i składa rezerwację. → Rezerwacja Tomka powstaje. Rezerwacja Oli nie powstaje, bo zachowanie wyboru nie wstrzymuje terminu (R-005). Ola widzi informację, że termin nie jest już dostępny (R-037).
- **Brak naruszenia:** Nestumi niczego nie blokuje przed złożeniem rezerwacji, więc nie ma chwili, w której wolny termin jest zablokowany (R-003).

### Jedno złożenie rezerwacji tworzy co najwyżej jedną rezerwację, a powtórzone złożenie daje odpowiedź o tej samej rezerwacji

Rodzaj: warunek operacji

- **Zgodny:** Anna ma opublikowaną ofertę „Joga indywidualna, 60 min”. → Ola składa rezerwację na wolny termin wt 12:00 jeden raz. → Powstaje jedna rezerwacja i jest potwierdzona. Ola widzi potwierdzenie tej rezerwacji.
- **Naruszenie:** Anna ma opublikowaną ofertę „Joga indywidualna, 60 min”. → Ola składa rezerwację na wolny termin wt 12:00. Przez problem z internetem złożenie dociera do Nestumi dwa razy. → Powstaje jedna rezerwacja i jest potwierdzona. Drugie złożenie nie tworzy drugiej rezerwacji, a Ola dostaje odpowiedź o tej samej rezerwacji (UC-3 4b). Na liście swoich rezerwacji Ola widzi tylko jedną.
- **Zgodny:** Ola ma potwierdzoną rezerwację jogi u Anny wt 12:00. → Ola wraca do wyboru terminu i świadomie składa rezerwację na wt 12:00 jeszcze raz. → To nowe złożenie, więc druga rezerwacja nie powstaje. Ola widzi informację, że ma wtedy inną rezerwację (R-053, UC-3 5b).

### Rezerwacja istnieje od chwili, gdy Nestumi ją utworzy, i jest widoczna na liście rezerwacji uczestnika, nawet jeśli nie zobaczył potwierdzenia

Rodzaj: niezmiennik

- **Zgodny:** Anna ma opublikowaną ofertę „Joga indywidualna, 60 min”. → Ola składa rezerwację na wolny termin wt 12:00. Przez problem z internetem nie widzi potwierdzenia. → Rezerwacja powstaje i jest potwierdzona. Ola otwiera listę swoich rezerwacji i widzi tę rezerwację.
- **Zgodny:** Anna ma opublikowaną ofertę „Joga indywidualna, 60 min”. → Ola składa rezerwację na wolny termin wt 12:00 i zamyka kartę, zanim zobaczy potwierdzenie. → Rezerwacja powstaje i jest potwierdzona. Anna widzi ją na liście swoich rezerwacji, a Ola na swojej po ponownym otwarciu.
- **Brak naruszenia:** rezerwacja istnieje od chwili utworzenia, niezależnie od tego, czy ktoś zobaczył potwierdzenie (UC-3 6a).

### Rezerwacja powstaje tylko wtedy, gdy warunki oferty widoczne dla uczestnika w podsumowaniu nie zmieniły się do chwili złożenia rezerwacji

Rodzaj: warunek operacji

- **Zgodny:** Anna ma opublikowaną ofertę „Joga indywidualna, 60 min” z 15 min przerwy. → Ola wybiera wolny termin wt 12:00 i czyta podsumowanie (60 min). W tym czasie Anna zmienia przerwę w ofercie na 30 min. Ola składa rezerwację. → Rezerwacja powstaje i jest potwierdzona, bo Ola nie widzi przerwy (R-047). Rezerwacja zapisuje przerwę z chwili złożenia (R-007), więc Anna jest zajęta 12:00–13:30. Ola widzi tę rezerwację na liście swoich rezerwacji.
- **Naruszenie:** Anna ma opublikowaną ofertę „Joga indywidualna, 60 min” z 15 min przerwy. → Ola wybiera wolny termin wt 12:00 i czyta podsumowanie (60 min). W tym czasie Anna zmienia czas trwania oferty na 90 min. Ola składa rezerwację. → Rezerwacja nie powstaje, bo zmieniły się warunki widoczne w podsumowaniu (R-047). Ola widzi informację, że warunki oferty się zmieniły, i wraca do wyboru terminu.
- **Zgodny:** Anna ma opublikowaną ofertę „Joga indywidualna, 60 min” z krokiem rozpoczęć 60 min i przedział dostępności wt 10:00–15:00. → Ola czyta podsumowanie wt 12:00. W tym czasie Anna zmienia krok na 30 min. Ola składa rezerwację. → Rezerwacja powstaje i jest potwierdzona: krok jest niewidoczny dla Oli (R-047), a wt 12:00 nadal jest kandydatem (R-020).

## UC-4: anulować rezerwację

### Rezerwację anuluje tylko jej uczestnik albo prowadzący

Rodzaj: warunek operacji

- **Zgodny:** Anna jest prowadzącą rezerwacji, a Ola jej uczestniczką. → Anna anuluje rezerwację. → Rezerwacja jest anulowana.
- **Zgodny:** Anna jest prowadzącą rezerwacji, a Ola jej uczestniczką. → Ola anuluje rezerwację. → Rezerwacja jest anulowana.
- **Naruszenie:** Ola ma rezerwację jogi u Anny wt 9:00. Tomek nie jest stroną tej rezerwacji. → Tomek próbuje anulować tę rezerwację, np. z linku od Oli. → Rezerwacja nie jest anulowana. Tomek nie widzi też jej szczegółów (reguła wspólna o szczegółach). (założenie: droga przez link i to, co Tomek widzi)

### Rezerwację można anulować tylko przed rozpoczęciem spotkania

Rodzaj: warunek operacji

- **Zgodny:** Anna jest prowadzącą rezerwacji na wt 9:00, a Ola jej uczestniczką. → Anna anuluje rezerwację wt o 7:00. → Rezerwacja jest anulowana.
- **Zgodny:** Anna jest prowadzącą rezerwacji na wt 9:00, a Ola jej uczestniczką. → Ola anuluje rezerwację wt o 8:59. → Rezerwacja jest anulowana.
- **Naruszenie:** Anna jest prowadzącą rezerwacji na wt 9:00, a Ola jej uczestniczką. → Ola chce anulować rezerwację o 8:59 i czyta jej szczegóły. Zatwierdza anulowanie o 9:00. → Rezerwacja nie jest anulowana, bo spotkanie już się zaczęło. Ola widzi informację, że jest za późno na anulowanie.

### Anulować można tylko aktywną rezerwację

Rodzaj: warunek operacji

- **Zgodny:** Anna jest prowadzącą aktywnej rezerwacji, a Ola jej uczestniczką. → Anna anuluje rezerwację. → Rezerwacja jest anulowana.
- **Naruszenie:** Anna jest prowadzącą aktywnej rezerwacji, a Ola jej uczestniczką. → Ola chce anulować rezerwację i czyta jej szczegóły. W tym czasie Anna anuluje tę rezerwację. Potem Ola zatwierdza anulowanie. → Ola nie anuluje rezerwacji, bo Anna już ją anulowała. Ola widzi informację, że rezerwacja jest już anulowana.
- **Zgodny:** Ola ma u Anny dwie rezerwacje jogi: anulowaną pon 9:00 i aktywną wt 9:00. → Ola anuluje rezerwację wt 9:00. → Rezerwacja wt 9:00 jest anulowana. Obie zostają w historii jako anulowane.

### Po anulowaniu czas spotkania z przerwą przestaje być zajęty dla prowadzącego, niezależnie od tego, kto anulował

Rodzaj: polityka

- **Zgodny:** Anna jest prowadzącą aktywnej rezerwacji na wt 9:00–10:00 z 10 min przerwy, a Ola jej uczestniczką. → Anna anuluje rezerwację. → Rezerwacja jest anulowana. Czas 9:00–10:10 przestaje być zajęty dla Anny i wraca do jej wolnych terminów. Czas 9:00–10:00 przestaje być zajęty dla Oli, więc może wtedy złożyć inną rezerwację.
- **Zgodny:** Anna jest prowadzącą aktywnej rezerwacji na wt 9:00–10:00 z 10 min przerwy, a Ola jej uczestniczką. → Ola anuluje rezerwację. → Rezerwacja jest anulowana. Czas 9:00–10:10 przestaje być zajęty dla Anny i wraca do jej wolnych terminów. Czas 9:00–10:00 przestaje być zajęty dla Oli, więc może wtedy złożyć inną rezerwację.
- **Zgodny:** Anna prowadzi rezerwację Oli wt 9:00–10:00 z 10 min przerwy. Wcześniej usunęła przedział dostępności na wtorek, a rezerwacja została (R-063). → Anna anuluje rezerwację. → Czas 9:00–10:10 przestaje być zajęty, ale nie wraca jako wolny termin, bo nie ma przedziału (R-041).
- **Brak naruszenia:** zwolnienie czasu nie zależy od tego, kto anulował (R-041), więc nie ma przypadku, w którym anulowana rezerwacja dalej zajmuje czas.

### Po anulowaniu uczestnik i prowadzący widzą rezerwację jako anulowaną na swoich listach rezerwacji

Rodzaj: niezmiennik

- **Zgodny:** Anna jest prowadzącą aktywnej rezerwacji, a Ola jej uczestniczką. → Anna anuluje rezerwację. → Rezerwacja jest anulowana. Ola i Anna widzą ją jako anulowaną na swoich listach rezerwacji.
- **Zgodny:** Anna jest prowadzącą aktywnej rezerwacji na wtorek, a Ola jej uczestniczką. Anna anuluje rezerwację. → Tydzień po tym wtorku Ola i Anna otwierają swoje listy rezerwacji. → Obie widzą tę rezerwację jako anulowaną.
- **Naruszenie:** Anna jest prowadzącą aktywnej rezerwacji, a Ola jej uczestniczką. → Ola przegląda listę swoich rezerwacji. W tym czasie Anna anuluje rezerwację. → Rezerwacja jest anulowana i Anna widzi ją jako anulowaną. Ola widzi ją jako nieanulowaną, dopóki nie otworzy listy ponownie; wtedy widzi ją jako anulowaną.

### Anulowanej rezerwacji nie da się przywrócić

Rodzaj: polityka

- **Zgodny:** Ola ma rezerwację jogi u Anny na wt 9:00. Ola anuluje ją przez pomyłkę. → Ola składa rezerwację na wt 9:00 u Anny jeszcze raz (założenie: wt 9:00 jest nadal wolnym terminem, bo nikt go w międzyczasie nie zajął). → Powstaje nowa rezerwacja. Poprzednia zostaje anulowana.
- **Zgodny:** Ola ma rezerwację jogi u Anny na wt 9:00. Anna anuluje ją przez pomyłkę. → Ola składa rezerwację na wt 9:00 u Anny jeszcze raz (założenie: wt 9:00 jest nadal wolnym terminem, bo nikt go w międzyczasie nie zajął). → Powstaje nowa rezerwacja. Poprzednia zostaje anulowana.
- **Naruszenie:** Ola ma rezerwację jogi u Anny wt 9:00 i anuluje ją przez pomyłkę. Zaraz potem Tomek składa rezerwację na wt 9:00. → Ola chce przywrócić swoją rezerwację. → Nie da się, bo Nestumi nie ma przywracania (R-042). Nowa rezerwacja Oli na wt 9:00 nie powstaje, bo termin nie jest już dostępny (R-037).

## UC-11: ustawić grafik z przedziałami dostępności

### Prowadzący ustawia grafik tylko dla swoich profili zawodowych

Rodzaj: polityka

- **Zgodny:** Maciek ma profile „Psychologia” i „Joga”. → Maciek dodaje do grafiku profilu „Joga” przedział wt 8 grudnia 9:00–12:00, stacjonarnie, studio jogi ul. Puławska 10. → Przedział jest zapisany w grafiku profilu „Joga”.
- **Naruszenie:** Maciek ma profil „Psychologia”. Anna ma tylko profil „Joga”. (założenie: Anna trafia do grafiku cudzego profilu, np. z linku; w zwykłym przebiegu wybiera tylko spośród swoich profili, UC-11 krok 1) → Anna dodaje przedział do grafiku profilu „Psychologia” Maćka. → Przedział nie jest zapisany (R-048). Anna widzi informację, że grafik ustawia tylko właściciel profilu. (założenie: treść informacji, bo UC-11 nie ma tego rozszerzenia)
- **Zgodny:** Anna ma tylko profil „Joga”. → Anna wybiera profil, dla którego ustawia grafik (UC-11 krok 1). → Anna może wybrać tylko „Joga” i dodać przedziały do jego grafiku.

### Przedziały dostępności dodane naraz są zapisywane wszystkie albo żaden

Rodzaj: polityka

- **Zgodny:** Maciek ma profil „Psychologia” bez przedziałów w tym tygodniu. → Maciek dodaje naraz: pon 7 grudnia 9:00–17:00 online oraz wt 8 grudnia 12:00–15:00, gabinet na Mokotowie, stacjonarnie i online. → Oba przedziały są zapisane. Maciek widzi je w grafiku profilu. Odwiedzający widzą wynikające z nich wolne terminy w opublikowanych ofertach profilu „Psychologia”.
- **Zgodny:** Maciek ma profil „Psychologia”. → Maciek dodaje naraz: pon 7 grudnia 9:00–17:00 online oraz wt 8 grudnia 12:00–15:00 stacjonarnie, bez miejsca. → Żaden przedział nie jest zapisany, także poprawny poniedziałkowy. Wpisane przedziały zostają; Maciek widzi, że wtorkowy nie ma miejsca, poprawia go i zapisuje ponownie.

### → Reguły wspólne: przedziały jednej osoby nie nakładają się

Tu: dodawanie przedziałów

- **Zgodny:** Maciek ma w grafiku „Joga” przedział pon 7 grudnia 22:00 – wt 8 grudnia 05:00 (przez północ, R-018). → Maciek dodaje w grafiku „Psychologia” przedział wt 8 grudnia 05:00–09:00 online. → Przedział jest zapisany. (założenie: styk przedziałów nie jest nakładaniem; wynika z R-021, koszt: „gdy bezpośrednio po nim zaczyna się inny przedział”)
- **Naruszenie:** Maciek ma w grafiku „Joga” przedział pon 7 grudnia 22:00 – wt 8 grudnia 05:00 (przez północ, R-018). → Maciek dodaje w grafiku „Psychologia” przedział wt 8 grudnia 04:00–08:00 online. → Przedział nie jest zapisany. Maciek widzi, że nakłada się 04:00–05:00 z przedziałem profilu „Joga”.
- **Naruszenie:** Maciek nie ma przedziałów w środę 9 grudnia. → Maciek dodaje naraz w grafiku „Psychologia”: śr 9 grudnia 9:00–12:00 online oraz śr 9 grudnia 11:00–14:00 online. → Żaden przedział nie jest zapisany. Maciek widzi, że te dwa przedziały nakładają się 11:00–12:00.

### → Reguły wspólne: przedział kończy się po swoim początku

Tu: dodawanie przedziałów

- **Zgodny:** Maciek ma profil „Psychologia”. → Maciek dodaje przedział od pt 11 grudnia 22:00 do sob 12 grudnia 05:00, online. → Przedział jest zapisany, bo koniec (sob 05:00) jest po początku (pt 22:00). Przedział przechodzi przez północ (R-018).
- **Naruszenie:** Maciek chce przedział z pt 22:00 do sob 05:00, ale jako koniec wpisuje pt 11 grudnia 05:00. → Maciek zapisuje przedział od pt 11 grudnia 22:00 do pt 11 grudnia 05:00. → Przedział nie jest zapisany. Wpisany przedział zostaje; Maciek widzi, że kończy się przed swoim początkiem.
- **Naruszenie:** Maciek ma profil „Psychologia”. → Maciek dodaje przedział od pt 11 grudnia 10:00 do pt 11 grudnia 10:00 (koniec = początek). → Przedział nie jest zapisany, bo koniec nie jest po początku. Maciek widzi, dlaczego.

### Nowy przedział nie może leżeć w całości w przeszłości

Rodzaj: warunek operacji

- **Zgodny:** Jest wt 8 grudnia 03:00. → Maciek dodaje przedział od pon 7 grudnia 22:00 do wt 8 grudnia 05:00, online. → Przedział jest zapisany: zaczął się w przeszłości, ale jeszcze trwa (R-045). Wolne terminy daje tylko część po 03:00 (definicja Wolnego terminu).
- **Zgodny:** Maciek otwiera dodawanie przedziałów wt 8 grudnia o 9:58. → Zapisuje o 10:01 przedział wt 8 grudnia 10:00–14:00, online. → Przedział jest zapisany, bo nie leży w całości w przeszłości (R-045, powód).
- **Naruszenie:** Jest wt 8 grudnia 03:00. → Maciek dodaje przedział od pon 7 grudnia 22:00 do wt 8 grudnia 02:00, online. → Przedział nie jest zapisany (R-045). Maciek widzi, że przedział leży w całości w przeszłości.

### → Reguły wspólne: przedział ma co najmniej jedną formę spotkania

Tu: dodawanie przedziałów

- **Zgodny:** Maciek ma profil „Psychologia”. → Maciek dodaje przedział wt 8 grudnia 12:00–15:00, gabinet na Mokotowie, stacjonarnie i online. → Przedział jest zapisany z dwiema formami.
- **Naruszenie:** Maciek ma profil „Psychologia”. → Maciek dodaje przedział wt 8 grudnia 12:00–15:00, gabinet na Mokotowie, bez żadnej formy. → Przedział nie jest zapisany. Maciek widzi, że przedział nie ma żadnej formy.

### → Reguły wspólne: przedział z formą stacjonarną ma miejsce spotkania

Tu: dodawanie przedziałów

- **Zgodny:** Maciek ma profil „Psychologia”. → Maciek dodaje przedział pon 7 grudnia 9:00–17:00, tylko online, bez miejsca. → Przedział jest zapisany, bo miejsce jest wymagane tylko przy formie stacjonarnej (UC-11 krok 4).
- **Naruszenie:** Maciek ma profil „Psychologia”. → Maciek dodaje przedział wt 8 grudnia 12:00–15:00, stacjonarnie i online, bez miejsca. → Przedział nie jest zapisany. Maciek widzi, że przy formie stacjonarnej brakuje miejsca.

## Reguły wspólne

Reguła, która wychodzi w kilku historiach (np. dotyczy i rezerwacji, i grafiku): zapisz ją raz tutaj, a w strefie UC zostaw tylko odwołanie.

### Każdą czynność poza przeglądaniem i wyszukiwaniem ofert wykonuje zalogowana osoba

Rodzaj: polityka

Gdzie: UC-3 (złożenie rezerwacji, rozszerzenie 3a), UC-4, UC-11 i pozostałe UC prowadzącego (R-001, R-002)

- **Zgodny:** Ola ma rezerwację jogi u Anny wt 12:00. → Ola (zalogowana) anuluje tę rezerwację (UC-4). → Rezerwacja jest anulowana.
- **Zgodny:** Anna ma opublikowaną ofertę „Joga indywidualna, 60 min”. → Anonimowy odwiedzający przegląda katalog i wolne terminy jogi u Anny. → Widzi ofertę i wolne terminy bez logowania (R-001, R-004).
- **Naruszenie:** Maciek dodaje przedziały w grafiku profilu „Psychologia” (UC-11). W tym czasie jego sesja wygasa. → Maciek zapisuje przedziały. → Przedziały nie są zapisane. Nestumi traktuje Maćka jak anonimowego odwiedzającego i prosi o zalogowanie. (założenie: jak w UC-3 4c; UC-11 nie ma tego rozszerzenia)

### Zajętość osoby tworzą tylko jej aktywne rezerwacje

Rodzaj: niezmiennik

Gdzie: UC-3 (karty o zajętości prowadzącego i uczestnika), UC-4 (zwolnienie czasu po anulowaniu jest skutkiem tej reguły) (słownik: Zajętość; R-036, R-041)

- **Zgodny:** Anna ma opublikowaną ofertę „Joga indywidualna, 60 min” z 15 min przerwy. Ola ma u niej aktywną rezerwację wt 12:00. → Tomek szuka wolnego terminu jogi u Anny wt 12:00. → Tomek nie widzi wt 12:00 wśród wolnych terminów, bo Anna jest zajęta 12:00–13:15 (UC-3).
- **Zgodny:** Ola anulowała rezerwację jogi u Anny wt 12:00 (UC-4). Rezerwacja zostaje w historii jako anulowana. → Tomek składa rezerwację na wolny termin jogi u Anny wt 12:00. → Rezerwacja Tomka powstaje i jest potwierdzona, bo anulowana rezerwacja nie tworzy zajętości (słownik: Zajętość).
- **Brak naruszenia:** anulowana rezerwacja z definicji nie tworzy zajętości, więc nie ma sytuacji, w której zajmuje czas.

### Szczegóły rezerwacji widzą tylko jej prowadzący i uczestnik

Rodzaj: niezmiennik

Gdzie: UC-3 (wynik), UC-4 (krok 2: szczegóły przed anulowaniem, R-042), UC-5 (założenie: lista własnych rezerwacji, UC-5 nie ma jeszcze opisu)

- **Zgodny:** Ola ma rezerwację jogi u Anny wt 12:00. → Ola wybiera tę rezerwację do anulowania (UC-4). → Ola widzi szczegóły: datę, godzinę, ofertę i Annę jako prowadzącą (R-042).
- **Zgodny:** Ola ma rezerwację jogi u Anny wt 12:00. → Anna otwiera listę swoich rezerwacji (UC-5). → Anna widzi szczegóły rezerwacji Oli. (założenie: UC-5 nie ma jeszcze opisu)
- **Naruszenie:** Ola ma rezerwację jogi u Anny wt 12:00. Tomek nie jest stroną tej rezerwacji. → Tomek próbuje otworzyć szczegóły tej rezerwacji, np. z linku od Oli. → Nestumi nie pokazuje Tomkowi szczegółów rezerwacji. (założenie: droga przez link i to, co Tomek widzi zamiast szczegółów)

### Edycja oferty nie zmienia warunków istniejących rezerwacji

Rodzaj: polityka

Gdzie: UC-3 (warunki zapisane przy złożeniu), UC-9 (edytować ofertę) (R-007); podobnie UC-10: wycofanie oferty nie zmienia rezerwacji (R-050)

- **Zgodny:** Anna ma opublikowaną ofertę „Joga indywidualna, 60 min”. Ola ma w niej rezerwację wt 12:00–13:00. → Anna zmienia czas trwania oferty na 90 min (UC-9). → Rezerwacja Oli zostaje 12:00–13:00 (R-007). Nowe rezerwacje trwają 90 min. (założenie: UC-9 nie ma jeszcze opisu)
- **Zgodny:** Anna ma opublikowaną ofertę jogi. Ola ma w niej rezerwację wt 12:00. → Anna wycofuje ofertę (UC-10). → Rezerwacja Oli zostaje bez zmian (R-050). Nowych rezerwacji na tę ofertę nie da się złożyć (R-023).

### Przedziały dostępności jednej osoby nie nakładają się, także między jej profilami

Rodzaj: niezmiennik

Gdzie: UC-11 (dodawanie), UC-12 (zmiana), UC-13 (kopiowanie) (R-012; dodawanie i kopiowanie wprost w R-012, zmiana: założenie)

- **Zgodny:** Maciek ma we wtorek przedziały: „Psychologia” 8:00–12:00 i „Joga” 13:00–16:00. → Maciek wydłuża przedział „Psychologia” do 13:00 (UC-12). → Zmiana jest zapisana; styk o 13:00 nie jest nakładaniem. (założenie: UC-12 nie ma jeszcze opisu)
- **Naruszenie:** Maciek ma we wtorek przedziały: „Psychologia” 8:00–12:00 i „Joga” 13:00–16:00. → Maciek wydłuża przedział „Psychologia” do 14:00 (UC-12). → Zmiana nie jest zapisana. Maciek widzi, że przedział nakłada się 13:00–14:00 z przedziałem profilu „Joga”. (założenie: UC-12 nie ma jeszcze opisu)
- **Naruszenie:** Maciek ma w „Joga” przedział pon 14 grudnia 9:00–12:00. → Maciek kopiuje grafik „Psychologia” z tygodnia 7–13 grudnia (pon 9:00–17:00 online) na tydzień 14–20 grudnia (UC-13). → Przedział pon 14 grudnia 9:00–17:00 nie jest utworzony, bo nakłada się z „Joga” (R-012). (założenie: czy odrzucony jest tylko ten przedział, czy całe kopiowanie, rozstrzyga UC-13)
- **Zgodny:** Maciek ma w „Joga” przedział pon 14 grudnia 18:00–20:00. → Maciek kopiuje grafik „Psychologia” z tygodnia 7–13 grudnia (pon 9:00–17:00 online) na tydzień 14–20 grudnia (UC-13). → Powstaje przedział pon 14 grudnia 9:00–17:00, bo nie nakłada się z „Joga”. (założenie: UC-13 nie ma jeszcze opisu)

### Przedział dostępności kończy się po swoim początku

Rodzaj: niezmiennik

Gdzie: UC-11, UC-12, UC-13 (założenie: UC-12 i UC-13 nie mają jeszcze opisu; niezmiennik musi trzymać też po zmianie i kopiowaniu) (R-018)

- **Zgodny:** Maciek ma w „Psychologia” przedział pt 11 grudnia 22:00 – sob 12 grudnia 05:00, online. → Maciek kopiuje grafik tego tygodnia na następny (UC-13). → Powstaje przedział pt 18 grudnia 22:00 – sob 19 grudnia 05:00; dzień liczy się w strefie Maćka (R-018). (założenie: UC-13 nie ma jeszcze opisu)
- **Naruszenie:** Maciek ma przedział wt 8 grudnia 12:00–15:00. → Maciek zmienia koniec przedziału na wt 8 grudnia 11:00 (UC-12). → Zmiana nie jest zapisana. Maciek widzi, że przedział kończy się przed swoim początkiem. (założenie: UC-12 nie ma jeszcze opisu)
- **Zgodny:** Maciek ma przedział wt 8 grudnia 12:00–15:00. → Maciek przesuwa koniec przedziału na 16:00 (UC-12). → Zmiana jest zapisana. (założenie: UC-12 nie ma jeszcze opisu)

### Przedział dostępności ma co najmniej jedną formę spotkania

Rodzaj: niezmiennik

Gdzie: UC-11, UC-12, UC-13 (założenie jak obok; UC-11 krok 4)

- **Zgodny:** Maciek ma przedział wt 8 grudnia 12:00–15:00, gabinet na Mokotowie, stacjonarnie i online. → Maciek usuwa z przedziału formę online (UC-12). → Zmiana jest zapisana; przedział ma formę stacjonarną. (założenie: UC-12 nie ma jeszcze opisu)
- **Naruszenie:** Maciek ma przedział wt 8 grudnia 12:00–15:00, gabinet na Mokotowie, stacjonarnie i online. → Maciek usuwa z przedziału obie formy (UC-12). → Zmiana nie jest zapisana. Maciek widzi, że przedział nie ma żadnej formy. (założenie: UC-12 nie ma jeszcze opisu)
- **Zgodny:** Maciek ma przedział wt 8 grudnia 12:00–15:00, gabinet na Mokotowie, stacjonarnie i online. → Maciek kopiuje grafik tego tygodnia na następny (UC-13). → Powstaje przedział wt 15 grudnia 12:00–15:00 z obiema formami. (założenie: UC-13 nie ma jeszcze opisu)

### Przedział dostępności z formą stacjonarną ma miejsce spotkania

Rodzaj: niezmiennik

Gdzie: UC-11, UC-12, UC-13 (założenie jak obok; UC-11 krok 4, R-011)

- **Zgodny:** Maciek ma przedział pon 7 grudnia 9:00–17:00, tylko online, bez miejsca. → Maciek dodaje formę stacjonarną z gabinetem na Mokotowie (UC-12). → Zmiana jest zapisana. (założenie: UC-12 nie ma jeszcze opisu)
- **Naruszenie:** Maciek ma przedział pon 7 grudnia 9:00–17:00, tylko online, bez miejsca. → Maciek dodaje formę stacjonarną bez miejsca (UC-12). → Zmiana nie jest zapisana. Maciek widzi, że przy formie stacjonarnej brakuje miejsca. (założenie: UC-12 nie ma jeszcze opisu)
- **Zgodny:** Maciek ma przedział wt 8 grudnia 12:00–15:00, gabinet na Mokotowie, stacjonarnie. → Maciek kopiuje grafik tego tygodnia na następny (UC-13). → Powstaje przedział wt 15 grudnia 12:00–15:00 z tym samym miejscem. (założenie: UC-13 nie ma jeszcze opisu)

### Wolny termin zaczyna się w przyszłości

Rodzaj: niezmiennik

Gdzie: UC-3 (wybór i złożenie rezerwacji), UC-4 (czas zwolniony po anulowaniu), UC-11 (część przedziału w przeszłości nie daje wolnych terminów) (słownik: Wolny termin; R-045)

- **Zgodny:** Jest wt 11:00. Anna ma przedział dostępności wt 10:00–15:00 i ofertę „Joga indywidualna, 60 min” z krokiem rozpoczęć 60 min. → Ola szuka wolnych terminów jogi u Anny na wtorek. → Ola widzi wt 12:00, 13:00 i 14:00. Wt 11:00 nie jest wolnym terminem, bo zaczyna się dokładnie teraz (słownik: Wolny termin).
- **Naruszenie:** Anna ma opublikowaną ofertę „Joga indywidualna, 60 min”. → O 11:58 Ola czyta podsumowanie wolnego terminu wt 12:00. Składa rezerwację o 12:01. → Rezerwacja nie powstaje, bo wt 12:00 jest już w przeszłości. Ola widzi informację, że termin nie jest już dostępny, i wraca do wyboru terminu (R-037, R-005: „termin może w międzyczasie minąć”).
- **Zgodny:** Ola ma rezerwację jogi u Anny wt 9:00–10:00. Jest wt 8:59. → Ola anuluje rezerwację (UC-4). → Rezerwacja jest anulowana. Wt 9:00 jest wolnym terminem jeszcze przez minutę; od 9:00 już nie, bo przestaje zaczynać się w przyszłości.

---

Board FigJam - wizualna wersja: https://www.figma.com/board/VNYO13p0i2DKWXxfX22uXN/Nestumi
