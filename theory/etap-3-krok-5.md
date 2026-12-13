# Etap 3, krok 5 — rozstrzyganie otwartych decyzji

## Po co to jest

Żeby każda otwarta kwestia skończyła się jednym z dwóch: decyzją z powodem albo świadomym odłożeniem z warunkiem powrotu. Bez tego model ma dziury, które ktoś później zapcha po swojemu, albo puchnie od rzeczy „na zapas”.

## W skrócie

- **Decyzja blokująca:** bez niej nie da się dokończyć reguły, stanu albo przejścia.
- **Warianty i scenariusze:** każdy wariant sprawdzasz na 2–3 konkretnych sytuacjach, także przyszłych.
- **Koszt dziś a koszt później:** mała zmiana teraz czy migracja potem.
- **Yagni:** nie buduj funkcji, bo „może się przyda”. Nie dotyczy rzeczy, które ułatwiają zmianę.
- **Świadome odłożenie:** „otwarte do…” plus warunek, który każe wrócić.

## Pojęcia

### 1. Decyzja blokująca

Kwestia, bez której nie da się zapisać reguły, warunku przejścia albo znaczenia pojęcia.

- **Nestumi:** lista „Otwarte” w planie etapu ma przy każdej kwestii krok, najpóźniej w którym trzeba ją zamknąć. Kwestia „Moje rezerwacje” ma dopisek „decyzja o widoku, nie o domenie” i termin „później (UI)”. Nie blokuje modelu.
- **Jak rozpoznać:** spróbuj zapisać regułę albo komórkę tabeli przejść bez tej decyzji. Jeśli musisz wpisać „zależy”, decyzja blokuje.
- **To nie jest:** każde pytanie, które przyjdzie do głowy. Pytanie o wygląd ekranu nie blokuje modelu domeny.

### 2. Warianty sprawdzone na scenariuszach

Dla jednej kwestii zapisujesz 2–3 możliwe odpowiedzi i każdą przepuszczasz przez konkretne sytuacje: obecne i przyszłe.

- **Skąd metoda:** `docs/brainstorming.md`, sekcja 9. Opisz obecny przypadek, sprawdź model na 2–3 przyszłych scenariuszach, wskaż założenie, które by je utrudniło.
- **Nestumi:** tabela w sekcji 9 pokazuje, jak przyszły scenariusz obnaża zbyt wąskie założenie, np. „jedno pole »opłacone« opisuje cały proces” kontra płatność ponowiona, a potem zwrócona.
- **Kontrprzykład:** sytuacja, w której wariant daje zły albo dziwny wynik. Wariant bez sprawdzonego kontrprzykładu to jeszcze nie wariant, tylko pomysł.
- **To nie jest:** projektowanie przyszłej funkcji. Scenariusz przyszły służy do sprawdzenia, czy dzisiejsze założenie mu nie przeszkadza, a nie do jego zbudowania.

### 3. Koszt dziś a koszt później

Porównujesz, ile kosztuje zrobienie czegoś teraz, z tym, ile kosztuje zmiana później, kiedy będą już dane i rezerwacje.

- **Nestumi:** R-016. Oferty nie da się ograniczyć do miejsca. W koszcie zapisano, że rozszerzenie później polega na *dodaniu* ograniczenia, a istniejące przedziały zachowają znaczenie „wszystkie pasujące oferty”. Czyli późniejsza zmiana jest tania, więc można odłożyć.
- **Kiedy później jest drogo:** gdy zmiana zmienia znaczenie danych, które już istnieją. Wtedy trzeba zgadywać, co stare dane znaczyły.
- **To nie jest:** szacowanie czasu pracy. Chodzi o to, co się popsuje albo co trzeba będzie przeliczyć.

**Front:** to jak wybór, czy od razu przekazywać `id` w propsach, czy dopiero gdy będzie potrzebny. Dodanie propa później jest tanie. Zmiana znaczenia istniejącego propa (np. `date` z lokalnej na UTC) psuje wszystkich, którzy go już używają.

### 4. Yagni

„You aren't gonna need it”: nie buduj funkcji na zapas, bo ktoś kiedyś może jej potrzebować.

- **Cztery koszty z artykułu Fowlera:** zbudowania (praca nad czymś niepotrzebnym), opóźnienia (potrzebna funkcja czeka), utrzymania (każda zmiana musi uwzględniać dodatkową rzecz) i naprawy (gdy okaże się, że funkcja była potrzebna, ale inaczej).
- **Nestumi:** R-055. Brak limitu rezerwacji jednej osoby w v1. Limit to funkcja „na wypadek”; zamiast niego jest warunek ponownego rozważenia: „jedna osoba blokuje grafik prowadzącego”.
- **To nie jest:** zakaz myślenia o przyszłości. Yagni nie dotyczy rzeczy, które ułatwiają późniejszą zmianę (czytelny model, dobre nazwy, rozdzielone pojęcia). Brainstorming, sekcja 9: przyszłe potrzeby mogą uzasadniać *małą* zmianę dziś.
- **To nie jest też:** zgoda na założenie sprzeczne z wizją produktu. Jeśli wiesz, że kierunek jest pewny, a założenie mu przeczy, to jest błąd modelu, nie oszczędność.

### 5. Świadome odłożenie

Kwestia zostaje otwarta, ale z zapisanym powodem, terminem albo warunkiem, który każe do niej wrócić.

- **Trzy formy w rejestrze:**
  - **Założenie:** przyjmujesz coś na razie. R-061 (strefa z konta prowadzącego) ma warunek „krok 5 (strefy czasowe)”.
  - **Świadoma luka:** decyzja, że czegoś w v1 nie ma, z kosztem. R-016 ma rodzaj „świadomie przyjęta luka”.
  - **Otwarte do…:** nie wiesz jeszcze, wskazujesz krok lub etap.
- **Warunek ponownego rozważenia:** obserwowalna sytuacja, nie data. „Prowadzący potrzebują ofert dostępnych tylko w wybranych miejscach” (R-016) — wiadomo, kiedy zapaliła się lampka.
- **To nie jest:** „zrobimy później” bez niczego. Takie odłożenie wraca dopiero jako błąd.

## Przykład na innej domenie (siłownia, karnety)

**Kwestia:** czy klient może zawiesić karnet miesięczny?

| | Wariant A: bez zawieszeń | Wariant B: zawieszenie do 14 dni raz na karnet | Wariant C: dowolne zawieszenia |
| --- | --- | --- | --- |
| Klient chory 10 dni | traci 10 dni | przedłuża karnet o 10 dni | przedłuża o 10 dni |
| Klient wyjeżdża na 2 miesiące | kupuje nowy karnet po powrocie | zawiesza 14 dni, reszta przepada | „karnet” trwa pół roku |
| Przyszłość: karnety firmowe opłacane przez pracodawcę | bez problemu | kto zgłasza zawieszenie: klient czy firma? | jak wyżej, plus rozliczenie z firmą |

- **Koszt później:** dodanie zawieszeń do wariantu A to nowa akcja i nowy stan „zawieszony”. Istniejące karnety nic nie tracą, więc zmiana jest tania.
- **Decyzja:** wariant A w v1, świadoma luka.
- **Warunek ponownego rozważenia:** więcej niż kilka próśb o zawieszenie miesięcznie albo pierwszy klient firmowy.

## Typowe błędy

1. **Budowanie na zapas.** „Dodajmy od razu zawieszenia z konfigurowalnym limitem dni, bo może kiedyś…”. To koszt utrzymania przy każdej zmianie karnetu, choć nikt o to nie prosił.
2. **Odłożenie bez warunku.** „Zawieszenia — później”. Nie wiadomo, kiedy wrócić ani co się psuje w międzyczasie.
3. **Jeden wariant.** Zapisujesz od razu odpowiedź, bez alternatyw i kontrprzykładów. Potem nie wiesz, dlaczego odrzuciłaś inne wyjście, i wracasz do tej samej dyskusji.
4. **Decyzja o ekranie udająca decyzję o domenie.** „Lista karnetów ma zakładki” nie zmienia żadnej reguły. Taka kwestia nie blokuje modelu i nie powinna zajmować tego kroku.

## Pytania sprawdzające

1. R-016 i R-055 to oba „czegoś nie ma w v1”. Co w ich zapisie odróżnia je od zwykłego „zrobimy później”?
2. Podaj przykład (na dowolnej domenie) rzeczy, której Yagni *nie* każe pomijać, choć dotyczy przyszłości. Dlaczego?
3. Kiedy późniejsza zmiana jest tania, a kiedy droga? Odpowiedz w jednym zdaniu dla każdego przypadku.

## Skąd to wiem

Przeczytane: `temp/etap3-plan.md` (krok 5, rejestr, lista otwartych kwestii), `docs/roadmap.md` (etap 3), `docs/brainstorming.md` (sekcja 9 i źródła), `docs/decisions.md` (R-016, R-055, R-061). Treść artykułu Fowlera „Yagni” (cztery koszty, wyjątek dla rzeczy ułatwiających zmianę) z pamięci, artykuł nie był teraz otwierany. Przykład siłowni wymyślony.
