# Nestumi — rejestr decyzji, założeń i otwartych kwestii

Jedno miejsce na to, co rozstrzygnięte, przyjęte na razie lub jeszcze otwarte. Znaczenie pojęć: `docs/glossary.md`.

**Rodzaj wpisu:**

- **Decyzja** — rozstrzygnęłam ją ja.
- **Założenie** — przyjmuję na razie, bez pełnej analizy; może się zmienić.
- **Otwarte** — świadomie nierozstrzygnięte.

Wpisów nie usuwam: zmieniona decyzja dostaje nowy wpis, a stary oznaczam jako zastąpiony.

## Wpisy

### R-001: Przeglądanie i wyszukiwanie bez konta

- **Rodzaj:** Decyzja
- **Treść:** Przeglądanie i wyszukiwanie ofert nie wymaga konta. Robi to anonimowy odwiedzający.
- **Powód:** osoba, która szuka pomocy, najpierw porównuje oferty — konto na tym etapie to zbędna bariera; zgodne z briefem (sekcja „Katalog ofert”).
- **Rozważane alternatywy:** katalog dostępny tylko po zalogowaniu.
- **Koszt / konsekwencje:** publiczne informacje muszą być wyraźnie oddzielone od prywatnych; to, co widać w katalogu, nie może zależeć od tego, kto ogląda.
- **Warunek ponownego rozważenia:** w katalogu pojawią się dane, które powinni widzieć tylko zalogowani, albo nadużycia, np. masowe pobieranie katalogu.
- **Powiązane pojęcia i wpisy:** Anonimowy odwiedzający, Oferta, R-002, R-004
- **Status wpisu:** aktualny

### R-002: Akcje wymagają konta

- **Rodzaj:** Decyzja
- **Treść:** Każda akcja, np. rezerwacja, wymaga konta i zalogowania.
- **Powód:** rezerwacja musi należeć do rozpoznawalnej osoby — bez konta nie da się sprawdzić jej własnych kolizji (R-036, R-053), pokazać jej rezerwacji ani pozwolić jej anulować.
- **Rozważane alternatywy:** rezerwacja bez konta, np. tylko z adresem e-mail.
- **Koszt / konsekwencje:** anonimowy odwiedzający, który chce zarezerwować, musi zalogować się w trakcie — scenariusz do kroku 2 (rozstrzyga R-005). Otwarte pozostaje, czy w v1 istnieje rejestracja, czy tylko konta testowe (rozstrzyga R-026).
- **Warunek ponownego rozważenia:** wielu odwiedzających rezygnuje z rezerwacji w chwili, gdy system prosi o konto.
- **Powiązane pojęcia i wpisy:** Anonimowy odwiedzający, Konto, Złożenie rezerwacji, R-001, R-003
- **Status wpisu:** aktualny

### R-003: Rezerwacja składana po podsumowaniu, bez wcześniejszej blokady terminu

- **Rodzaj:** Decyzja
- **Treść:** Zanim termin zostanie zajęty, uczestnik potwierdza rezerwację po obejrzeniu podsumowania. Dotyczy to zarówno kogoś zalogowanego wcześniej, jak i kogoś, kto loguje się dopiero teraz. Do tego momentu termin nie jest blokowany.
- **Powód:** uczestnik widzi wszystkie warunki, zanim się zobowiąże, bo rezerwacja je zapisuje (R-007). Bez blokady jest jedna reguła: termin sprawdza się przy złożeniu; blokada wymagałaby wygasania i jego obsługi.
- **Rozważane alternatywy:** tymczasowa blokada terminu na kilka minut po jego wybraniu — większy mechanizm, poza v1.
- **Koszt / konsekwencje:** termin może zostać zajęty przez kogoś innego między podsumowaniem a złożeniem rezerwacji. Wolny termin jest sprawdzany dopiero przy złożeniu — scenariusz błędu do kroku 2 (rozstrzyga R-037).
- **Warunek ponownego rozważenia:** odmowy „termin zajęty” między podsumowaniem a złożeniem (R-037) zdarzają się często.
- **Powiązane pojęcia i wpisy:** Złożenie rezerwacji, Potwierdzenie, Wolny termin, R-002, R-005
- **Status wpisu:** aktualny

### R-004: Anonimowy odwiedzający widzi wolne terminy, nie grafik

- **Rodzaj:** Decyzja
- **Treść:** Anonimowy odwiedzający widzi publiczne, niekrytyczne informacje: oferty, profile prowadzących i wolne terminy. Nie widzi grafiku prowadzącego ani danych rezerwacji. Do wykonania akcji potrzebne jest konto (R-002).
- **Powód:** odwiedzający potrzebuje tylko tego, co może zarezerwować; grafik pokazuje też czas już zajęty, więc wprowadzałby w błąd i ujawniał więcej o prowadzącym.
- **Rozważane alternatywy:** pokazywanie grafiku — odwiedzający nie wiedziałby wtedy, co jest naprawdę wolne.
- **Koszt / konsekwencje:** z wolnych terminów można wywnioskować, kiedy prowadzący ma rezerwacje, choć nie z kim — przyjęte świadomie. Pełna lista „niekrytycznych informacji” wymaga doprecyzowania.
- **Warunek ponownego rozważenia:** prowadzący chcą pokazywać grafik publicznie.
- **Powiązane pojęcia i wpisy:** Anonimowy odwiedzający, Wolny termin, Grafik, R-001
- **Status wpisu:** aktualny

### R-005: Wybór terminu zachowuje się po zalogowaniu w trakcie rezerwacji

- **Rodzaj:** Decyzja
- **Treść:** Anonimowy odwiedzający wybiera wolny termin i formę, a system prosi go o zalogowanie lub założenie konta. Po zalogowaniu wraca do podsumowania z tą samą ofertą, terminem i formą (UC-3, 3a). Zachowanie wyboru nie wstrzymuje terminu — inni nadal mogą go zarezerwować.
- **Powód:** osoba nie traci wyboru tuż przed rezerwacją; zajęcie terminu w międzyczasie obsługuje sprawdzenie przy złożeniu rezerwacji (R-037), więc nie trzeba wstrzymania terminu.
- **Rozważane alternatywy:** wybór od nowa po zalogowaniu; logowanie przed wyborem terminu (sprzeczne z R-001, R-004); czasowe wstrzymanie terminu (`docs/brainstorming.md`, 5.2).
- **Koszt / konsekwencje:** osoba może wrócić do podsumowania terminu, który w międzyczasie przestał być wolny, i dostać odmowę dopiero przy złożeniu rezerwacji; termin może też w międzyczasie minąć — do rozważenia w rozszerzeniach UC-3. Jak długo system pamięta wybór — szczegół działania, etap 6.
- **Warunek ponownego rozważenia:** odmowy po powrocie z logowania zdarzają się często.
- **Powiązane pojęcia i wpisy:** Anonimowy odwiedzający, Złożenie rezerwacji, R-002, R-003, R-037, R-051
- **Status wpisu:** aktualny; doprecyzowany przez R-051 — filtry katalogu też są pamiętane po zalogowaniu w trakcie

### R-006: Oferta może być szkicem

- **Rodzaj:** Decyzja
- **Treść:** Oferta może istnieć jako szkic: nieopublikowana, niewidoczna w katalogu i niedostępna do rezerwacji.
- **Powód:** prowadzący może przygotować ofertę na raty, a niekompletna oferta nie trafia do katalogu (R-071).
- **Rozważane alternatywy:** oferta od razu publikowana przy dodaniu.
- **Koszt / konsekwencje:** szkic można swobodnie edytować, bo nie ma rezerwacji. Propozycja: usuwać można tylko szkic — opublikowanej oferty nie, bo rezerwacje straciłyby punkt odniesienia w historii. Pełny cykl życia oferty — krok 4.
- **Warunek ponownego rozważenia:** prowadzący nie korzystają ze szkiców i publikują od razu.
- **Powiązane pojęcia i wpisy:** Oferta, Publikacja, R-007
- **Status wpisu:** aktualny; cykl życia oferty: R-066, propozycja o usuwaniu przyjęta w R-067

### R-007: Rezerwacja zapisuje warunki oferty z chwili złożenia

- **Rodzaj:** Decyzja
- **Treść:** W chwili złożenia rezerwacja zapisuje wszystkie warunki oferty. Późniejsza edycja oferty dotyczy tylko nowych rezerwacji i nie zmienia istniejących.
- **Powód:** uczestnik zgodził się na konkretne warunki; zmiana ceny albo czasu po fakcie zmieniałaby te ustalenia bez jego zgody.. przewidywalność dla uczestnika; zachowana historia tego, na co strony się umówiły; zmiana czasu trwania oferty nie wywoła kolizji w istniejących rezerwacjach.
- **Rozważane alternatywy:** rezerwacja zawsze pokazuje aktualne dane oferty; wersje oferty; blokada edycji wybranych pól; nowa oferta zamiast edycji; zmiana obejmuje istniejące rezerwacje z powiadomieniem.
- **Koszt / konsekwencje:** każda zmiana istniejącej rezerwacji musi być osobną, świadomą czynnością, a nie skutkiem edycji oferty. Później łatwo dodać wyjątki (pola przechodzące do istniejących rezerwacji, zmiany wymagające nowej oferty). Odwrotne przejście — od rezerwacji bez zapisanych warunków — utraciłoby historię uzgodnień.
- **Warunek ponownego rozważenia:** potrzeba pełnej historii zmian samej oferty → wersje oferty.
- **Powiązane pojęcia i wpisy:** Rezerwacja, Oferta, Cena, Czas trwania, Miejsce spotkania, R-009, R-047
- **Status wpisu:** aktualny

### R-008: Powiadomienia w aplikacji w v1

- **Rodzaj:** Decyzja — zmiana zakresu względem `docs/project-brief.md`
- **Treść:** W v1 są powiadomienia w aplikacji. E-mail i push na urządzenie pozostają rozszerzeniami. Przykłady zdarzeń: anulowanie rezerwacji przez drugą stronę.
- **Powód:** do uzupełnienia
- **Rozważane alternatywy:** brak powiadomień w v1; e-mail (zewnętrzny dostawca, wysyłka w tle — etapy 10–11); push (etap 17).
- **Koszt / konsekwencje:** brief zaktualizowany (sekcja 3). Pełna lista zdarzeń, o których strony muszą wiedzieć — krok 3.
- **Warunek ponownego rozważenia:** do uzupełnienia
- **Powiązane pojęcia i wpisy:** Anulowanie, Rezerwacja, R-009, R-038
- **Status wpisu:** zastąpiony przez R-038

### R-009: Zmiana miejsca spotkania w istniejącej rezerwacji (przeprowadzka)

- **Rodzaj:** Decyzja
- **Treść:** W v1 prowadzący, który zmienia miejsce, anuluje istniejące rezerwacje; uczestnik widzi anulowanie na liście swoich rezerwacji (R-038) i może zarezerwować ponownie pod nowym adresem.
- **Powód:** korzysta tylko z czynności, które już są w v1 (anulowanie, rezerwacja) — bez nowej czynności i nowego stanu.
- **Rozważane alternatywy:** b) prowadzący zmienia miejsce w rezerwacji, uczestnik dostaje powiadomienie; c) prowadzący proponuje zmianę, uczestnik akceptuje lub odrzuca (proces jak przełożenie, poza v1).
- **Koszt / konsekwencje:** zwolniony czas może zająć ktoś inny, zanim uczestnik zarezerwuje ponownie; bez powiadomień (R-038) uczestnik może w ogóle nie zauważyć anulowania. Przejście później na b lub c to dodanie nowej czynności — anulowane rezerwacje zostają w historii, nie trzeba zmieniać istniejących danych.
- **Warunek ponownego rozważenia:** zmiany miejsca są częste albo uczestnicy tracą terminy przy ponownej rezerwacji → wariant c.
- **Powiązane pojęcia i wpisy:** Anulowanie, Miejsce spotkania, R-007, R-008, R-038
- **Status wpisu:** aktualny

### R-010: Profile zawodowe — jedna lub kilka pokrewnych profesji

- **Rodzaj:** Decyzja (rozstrzyga otwartą decyzję z briefu)
- **Treść:** Osoba ma jeden lub kilka profili zawodowych. Profil to prezentacja jednej lub kilku pokrewnych profesji osoby, które mają ten sam charakter usługi. Profil ma własne oferty i jeden grafik. Każda oferta należy do jednego profilu i wskazuje jedną jego profesję.
- **Powód:** profil dostaje własne zadanie (prezentacja profesji, opis, kwalifikacje), a przy każdej ofercie widać, w jakiej roli występuje prowadzący. Pokrewne profesje w jednym profilu pozwalają np. psycholożce i psychoterapeutce przyjmować na obie usługi w tym samym przedziale.
- **Rozważane alternatywy:** jeden wspólny profil osoby; jeden profil na profesję (wtedy psycholog-psychoterapeuta musi dzielić dzień między dwa grafiki); profil swobodnie nazwany, np. per miejsce; profil i nazwane grafiki jako dwie niezależne osie; (2026-11-01) jeden grafik na osobę bez profili, dla uproszczenia v1 — odrzucone, bo profil przechowuje profesję i kwalifikacje (R-029, R-032) i przez niego osoba zostaje prowadzącym (R-027).
- **Koszt / konsekwencje:** usługi o różnym charakterze (np. konsultacja i joga) nie mogą być oferowane w tym samym przedziale — świadomy koszt rozdzielenia zdrowia psychicznego od dobrostanu. Zakłada, że każda profesja ma charakter usługi. Wspólna zajętość osoby obowiązuje dla wszystkich profili.
- **Warunek ponownego rozważenia:** prowadzący potrzebują oferować usługi o różnym charakterze w tym samym czasie i miejscu.
- **Powiązane pojęcia i wpisy:** Profil zawodowy, Profesja, Charakter usługi, Oferta, Grafik, R-011, R-012, R-013
- **Status wpisu:** aktualny; doprecyzowany przez R-030 — charakter profilu to charakter jego profesji, a oferty profilu ze zdrowia psychicznego mogą mieć charakter dobrostanu

### R-011: Grafik profilu; miejsce i formy w przedziale dostępności

- **Rodzaj:** Decyzja
- **Treść:** Grafik należy do profilu. Przedział dostępności ma miejsce i formy, które prowadzący w nim prowadzi (np. „pon 9–17 tylko online”, „wt 12–15 Mokotów, stacjonarnie i online”). Oferta nie ma miejsca — deklaruje możliwe formy. Wolny termin istnieje tylko tam, gdzie forma oferty pasuje do form przedziału. Uczestnik wybiera formę przy rezerwacji. Cena oferty nie zależy od formy.
- **Powód:** odpowiada rzeczywistemu sposobowi pracy (te same usługi w różne dni z różnych miejsc, online z gabinetu); rozwiązuje pytanie, gdzie prowadzący jest danego dnia.
- **Rozważane alternatywy:** miejsce i forma w ofercie; grafik osoby lub oferty; nazwane grafiki niezależne od profili.
- **Koszt / konsekwencje:** rezerwacja zapisuje wybraną formę i miejsce (R-007). Zmiana miejsca prowadzenia spotkań (przeprowadzka, R-009) to teraz zmiana przedziałów grafiku — łączy się z otwartą kwestią „zmiana grafiku a istniejące rezerwacje” (częściowo rozstrzygają R-009 i R-041).
- **Warunek ponownego rozważenia:** prowadzący potrzebują jednego przedziału z kilkoma miejscami (ograniczenie ofert do miejsca — R-016).
- **Powiązane pojęcia i wpisy:** Grafik, Przedział dostępności, Forma spotkania, Miejsce spotkania, Wolny termin, R-010, R-016
- **Status wpisu:** aktualny

### R-012: Przedziały grafików osoby nie nakładają się

- **Rodzaj:** Decyzja
- **Treść:** Przedziały dostępności we wszystkich grafikach (profilach) jednej osoby nie mogą się nakładać. Nestumi tego pilnuje.
- **Powód:** w każdej chwili osoba jest co najwyżej w jednym przedziale, więc wiadomo, gdzie i w jakiej formie prowadzi spotkania.
- **Rozważane alternatywy:** nakładające się grafiki chronione wyłącznie wspólną zajętością.
- **Koszt / konsekwencje:** dodanie lub kopiowanie przedziału może zostać odrzucone z powodu przedziału innego profilu.
- **Warunek ponownego rozważenia:** osoba chce w tym samym czasie mieć przedziały w dwóch profilach i przyjąć to, co ktoś zarezerwuje pierwszy.
- **Powiązane pojęcia i wpisy:** Przedział dostępności, Grafik, Kopiowanie grafiku, R-010, R-011
- **Status wpisu:** aktualny

### R-013: Katalog pokazuje prowadzącego, nie profil

- **Rodzaj:** Decyzja
- **Treść:** Odwiedzający szuka prowadzących, nie profili. Prowadzący pojawia się w wynikach raz, a jego wolne terminy pochodzą z ofert pasujących do wybranych filtrów, niezależnie od profilu.
- **Powód:** odwiedzający szuka osoby; kilka kart tej samej osoby byłoby mylące.
- **Rozważane alternatywy:** osobna karta dla każdego profilu.
- **Koszt / konsekwencje:** karta prowadzącego może grupować oferty według profili lub profesji.
- **Warunek ponownego rozważenia:** odwiedzający mylą oferty różnych profili jednej osoby na jednej karcie.
- **Powiązane pojęcia i wpisy:** Odwiedzający, Prowadzący, Profil zawodowy, Wolny termin, R-010
- **Status wpisu:** aktualny

### R-014: Przejazd między miejscami planuje prowadzący

- **Rodzaj:** Decyzja
- **Treść:** Nestumi nie pilnuje czasu przejazdu między przedziałami w różnych miejscach. Prowadzący sam zostawia odstęp w grafiku; jeśli tego nie zrobi, odpowiada za to on.
- **Powód:** prowadzący najlepiej zna swoje dojazdy; brak dodatkowej reguły w systemie.
- **Rozważane alternatywy:** automatyczny czas przejazdu między miejscami.
- **Koszt / konsekwencje:** możliwe rezerwacje „Mokotów do 15:00, Wilanów od 15:00”.
- **Warunek ponownego rozważenia:** prowadzący często anulują rezerwacje, bo nie zdążą dojechać.
- **Powiązane pojęcia i wpisy:** Przedział dostępności, Miejsce spotkania, R-015
- **Status wpisu:** aktualny

### R-015: Przerwa po spotkaniu ustawiana w ofercie

- **Rodzaj:** Decyzja
- **Treść:** Oferta ma czas trwania widoczny dla uczestnika i przerwę po spotkaniu, której uczestnik nie widzi (domyślnie 0). Czas zajętości rezerwacji = czas trwania + przerwa. Reguła kolizji i wolne terminy liczą się z czasu zajętości. Rezerwacja zapisuje także przerwę (R-007).
- **Powód:** prowadzący potrzebuje przerwy między spotkaniami w tym samym przedziale, różnej dla różnych usług (np. terapia 50 + 10, masaż 60 + 15).
- **Rozważane alternatywy:** brak przerw (sztucznie wydłużony czas trwania); jedna przerwa dla profilu lub osoby; rozpoczęcia tylko co ustalony odstęp; ręczne dzielenie przedziałów.
- **Koszt / konsekwencje:** nowe rozróżnienie: czas spotkania a czas zajętości.
- **Warunek ponownego rozważenia:** prowadzący potrzebują różnej przerwy zależnie od miejsca albo pory.
- **Powiązane pojęcia i wpisy:** Czas trwania, Przerwa po spotkaniu, Zajętość, Kolizja, Wolny termin, R-007, R-017
- **Status wpisu:** aktualny

### R-016: Oferty nie da się ograniczyć do wybranego miejsca (luka v1)

- **Rodzaj:** Decyzja — świadomie przyjęta luka
- **Treść:** Oferta profilu jest dostępna w każdym przedziale jego grafiku, którego formy pasują do oferty. Nie można jej ograniczyć do wybranego miejsca lub przedziału.
- **Powód:** prostszy model v1.
- **Rozważane alternatywy:** wybór ofert dostępnych w danym przedziale.
- **Koszt / konsekwencje:** np. terapii par nie da się ograniczyć do większego gabinetu na Wilanowie. Rozszerzenie później polega na dodaniu ograniczenia — istniejące przedziały zachowują znaczenie „wszystkie pasujące oferty”.
- **Warunek ponownego rozważenia:** prowadzący potrzebują ofert dostępnych tylko w wybranych miejscach.
- **Powiązane pojęcia i wpisy:** Oferta, Przedział dostępności, R-011
- **Status wpisu:** aktualny

### R-017: Czy przerwa po ostatnim spotkaniu musi zmieścić się w przedziale

- **Rodzaj:** Otwarte
- **Treść:** Przedział kończy się o 15:00, spotkanie trwa 14:10–15:00, przerwa wypada 15:00–15:10. Wariant „musi”: jedna reguła — cały czas zajętości mieści się w przedziale; ostatnie rozpoczęcie przesuwa się na 14:00. Wariant „nie musi”: lepsze wykorzystanie czasu, ale wyjątek w regule.
- **Czego brakuje do decyzji:** wyboru wariantu; wracamy przy regułach w kroku 3.
- **Powiązane pojęcia i wpisy:** Przerwa po spotkaniu, Przedział dostępności, Wolny termin, R-015
- **Status wpisu:** zastąpiony przez R-021

### R-018: Przedział dostępności od chwili do chwili, także przez północ

- **Rodzaj:** Decyzja
- **Treść:** Przedział dostępności to odcinek od chwili rozpoczęcia do chwili zakończenia i może przechodzić przez północ (np. 22:00–05:00). „Dzień” nie występuje w regułach — służy tylko do wyświetlania (każdy widzi godziny w swojej strefie) i do kopiowania grafiku, gdzie liczy się dzień w strefie prowadzącego.
- **Powód:** północ zależy od strefy czasowej patrzącego — spotkanie 23:30–01:00 w Polsce to 17:30–19:00 jednego dnia w Nowym Jorku. Reguła „spotkanie nie przechodzi przez północ” nie miałaby jednego znaczenia.
- **Rozważane alternatywy:** podział przedziału o północy (spotkania przez północ niemożliwe); podział z sąsiednimi przedziałami o tym samym miejscu i formach traktowanymi jako ciągłe.
- **Koszt / konsekwencje:** kopiowanie grafiku musi ustalić dzień w strefie prowadzącego; przy zmianie czasu skopiowany przedział nocny może trwać godzinę dłużej lub krócej — rozstrzygnięte w R-070.
- **Warunek ponownego rozważenia:** brak przewidywanego — podstawowa decyzja modelu; wraca razem ze strefami czasowymi (R-069).
- **Powiązane pojęcia i wpisy:** Przedział dostępności, Kopiowanie grafiku, Wolny termin, R-011
- **Status wpisu:** aktualny; strefa do wyświetlania i kopiowania — R-069 (czas polski)

### R-019: Krok rozpoczęć ustawiany w ofercie

- **Rodzaj:** Decyzja
- **Treść:** Oferta ma krok rozpoczęć — co ile minut proponujemy możliwe rozpoczęcia spotkania. Domyślnie krok równa się czasowi zajętości (czas trwania + przerwa). Krok wyznacza tylko kandydatów; o tym, czy kandydat jest wolnym terminem, decydują niezmienione reguły (mieszczenie się w przedziale, forma, brak kolizji czasu zajętości).
- **Powód:** czas zajętości różni się między ofertami; prowadzący dostaje elastyczność, a wartość domyślna układa spotkania jedno po drugim bez dziur.
- **Rozważane alternatywy:** stały krok dla całego systemu (np. 15 min); krok zawsze równy czasowi zajętości; rozpoczęcia dopasowane do końca istniejących rezerwacji.
- **Koszt / konsekwencje:** przy różnych ofertach w jednym przedziale mogą powstawać dziury — prowadzący wpływa na nie krokiem. Krok większy niż czas zajętości działa jak dodatkowa przerwa — drugi sposób na przerwę, warto to pokazać prowadzącemu.
- **Warunek ponownego rozważenia:** prowadzący nie rozumieją kroku albo przez niego powstają dziury w grafiku.
- **Powiązane pojęcia i wpisy:** Krok rozpoczęć, Wolny termin, Czas trwania, Przerwa po spotkaniu, R-015, R-017
- **Status wpisu:** aktualny; doprecyzowany przez R-056 — domyślny krok przelicza się razem z czasem zajętości

### R-020: Krok rozpoczęć liczony od początku przedziału

- **Rodzaj:** Decyzja
- **Treść:** Kandydaci na wolny termin to początek przedziału i kolejne chwile co krok rozpoczęć oferty (przedział od 12:10, krok 60 → 12:10, 13:10, 14:10).
- **Powód:** działa dla każdego kroku, także nieokrągłego (np. 105 min); prowadzący, który chce okrągłych godzin, ustawia przedział od pełnej godziny.
- **Rozważane alternatywy:** liczenie od pełnych godzin zegara — „ładne” godziny, ale część przedziału przepada, a przy krokach niedzielących godziny kandydaci są nieprzewidywalni.
- **Koszt / konsekwencje:** godziny rozpoczęć zależą od tego, jak prowadzący ustawi początek przedziału.
- **Warunek ponownego rozważenia:** prowadzący chcą „ładnych” godzin rozpoczęć niezależnie od początku przedziału.
- **Powiązane pojęcia i wpisy:** Krok rozpoczęć, Przedział dostępności, Wolny termin, R-019
- **Status wpisu:** aktualny

### R-021: Przerwa po spotkaniu nie musi mieścić się w przedziale

- **Rodzaj:** Decyzja (rozstrzyga R-017)
- **Treść:** W przedziale dostępności musi mieścić się czas spotkania, nie przerwa. Przerwa może wykraczać poza koniec przedziału. Reguła kolizji nadal sprawdza czas zajętości (spotkanie + przerwa), niezależnie od przedziałów.
- **Powód:** przerwa oddziela spotkanie od kolejnego; po ostatnim spotkaniu w przedziale nie ma czego oddzielać.
- **Rozważane alternatywy:** cały czas zajętości mieści się w przedziale — jedna reguła, ale ostatnie rozpoczęcie wypada wcześniej.
- **Koszt / konsekwencje:** przedział 12:00–15:00 przy konsultacji 50 + 10 pozwala na rozpoczęcie o 14:10. Gdy bezpośrednio po nim zaczyna się inny przedział (np. 15:00–18:00 online), rezerwacja na 15:00 zostanie odrzucona przez kolizję z przerwą do 15:10 — przerwa chroni także na granicy przedziałów.
- **Warunek ponownego rozważenia:** prowadzący zgłaszają, że przerwa po ostatnim spotkaniu wypada poza ich czasem pracy.
- **Powiązane pojęcia i wpisy:** Przerwa po spotkaniu, Przedział dostępności, Wolny termin, Kolizja, R-015, R-017
- **Status wpisu:** aktualny

### R-022: W v1 „rezerwacja” bez osobnego pojęcia „spotkanie”

- **Rodzaj:** Decyzja
- **Treść:** W v1 jedna rezerwacja opisuje jedno spotkanie, więc słownik nie ma osobnego pojęcia „spotkanie”. W regułach używamy „rezerwacji”; „spotkanie” zostaje słowem potocznym (np. „czas spotkania”).
- **Powód:** relacja 1:1 w v1; mniej pojęć do pilnowania.
- **Rozważane alternatywy:** osobne pojęcie „spotkanie” już teraz.
- **Koszt / konsekwencje:** przy zajęciach grupowych (jedno spotkanie, wiele rezerwacji) pojęcie trzeba będzie wprowadzić i rozdzielić reguły.
- **Warunek ponownego rozważenia:** zajęcia grupowe albo inny przypadek, w którym jedno spotkanie ma kilka rezerwacji.
- **Powiązane pojęcia i wpisy:** Rezerwacja
- **Status wpisu:** aktualny

### R-023: Nieudana próba rezerwacji niczego nie tworzy

- **Rodzaj:** Decyzja
- **Treść:** Jeśli w chwili złożenia rezerwacji termin nie jest już wolny, Nestumi nie tworzy rezerwacji — ani w stanie „odrzucona”, ani żadnym innym. Uczestnik dostaje informację, że termin jest zajęty.
- **Powód:** nieudana próba to nie ustalenie między dwiema stronami; nikt w v1 nie potrzebuje jej historii, a rezerwacja ma tylko dwa stany (R-064).
- **Rozważane alternatywy:** rezerwacja w stanie „odrzucona”.
- **Koszt / konsekwencje:** brak historii nieudanych prób. Razem z automatycznym potwierdzeniem oznacza, że każda istniejąca rezerwacja powstaje od razu jako potwierdzona — do sprawdzenia przy cyklu życia rezerwacji (krok 4).
- **Warunek ponownego rozważenia:** potrzeba analizy nieudanych prób albo ręczna akceptacja prowadzącego.
- **Powiązane pojęcia i wpisy:** Rezerwacja, Złożenie rezerwacji, Potwierdzenie, R-003
- **Status wpisu:** aktualny

### R-024: Brak przerwy przed spotkaniem

- **Rodzaj:** Decyzja
- **Treść:** Oferta ma tylko przerwę po spotkaniu (R-015). Przerwy przed spotkaniem nie ma.
- **Powód:** przerwa po spotkaniu wystarcza, żeby oddzielić dwa spotkania; czas na przygotowanie przed pierwszym daje początek przedziału. Jedno pole mniej i jedna reguła zajętości.
- **Rozważane alternatywy:** przerwa przed i po spotkaniu, ustawiane osobno w ofercie.
- **Koszt / konsekwencje:** czas na przygotowanie przed pierwszym spotkaniem w przedziale prowadzący zapewnia, ustawiając początek przedziału; między spotkaniami wystarcza przerwa po poprzednim.
- **Warunek ponownego rozważenia:** usługi wymagające przygotowania tuż przed spotkaniem, którego nie da się zapewnić przerwą po poprzednim.
- **Powiązane pojęcia i wpisy:** Przerwa po spotkaniu, R-015, R-021
- **Status wpisu:** aktualny

### R-025: Osoba nie może zarezerwować własnej oferty

- **Rodzaj:** Decyzja
- **Treść:** Uczestnik rezerwacji nie może być prowadzącym tej samej oferty.
- **Powód:** rezerwacja to ustalenie między dwiema osobami, więc z samym sobą nie ma sensu; do blokowania czasu służy grafik.
- **Rozważane alternatywy:** pozwolić — np. jako sposób blokowania sobie czasu.
- **Koszt / konsekwencje:** prowadzący, który chce zablokować czas, robi to przez grafik, nie przez rezerwację.
- **Warunek ponownego rozważenia:** prowadzący muszą rezerwować u siebie w imieniu klienta bez konta.
- **Powiązane pojęcia i wpisy:** Uczestnik, Prowadzący, Rezerwacja
- **Status wpisu:** aktualny

### R-026: Rejestracja w v1, bez weryfikacji e-maila i resetu hasła

- **Rodzaj:** Decyzja
- **Treść:** W v1 osoba zakłada konto przez rejestrację: e-mail i hasło. E-mail jest unikalny. Nie ma weryfikacji e-maila ani resetu hasła — świadoma luka do czasu pojawienia się kanału e-mail. Konta testowe nadal tworzy seeder.
- **Powód:** aplikacja kompletna bez ręcznego zakładania kont; materiał do etapu 6 (hasła, walidacja, sesje) oraz etapów 4 i 7 (unikalność e-maila przy równoczesnych rejestracjach).
- **Rozważane alternatywy:** tylko przygotowane konta testowe; pełna rejestracja z weryfikacją e-maila i resetem hasła.
- **Koszt / konsekwencje:** zapomniane hasło oznacza utratę dostępu do konta; nieprawdziwy e-mail nie jest wykrywany.
- **Warunek ponownego rozważenia:** pojawienie się kanału e-mail (rozszerzenie z R-008).
- **Powiązane pojęcia i wpisy:** Osoba, R-002, R-008, R-027
- **Status wpisu:** aktualny

### R-027: Każda zarejestrowana osoba może rezerwować i zostać prowadzącym

- **Rodzaj:** Decyzja
- **Treść:** Każda zarejestrowana osoba może rezerwować. Prowadzącym zostaje, zakładając profil zawodowy — bez osobnego typu konta i bez akceptacji przez kogokolwiek. Może też publikować oferty bez akceptacji.
- **Powód:** zgodne z modelem „osoba ma jedno konto i może być uczestnikiem i prowadzącym”; projekt edukacyjny.
- **Rozważane alternatywy:** osobny typ konta prowadzącego; akceptacja profilu lub oferty przez administratora.
- **Koszt / konsekwencje:** osoba bez kwalifikacji może opublikować np. „konsultację psychiatryczną”. W v1 ryzyko przyjęte świadomie, bez weryfikacji (R-029).
- **Warunek ponownego rozważenia:** rzeczywiste użycie platformy albo wprowadzenie weryfikacji kwalifikacji.
- **Powiązane pojęcia i wpisy:** Osoba, Prowadzący, Profil zawodowy, R-010, R-026
- **Status wpisu:** aktualny

### R-028: Anonimowy odwiedzający należy do obszaru dostępu i kont

- **Rodzaj:** Założenie (do sprawdzenia w kroku 6)
- **Treść:** Pojęcie „anonimowy odwiedzający” istnieje w obszarze dostępu i kont: opisuje, czego nie wolno bez zalogowania. Katalog pokazuje publiczne informacje wszystkim tak samo, więc nie musi wiedzieć, kto patrzy. Rezerwacja zawsze ma zalogowaną osobę.
- **Powód:** rezerwacja powstaje dopiero przy złożeniu, a to wymaga konta (R-002, R-003, R-023) — w obszarze rezerwacji odwiedzający się nie pojawia.
- **Rozważane alternatywy:** obszar rezerwacji; katalog.
- **Koszt / konsekwencje:** założenie przestaje działać, jeśli katalog zacznie pokazywać zalogowanym coś więcej niż anonimowym albo jeśli wybór terminu sprzed logowania stanie się czymś trwałym w rezerwacji (R-005).
- **Warunek ponownego rozważenia:** krok 6; różne widoki katalogu dla zalogowanych i anonimowych; rozstrzygnięcie R-005.
- **Powiązane pojęcia i wpisy:** Anonimowy odwiedzający, R-001, R-002, R-004, R-005
- **Status wpisu:** aktualny

### R-029: Brak weryfikacji kwalifikacji w v1

- **Rodzaj:** Decyzja
- **Treść:** W v1 platforma nie weryfikuje tożsamości ani kwalifikacji prowadzącego. Profesja i kwalifikacje są tylko deklarowane przez prowadzącego w profilu zawodowym. Ryzyko mylącego charakteru oferty jest przyjęte świadomie.
- **Powód:** projekt edukacyjny z fikcyjnymi danymi; brak roli administratora; dla większości profesji (np. psychoterapeuta, instruktor jogi) nie istnieje publiczny rejestr do automatycznego sprawdzenia.
- **Rozważane alternatywy:** oświadczenie w regulaminie; jawne oznaczenie „kwalifikacje deklarowane, niesprawdzone”; numer z rejestru zawodu do samodzielnego sprawdzenia przez uczestnika; automatyczne sprawdzenie w rejestrze; ręczna weryfikacja dokumentów przez administratora; weryfikacja tożsamości.
- **Koszt / konsekwencje:** osoba bez kwalifikacji może opublikować ofertę wyglądającą na profesjonalną pomoc w zdrowiu psychicznym. Późniejsze dodanie weryfikacji jest zmianą przyrostową: istniejące profile stają się po prostu „niezweryfikowane”.
- **Warunek ponownego rozważenia:** rzeczywiste użycie platformy z prawdziwymi prowadzącymi; wprowadzenie roli administratora.
- **Powiązane pojęcia i wpisy:** Profil zawodowy, Profesja, Charakter usługi, R-027
- **Status wpisu:** aktualny

### R-030: Charakter oferty wynika z rodzaju usługi

- **Rodzaj:** Decyzja (uproszczony wariant D)
- **Treść:** Każdy rodzaj usługi ma na stałe przypisany charakter usługi, a oferta bierze charakter ze swojego rodzaju. Rodzaje ze zdrowia psychicznego może wybrać tylko profesja ze zdrowia psychicznego. Rodzaje z dobrostanu może wybrać każda profesja.
- **Powód:** charakter oferty wynika z tego, czym jest usługa, a nie z tego, kto ją prowadzi — psycholog prowadzący medytację nie oznaczy jej jako zdrowia psychicznego. Przy braku weryfikacji kwalifikacji (R-029) blokuje najgroźniejsze przekłamanie: dobrostan udający pomoc psychologiczną.
- **Rozważane alternatywy:** A — charakter z profesji (medytacja psychologa wychodzi jako zdrowie psychiczne); B — swobodny wybór przy ofercie (instruktor jogi może oznaczyć ofertę jako zdrowie psychiczne); C — profesja wyznacza górną granicę, prowadzący wybiera (pozwala na dobry wybór, ale go nie wymusza); pełne D z tabelą „profesja → dozwolone rodzaje” (więcej do utrzymania).
- **Koszt / konsekwencje:** poprawność zależy od listy rodzajów — medytacja jako część terapii wymaga osobnego rodzaju ze zdrowia psychicznego (np. MBCT, trening relaksacyjny w terapii). Profil ze zdrowia psychicznego może mieć oferty dobrostanowe, więc mogą one dzielić przedział z konsultacjami (doprecyzowanie R-010). Profesja nadal ma przypisany charakter.
- **Warunek ponownego rozważenia:** usługi, których charakteru nie da się ustalić z samego rodzaju; potrzeba ograniczenia rodzajów do konkretnych profesji (pełne D).
- **Powiązane pojęcia i wpisy:** Charakter usługi, Rodzaj usługi, Profesja, Oferta, R-010, R-029, R-031
- **Status wpisu:** aktualny; zaostrzony przez R-032 — rodzaje ze zdrowia psychicznego wymagają konkretnej profesji

### R-031: Zamknięte listy rodzajów usług i profesji tworzone przez seeder

- **Rodzaj:** Decyzja
- **Treść:** Rodzaj usługi i profesję wybiera się z zamkniętych list. Prowadzący nie dopisuje własnego rodzaju ani profesji. W v1 obie listy tworzy seeder.
- **Powód:** wymagane przez R-030 i R-032 — charakter musi być przypisany do każdego rodzaju i profesji z góry, a rodzaje ze zdrowia psychicznego wskazują wymaganą profesję; w v1 nie ma roli administratora.
- **Rozważane alternatywy:** rodzaj lub profesja wpisywane swobodnie przez prowadzącego; listy z możliwością dopisania własnej pozycji.
- **Koszt / konsekwencje:** usługi ani profesji spoza listy nie da się użyć; każda nowa usługa lub profesja wymaga zmiany listy.
- **Warunek ponownego rozważenia:** rola administratora albo prowadzący regularnie nie znajdują swojej usługi lub profesji na liście.
- **Powiązane pojęcia i wpisy:** Rodzaj usługi, Profesja, Charakter usługi, R-030, R-032
- **Status wpisu:** aktualny

### R-032: Rodzaje ze zdrowia psychicznego wymagają konkretnej profesji

- **Rodzaj:** Decyzja
- **Treść:** Każdy rodzaj usługi ze zdrowia psychicznego wymaga konkretnej profesji prowadzącego, np. konsultacja psychologiczna — psycholog; psychoterapia, MBCT — psychoterapeuta; konsultacja psychiatryczna — psychiatra. Rodzaje z dobrostanu może wybrać każda profesja. Dziedziny są rozdzielone na poziomie oferty, nie profilu ani grafiku.
- **Powód:** nie każdy psycholog jest psychoterapeutą, a psychiatra to lekarz — uczestnik musi widzieć, kto naprawdę prowadzi usługę. Wspólny profil i grafik (R-010) zostają, więc psycholożka-psychoterapeutka nadal przyjmuje na obie usługi w jednym przedziale. Przyszła weryfikacja dokumentów może dołączyć się do profesji, a nie do całego profilu.
- **Rozważane alternatywy:** osobny charakter dla psychiatrii albo psychologii (psychiatra-psychoterapeuta potrzebowałby dwóch profili i grafików); jeden profil na profesję (prowadzący musi z góry dzielić czas między grafiki, odrzucone już w R-010); tylko R-030 bez wymagania profesji (psycholog może opublikować psychoterapię).
- **Koszt / konsekwencje:** seeder utrzymuje listę „rodzaj ze zdrowia psychicznego → wymagana profesja”. Reguła wymaga zamkniętej listy profesji (R-031) — dowolnie wpisana „psychoterapeutka” nie zostałaby rozpoznana. Przy deklarowanych profesjach (R-029) nie chroni przed osobą, która wpisze fałszywą profesję.
- **Warunek ponownego rozważenia:** usługa ze zdrowia psychicznego, którą może prowadzić kilka profesji; wprowadzenie weryfikacji dokumentów.
- **Powiązane pojęcia i wpisy:** Rodzaj usługi, Profesja, Charakter usługi, Profil zawodowy, R-010, R-029, R-030, R-031, R-033
- **Status wpisu:** aktualny

### R-033: Dwie wartości charakteru usługi

- **Rodzaj:** Decyzja
- **Treść:** Charakter usługi ma dwie wartości: zdrowie psychiczne i dobrostan. Psychiatrię, psychologię i psychoterapię rozróżniają rodzaj usługi i profesja (R-032), nie charakter.
- **Powód:** charakter służy do grupowania profesji w profilu i ofert w katalogu; osobne wartości rozdzieliłyby profile i grafiki prowadzących z kilkoma profesjami, np. psychiatry-psychoterapeuty.
- **Rozważane alternatywy:** trzy wartości (psychiatria, psychologia, dobrostan); osobne wartości dla rozwoju osobistego lub usług medycznych.
- **Koszt / konsekwencje:** dodanie wartości później wymaga przypisania części rodzajów do nowego charakteru i ewentualnego podziału profili.
- **Warunek ponownego rozważenia:** reguła, która traktuje jedną z dziedzin inaczej (np. recepty, refundacja); usługa, której nie da się przypisać do żadnej z dwóch wartości.
- **Powiązane pojęcia i wpisy:** Charakter usługi, Profil zawodowy, R-010, R-030, R-032
- **Status wpisu:** aktualny

### R-034: Link do spotkania online w rezerwacji

- **Rodzaj:** Decyzja
- **Treść:** Rezerwacja w formie online ma link do spotkania, który prowadzący wkleja ręcznie po złożeniu rezerwacji; system go nie generuje. Prowadzący może link zmienić, a rezerwacja zawsze pokazuje aktualny link — link nie jest warunkiem zapisanym w chwili złożenia (odstępstwo od R-007). Link widzą tylko prowadzący i uczestnik tej rezerwacji, dopóki rezerwacja nie jest anulowana.
- **Powód:** osobny pokój dla każdego spotkania — osoba, która znała link z wcześniejszej rezerwacji, nie wejdzie na cudze spotkanie; ważne przy terapii.
- **Rozważane alternatywy:** stały link w profilu; link w ofercie; link w przedziale dostępności (wszystkie dają ten sam link wielu uczestnikom); automatyczne tworzenie spotkania przez integrację (poza v1 — zewnętrzny kalendarz).
- **Koszt / konsekwencje:** rezerwacja online powstaje bez linku i jest go pozbawiona, dopóki prowadzący go nie doda — kiedy prowadzący ma to zrobić i co, jeśli linku brak w chwili spotkania, otwarte (krok 2). Dodanie i zmiana linku to kandydaci na zdarzenia wywołujące powiadomienie (krok 3). Brak linku nie jest osobnym stanem rezerwacji — do sprawdzenia w kroku 4.
- **Warunek ponownego rozważenia:** prowadzący regularnie zapominają dodać link; integracja z narzędziem do spotkań online.
- **Powiązane pojęcia i wpisy:** Link do spotkania, Forma spotkania, Rezerwacja, Powiadomienie, R-007, R-011
- **Status wpisu:** zastąpiony przez R-039

### R-035: Styk rezerwacji nie jest kolizją

- **Rodzaj:** Decyzja
- **Treść:** Rezerwacja zaczynająca się dokładnie w chwili zakończenia czasu zajętości innej rezerwacji tego samego prowadzącego nie koliduje z nią. Przykład: terapia 12:00–12:50 z przerwą 10 min zajmuje prowadzącego do 13:00; inna terapia od 13:00 jest dozwolona, od 12:59 — nie.
- **Powód:** prowadzący może ustawić spotkania jedno po drugim, a odstęp między nimi wyznacza przerwa po spotkaniu (R-015), nie ukryta reguła.
- **Rozważane alternatywy:** zakaz styku — wymuszałby niewidoczny odstęp nawet przy przerwie 0.
- **Koszt / konsekwencje:** czas zajętości liczy się od chwili rozpoczęcia włącznie do chwili zakończenia wyłącznie. Czas przejazdu przy styku spotkań w różnych miejscach planuje prowadzący (R-014).
- **Warunek ponownego rozważenia:** prowadzący oczekują minimalnego odstępu niezależnego od przerwy w ofercie.
- **Powiązane pojęcia i wpisy:** Kolizja, Zajętość, Przerwa po spotkaniu, R-014, R-015
- **Status wpisu:** aktualny

### R-036: Zajętość obejmuje rezerwacje w obu rolach

- **Rodzaj:** Decyzja
- **Treść:** Zajętość osoby to wszystkie jej aktywne rezerwacje: jako prowadzącej (czas trwania + przerwa po spotkaniu) i jako uczestniczki (sam czas trwania — przerwa należy do prowadzącego). Nowa rezerwacja, w dowolnej roli, nie może kolidować z zajętością żadnej ze swoich osób. Przedział dostępności może nachodzić na rezerwację osoby jako uczestniczki; ten czas po prostu nie daje wolnych terminów. Przykład: Anna jest na masażu u Marka 10:00–11:00 — Kasia nie zarezerwuje u niej konsultacji na 10:30, a Anna nie zapisze się na inne spotkanie o 10:30.
- **Powód:** osoba nie może być w dwóch miejscach naraz, niezależnie od roli; jedna reguła zamyka też przypadek, gdy przedział zostanie dodany lub skopiowany po rezerwacji jako uczestniczka.
- **Rozważane alternatywy:** zajętość tylko z rezerwacji jako prowadzącej (osoba sama pilnuje grafiku); zakaz rezerwacji jako uczestniczka w czasie własnego przedziału dostępności (propozycja Klaudii — surowsza, wymaga drugiej reguły i blokuje osoby z szerokim grafikiem); odrzucenie dodania lub skopiowania przedziału nachodzącego na rezerwację jako uczestniczka.
- **Koszt / konsekwencje:** zajętość przestaje być pojęciem tylko prowadzącego. Uczestnik nie widzi powodu niedostępności terminu, co chroni prywatność prowadzącej. Uczestnik nie zarezerwuje dwóch spotkań w tym samym czasie.
- **Warunek ponownego rozważenia:** prowadzący chcą, by grafik był wiążącą obietnicą dostępności; spotkania grupowe lub z wieloma uczestnikami.
- **Powiązane pojęcia i wpisy:** Zajętość, Kolizja, Wolny termin, Przedział dostępności, R-010, R-012, R-015, R-027, R-035
- **Status wpisu:** aktualny

### R-037: Termin przestał być wolny przed złożeniem rezerwacji

- **Rodzaj:** Decyzja
- **Treść:** Jeśli w chwili złożenia rezerwacji wybrany termin nie jest już wolnym terminem, rezerwacja nie powstaje (R-023). Gdy powodem jest kolizja z inną rezerwacją samego uczestnika, widzi on informację, że ma już wtedy rezerwację. W pozostałych przypadkach widzi informację, że termin nie jest już dostępny. W obu przypadkach dostaje przycisk powrotu do wybierania terminu; system nie podsuwa konkretnych terminów. Przykład: Kasia czyta podsumowanie terminu u Ewy we wtorek 12:00, w tym czasie Tomek rezerwuje ten termin — Kasia po kliknięciu „Zarezerwuj” dostaje odmowę i przycisk wyboru innego terminu.
- **Powód:** v1 bez płatności ma krótki krok między wyborem a złożeniem, a spór dwóch osób o jeden termin u jednego prowadzącego jest rzadki. Informacja o własnej kolizji dotyczy danych uczestnika, więc niczego nie zdradza o prowadzącym.
- **Rozważane alternatywy:** czasowe wstrzymanie terminu, np. na 10 minut (odłożone do `docs/brainstorming.md`, 5.2 — nie zastępuje odmowy, bo wstrzymanie może wygasnąć); podsuwanie najbliższych wolnych terminów tej samej oferty; jeden komunikat dla wszystkich powodów.
- **Koszt / konsekwencje:** komunikat ogólny nie mówi „ktoś zarezerwował”, bo termin może przestać być wolny także przez rezerwację prowadzącej jako uczestniczki (R-036), usunięcie przedziału lub wycofanie oferty. Równoczesne kliknięcie dwóch osób rozstrzyga reguła, że powstaje co najwyżej jedna rezerwacja — sposób zapewnienia tego to etap 7.
- **Warunek ponownego rozważenia:** płatność online lub dłuższy formularz przed złożeniem rezerwacji.
- **Powiązane pojęcia i wpisy:** Złożenie rezerwacji, Wolny termin, Kolizja, Zajętość, R-003, R-023, R-028, R-036, R-049
- **Status wpisu:** aktualny; doprecyzowany przez R-049 (usunięta forma, gdy ten sam czas jest wolny w innej formie) i R-051 (wycofana oferta) — w tych przypadkach uczestnik widzi osobną informację

### R-038: Powiadomienia poza v1

- **Rodzaj:** Decyzja — zmiana zakresu, zastępuje R-008
- **Treść:** W v1 nie ma powiadomień w aplikacji. Uczestnik i prowadzący dowiadują się o zmianach, np. o anulowaniu przez drugą stronę, z listy swoich rezerwacji.
- **Powód:** w etapach 6–8 powiadomienia to głównie dodatkowy zapis i odczyt, bez nowego materiału. Pełną wartość do nauki dają w etapach 11 (zdarzenie rozsyłane do niezależnych odbiorców, transactional outbox), 16 (aktualizacje na żywo) i 17 (Web Push). Odciąża v1, które i tak nie mieści się w etapie 6 (`6-8-roadmap.md`).
- **Rozważane alternatywy:** powiadomienia w aplikacji w v1 (R-008).
- **Koszt / konsekwencje:** uczestnik dowie się o anulowaniu przez prowadzącego dopiero, gdy zajrzy na listę rezerwacji — dotyczy też przeprowadzki (R-009). Świadomie przyjęte, bo projekt nie ma prawdziwych użytkowników. Czy lista pokazuje, kto anulował, pozostaje otwarte (kroki 3–4).
- **Warunek ponownego rozważenia:** etap 11 — powiadomienie jako odbiorca zdarzenia; najpierw zwykły zapis, potem przeniesienie do workera.
- **Powiązane pojęcia i wpisy:** Powiadomienie, Anulowanie, R-008, R-009, R-039
- **Status wpisu:** aktualny

### R-039: Link do spotkania online poza v1

- **Rodzaj:** Decyzja — zastępuje R-034
- **Treść:** W v1 aplikacja nie przekazuje linku do spotkania online. Rezerwacja w formie online nie daje uczestnikowi w aplikacji żadnej drogi do linku — świadoma luka v1.
- **Powód:** link był wyjątkiem od R-007 (zmienia się po złożeniu rezerwacji), otwierał pytanie o brak linku w chwili spotkania i dokładał zdarzenia do powiadomień, których w v1 nie ma (R-038). Uprawnienia do danych rezerwacji ćwiczę i tak przy anulowaniu.
- **Rozważane alternatywy:** link w rezerwacji wklejany przez prowadzącego (R-034).
- **Koszt / konsekwencje:** forma online w v1 jest tylko deklaracją sposobu spotkania. Powrót do R-034 to dodanie nowej informacji do rezerwacji, bez zmiany istniejących danych.
- **Warunek ponownego rozważenia:** powrót powiadomień (R-038); integracja z narzędziem do spotkań online (`docs/brainstorming.md`, 5.6); prawdziwi użytkownicy.
- **Powiązane pojęcia i wpisy:** Link do spotkania, Forma spotkania, R-007, R-034, R-038
- **Status wpisu:** aktualny

### R-040: Opublikowana oferta bez wolnych terminów jest widoczna w katalogu

- **Rodzaj:** Decyzja
- **Treść:** Opublikowana oferta jest widoczna w katalogu także wtedy, gdy nie ma żadnego wolnego terminu. Odwiedzający może ją otworzyć, ale nie ma czego wybrać (UC-3, rozszerzenie w kroku 2).
- **Powód:** odwiedzający wie, że prowadzący ma taką usługę, nawet jeśli teraz nie ma terminów.
- **Rozważane alternatywy:** ukrywanie ofert bez wolnych terminów.
- **Koszt / konsekwencje:** prowadzący, który przestał ustawiać grafik, zostaje w katalogu z ofertami bez terminów; filtr po dacie lub terminie, jeśli powstanie, i tak takich ofert nie pokaże.
- **Warunek ponownego rozważenia:** katalog zapełnia się ofertami bez terminów.
- **Powiązane pojęcia i wpisy:** Oferta, Wolny termin, R-006, R-013
- **Status wpisu:** aktualny

### R-041: Anulowanie przez prowadzącego zwalnia czas tak samo jak przez uczestnika

- **Rodzaj:** Decyzja
- **Treść:** Niezależnie od tego, kto anuluje rezerwację, czas spotkania razem z przerwą przestaje być zajęty dla obu osób. Wolne terminy prowadzącego pojawiają się znowu tam, gdzie nadal istnieje przedział dostępności. Anulowanie przez uczestnika i przez prowadzącego to jeden przypadek użycia (UC-4).
- **Powód:** skutek anulowania zależy od ról w rezerwacji, a nie od tego, kto anulował — kroki i wynik są takie same.
- **Rozważane alternatywy:** anulowanie przez prowadzącego nie zwalnia terminu; dwa osobne przypadki użycia.
- **Koszt / konsekwencje:** prowadzący, który anuluje, bo nie może prowadzić (np. choroba), musi osobno usunąć przedział dostępności (UC-12) — inaczej termin od razu wraca jako wolny i ktoś może go zarezerwować.
- **Warunek ponownego rozważenia:** prowadzący często dostają nowe rezerwacje na czas, który właśnie odwołali.
- **Powiązane pojęcia i wpisy:** Anulowanie, Zajętość, Przedział dostępności, R-009, R-036
- **Status wpisu:** aktualny

### R-042: Anulowanie jest nieodwracalne

- **Rodzaj:** Decyzja
- **Treść:** Anulowanej rezerwacji nie da się przywrócić. Przed anulowaniem system pokazuje szczegóły rezerwacji (data, godzina, oferta, druga osoba) i prosi o zatwierdzenie (UC-4).
- **Powód:** prostota v1 — przywrócenie wymagałoby ponownego sprawdzenia, czy czas jest nadal wolny, czyli w praktyce nowej rezerwacji.
- **Rozważane alternatywy:** cofnięcie anulowania przez krótki czas po nim.
- **Koszt / konsekwencje:** pomyłka kosztuje: uczestnik może zarezerwować ponownie (UC-3), ale termin mógł już zająć ktoś inny. Jedyną ochroną jest potwierdzenie ze szczegółami.
- **Warunek ponownego rozważenia:** osoby często anulują nie tę rezerwację.
- **Powiązane pojęcia i wpisy:** Anulowanie, Rezerwacja, R-043
- **Status wpisu:** aktualny

### R-043: Anulować można do rozpoczęcia spotkania

- **Rodzaj:** Decyzja
- **Treść:** Uczestnik i prowadzący mogą anulować aktywną rezerwację do chwili rozpoczęcia spotkania. Po rozpoczęciu anulowanie nie jest możliwe (UC-4, warunek wstępny).
- **Powód:** najprostsza granica, ta sama dla obu ról.
- **Rozważane alternatywy:** minimalne wyprzedzenie dla uczestnika (np. 24 h); różne granice dla uczestnika i prowadzącego.
- **Koszt / konsekwencje:** uczestnik może anulować minutę przed spotkaniem, a prowadzący traci ten czas, bo nikt go już nie zarezerwuje. Spotkanie może się zacząć w trakcie anulowania (otwarta lista o 9:59, zatwierdzenie o 10:01) — potrzebne rozszerzenie w UC-4.
- **Warunek ponownego rozważenia:** prowadzący tracą dużo czasu przez anulowania tuż przed spotkaniem.
- **Powiązane pojęcia i wpisy:** Anulowanie, Rezerwacja, R-041, R-042
- **Status wpisu:** aktualny

### R-044: Dodawanie przedziałów — wszystkie albo żaden

- **Rodzaj:** Decyzja
- **Treść:** Gdy prowadzący dodaje kilka przedziałów dostępności naraz, a choć jeden jest niepoprawny, system nie zapisuje żadnego. Wpisane przedziały nie znikają: system pokazuje, który jest niepoprawny i dlaczego, a prowadzący poprawia go i zapisuje ponownie (UC-11).
- **Powód:** stan jest zawsze jasny — zapisane wszystko albo nic. Przy częściowym zapisie ponowne wysłanie całego formularza zderzyłoby poprawne przedziały z ich już zapisanymi kopiami.
- **Rozważane alternatywy:** zapisać poprawne, odrzucić tylko niepoprawne.
- **Koszt / konsekwencje:** jedna pomyłka blokuje zapis całego tygodnia, dopóki prowadzący jej nie poprawi.
- **Warunek ponownego rozważenia:** prowadzący dodają naraz bardzo dużo przedziałów i często utykają na pojedynczych błędach.
- **Powiązane pojęcia i wpisy:** Przedział dostępności, Grafik, R-012, R-045
- **Status wpisu:** aktualny

### R-045: Odrzucany jest tylko przedział w całości w przeszłości

- **Rodzaj:** Decyzja
- **Treść:** System odrzuca przedział dostępności, który kończy się przed chwilą zapisu. Przedział, który zaczął się w przeszłości, ale jeszcze trwa (np. dziś 8:00–17:00 dodany o 10:00), jest przyjmowany (UC-11).
- **Powód:** część w przeszłości i tak nie daje wolnych terminów; ścisła reguła odrzucałaby przedziały poprawne w chwili wpisywania (formularz otwarty o 9:58, zapis o 10:01).
- **Rozważane alternatywy:** odrzucać każdy przedział, który zaczyna się w przeszłości.
- **Koszt / konsekwencje:** w grafiku zostają przedziały z częścią w przeszłości. Część w przeszłości nie daje wolnych terminów, bo wolny termin zaczyna się w przyszłości (definicja Wolnego terminu w słowniku).
- **Warunek ponownego rozważenia:** pojawi się potrzeba wpisywania historii, np. przeniesienia starego grafiku.
- **Powiązane pojęcia i wpisy:** Przedział dostępności, Wolny termin, R-018, R-044
- **Status wpisu:** aktualny

### R-046: Katalog pokazuje wolne terminy niezależnie od zajętości oglądającego

- **Rodzaj:** Decyzja
- **Treść:** Wolne terminy w katalogu są takie same dla wszystkich oglądających — zalogowanych i anonimowych. Katalog nie ukrywa terminów, które kolidują z zajętością oglądającej osoby; kolizję wykrywa sprawdzenie przy składaniu rezerwacji (UC-3, krok 5, rozszerzenie 5b).
- **Powód:** wolny termin wynika z oferty, grafiku i zajętości prowadzącego, nie oglądającego — definicja ze słownika zostaje bez zmian. Prostsze: jedna lista wolnych terminów zamiast osobnej dla każdej osoby.
- **Rozważane alternatywy:** ukrywanie kolidujących terminów przed zalogowaną osobą; pokazywanie ich z oznaczeniem „masz wtedy inną rezerwację” (decyzja o interfejsie, na później).
- **Koszt / konsekwencje:** osoba może wybrać termin, którego nie zarezerwuje, i dowiedzieć się o tym dopiero przy składaniu rezerwacji.
- **Warunek ponownego rozważenia:** osoby często trafiają na odmowę z powodu własnej kolizji.
- **Powiązane pojęcia i wpisy:** Wolny termin, Zajętość, Kolizja, R-028, R-036, R-037
- **Status wpisu:** aktualny

### R-047: Zmiana widocznych warunków oferty przed złożeniem rezerwacji

- **Rodzaj:** Decyzja
- **Treść:** Jeśli między podsumowaniem a złożeniem rezerwacji zmienił się którykolwiek warunek oferty widoczny dla uczestnika w podsumowaniu (np. czas trwania, cena, forma, opis), rezerwacja nie powstaje (R-023). Uczestnik widzi informację, że warunki oferty się zmieniły, i wraca do wybierania terminu. Zmiana warunków niewidocznych dla uczestnika (przerwa po spotkaniu, krok rozpoczęć) nie powoduje odmowy; jeśli przez nią termin przestał być wolny, obowiązuje R-037. Przykład: Ola czyta podsumowanie jogi u Anny (60 min), Anna zmienia czas trwania na 90 min — Ola po kliknięciu „Zarezerwuj” dostaje odmowę.
- **Powód:** uczestnik nie dostaje rezerwacji na warunkach, których nie widział; prowadzący nie dostaje rezerwacji na warunkach, które właśnie zmienił. Spójne z R-003 i R-037 — wszystko sprawdzane w chwili złożenia.
- **Rozważane alternatywy:** rezerwacja na warunkach z chwili złożenia bez informacji (uczestnik nie wie o zmianie); rezerwacja na warunkach z podsumowania (wymaga przechowywania starych wersji oferty, prowadzący dostaje warunki, które zmienił).
- **Koszt / konsekwencje:** kolejny powód odmowy przy złożeniu i kolejny komunikat; system musi wiedzieć, jakie warunki uczestnik widział w podsumowaniu (sposób — etap 7). powrót do wybierania terminu, a nie do podsumowania, bo po zmianie czasu trwania wybrany termin może nie być już wolnym terminem.
- **Warunek ponownego rozważenia:** częste edycje ofert powodujące wiele odmów.
- **Powiązane pojęcia i wpisy:** Złożenie rezerwacji, Oferta, Czas trwania, Cena, R-003, R-007, R-023, R-037
- **Status wpisu:** aktualny

### R-048: Grafik profilu ustawia tylko jego właściciel

- **Rodzaj:** Decyzja
- **Treść:** Grafik profilu zawodowego ustawia tylko osoba, do której należy ten profil (UC-11). Próba dodania przedziału do grafiku cudzego profilu jest odrzucana.
- **Powód:** grafik określa, kiedy prowadzący pracuje, i zobowiązuje go wobec uczestników — może o tym decydować tylko on.
- **Rozważane alternatywy:** osoba upoważniona przez prowadzącego, np. recepcja gabinetu (poza v1).
- **Koszt / konsekwencje:** prowadzący nie może przekazać ustawiania grafiku innej osobie, np. recepcji; robi to sam (poza v1).
- **Warunek ponownego rozważenia:** prowadzący chcą przekazać grafik recepcji albo asystentowi.
- **Powiązane pojęcia i wpisy:** Grafik, Profil zawodowy, Przedział dostępności, Prowadzący, R-011, R-027
- **Status wpisu:** aktualny

### R-049: Forma wybranego terminu przestała być możliwa przed złożeniem rezerwacji

- **Rodzaj:** Decyzja
- **Treść:** Jeśli między podsumowaniem a złożeniem rezerwacji prowadzący usunął z przedziału dostępności formę wybraną przez uczestnika, a ten sam czas jest nadal wolnym terminem w innej formie, rezerwacja nie powstaje (R-023). Uczestnik widzi informację, że wybrana forma nie jest już możliwa w tym terminie, i wraca do wybierania terminu; inną formę wybiera sam. Jeśli w tym czasie nie zostaje żadna forma pasująca do oferty, obowiązuje R-037 („termin nie jest już dostępny”). Przykład: Ola czyta podsumowanie wt 12:00 online u Anny, Anna zostawia w tym przedziale tylko formę stacjonarną — Ola dostaje odmowę z informacją o zmianie formy i wraca do wyboru terminu, gdzie wt 12:00 jest już tylko stacjonarnie.
- **Powód:** uczestnik nie odróżnia formy przedziału od formy oferty, a zmianę formy oferty obsługuje już R-047; ogólne „termin nie jest już dostępny” myli, bo wt 12:00 nadal jest na liście. Forma stacjonarna oznacza inne miejsce, więc system nie wybiera jej za uczestnika.
- **Rozważane alternatywy:** komunikat z R-037 („termin nie jest już dostępny”); komunikat z R-047 („warunki oferty się zmieniły”); powrót do podsumowania z automatycznie wybraną inną formą.
- **Koszt / konsekwencje:** kolejny powód odmowy i kolejny komunikat przy złożeniu; system musi wiedzieć, jaką formę uczestnik wybrał. Gdy naraz zachodzi kilka powodów odmowy, potrzebna jest kolejność komunikatów (pytanie „dwa naraz” w „Do rozstrzygnięcia”).
- **Warunek ponownego rozważenia:** uczestnicy często wracają do wyboru terminu z tego powodu — wtedy rozważyć automatyczny wybór innej formy.
- **Powiązane pojęcia i wpisy:** Forma spotkania, Przedział dostępności, Wolny termin, Złożenie rezerwacji, R-011, R-023, R-037, R-047
- **Status wpisu:** aktualny

### R-050: Wycofanie oferty nie zmienia istniejących rezerwacji

- **Rodzaj:** Decyzja
- **Treść:** Gdy prowadzący wycofuje opublikowaną ofertę (UC-10), istniejące rezerwacje w tej ofercie zostają bez zmian, a kolejnych rezerwacji na tę ofertę nie da się złożyć.
- **Powód:** rezerwacja jest zobowiązaniem obu stron, a każda zmiana istniejącej rezerwacji to osobna, świadoma czynność, nie skutek zmiany oferty — tak samo jak przy edycji (R-007). Prowadzący, który chce odwołać spotkania, anuluje je (UC-4).
- **Rozważane alternatywy:** wycofanie anuluje wszystkie przyszłe rezerwacje oferty; wycofanie niemożliwe, dopóki oferta ma przyszłe rezerwacje.
- **Koszt / konsekwencje:** uczestnik ma rezerwację na ofertę, której nie ma już w katalogu; jej szczegóły pochodzą z warunków zapisanych w rezerwacji (R-007). Prowadzący, który kończy działalność, musi osobno anulować rezerwacje i usunąć przedziały (R-041). Stany oferty (szkic, opublikowana, wycofana) — cykl życia w kroku 4.
- **Warunek ponownego rozważenia:** prowadzący chcą przy wycofaniu anulować wszystkie rezerwacje oferty naraz (por. R-059).
- **Powiązane pojęcia i wpisy:** Oferta, Rezerwacja, Anulowanie, R-006, R-007, R-041
- **Status wpisu:** aktualny

### R-051: Oferta wycofana przed złożeniem rezerwacji

- **Rodzaj:** Decyzja
- **Treść:** Jeśli między podsumowaniem a złożeniem rezerwacji prowadzący wycofał ofertę, rezerwacja nie powstaje (R-023). Uczestnik widzi informację, że oferta została wycofana, i może wrócić do katalogu z filtrami, których używał (lista może być pusta). Gdy nie używał filtrów (np. przyszedł z linku), wraca do całego katalogu. Filtry są pamiętane także po zalogowaniu w trakcie (rozszerza R-005). Przykład: Ola czyta podsumowanie jogi u Anny na wt 12:00, w tym czasie Anna wycofuje ofertę — Ola po złożeniu rezerwacji dostaje odmowę z informacją o wycofaniu i wraca do katalogu z filtrem „joga online”.
- **Powód:** oferty nie ma już w katalogu, więc powrót do wyboru terminu tej oferty (jak w R-037) prowadziłby donikąd; filtry pozwalają od razu szukać podobnej oferty.
- **Rozważane alternatywy:** ogólna informacja „termin nie jest już dostępny” i powrót do wyboru terminu (R-037); powrót do katalogu bez filtrów.
- **Koszt / konsekwencje:** kolejny powód odmowy i kolejny komunikat przy złożeniu; system pamięta filtry uczestnika, także przez logowanie. Kolejność komunikatów przy kilku powodach naraz — pytanie „dwa naraz” w „Do rozstrzygnięcia”. Filtry katalogu — R-073.
- **Warunek ponownego rozważenia:** zmienią się filtry katalogu (R-073).
- **Powiązane pojęcia i wpisy:** Oferta, Złożenie rezerwacji, Anonimowy odwiedzający, R-005, R-023, R-037, R-050
- **Status wpisu:** aktualny

### R-052: Rezerwacja własnej oferty odrzucana dopiero przy złożeniu

- **Rodzaj:** Decyzja
- **Treść:** Osoba, która próbuje zarezerwować własną ofertę, dostaje odmowę przy sprawdzeniu po złożeniu rezerwacji (UC-3, 5c). Wybór oferty i terminu nie jest wcześniej blokowany; rozszerzenie 1a znika.
- **Powód:** katalog jest taki sam dla wszystkich (R-046), a sprawdzenie w kroku 5 i tak musi istnieć; jedno miejsce odmowy to jedna informacja.
- **Rozważane alternatywy:** odmowa już przy wyborze oferty (1a) i drugi raz przy złożeniu (5c).
- **Koszt / konsekwencje:** prowadząca zobaczy podsumowanie własnej oferty, zanim dowie się o odmowie.
- **Warunek ponownego rozważenia:** prowadzący często próbują rezerwować własne oferty, np. żeby zablokować czas.
- **Powiązane pojęcia i wpisy:** Złożenie rezerwacji, R-025, R-046
- **Status wpisu:** aktualny

### R-053: Świadome ponowne złożenie to nowe złożenie

- **Rodzaj:** Decyzja
- **Treść:** Gdy osoba po zobaczeniu potwierdzenia wraca do wyboru terminu i jeszcze raz składa rezerwację na ten sam czas, jest to nowe złożenie: rezerwacja nie powstaje z powodu jej własnej kolizji (UC-3, 5b; R-037). Odpowiedź o tej samej rezerwacji (UC-3, 4b) dotyczy tylko tego samego złożenia wysłanego ponownie (podwójne kliknięcie, ponowienie przez przeglądarkę).
- **Powód:** świadomy powrót do wyboru terminu to nowa czynność; traktowanie go jak powtórzenia ukryłoby przed osobą, że już ma tę rezerwację.
- **Rozważane alternatywy:** traktować każde złożenie na ten sam czas przez tę samą osobę jako powtórzenie.
- **Koszt / konsekwencje:** system musi odróżniać ponowione wysłanie tego samego złożenia od nowego złożenia (sposób — etap 7).
- **Warunek ponownego rozważenia:** etap 7 pokaże, że odróżnienie ponowienia od nowego złożenia jest zbyt kosztowne.
- **Powiązane pojęcia i wpisy:** Złożenie rezerwacji, Kolizja, R-036, R-037
- **Status wpisu:** aktualny

### R-054: Kolejność informacji przy kilku powodach odmowy naraz

- **Rodzaj:** Decyzja
- **Treść:** Gdy przy złożeniu rezerwacji zachodzi kilka powodów odmowy, uczestnik widzi jedną informację, w kolejności: oferta wycofana (R-051), zmienione warunki oferty (R-047), własna kolizja uczestnika (R-037), forma nie jest już możliwa (R-049), termin nie jest już dostępny (R-037). Przykład: Tomek zajął wt 12:00, a Ola ma wtedy inną rezerwację — Ola widzi, że ma wtedy rezerwację.
- **Powód:** najpierw powody dotyczące całej oferty, bo dotyczą każdego kolejnego wyboru; potem własna kolizja, której nie naprawi zmiana formy; na końcu ogólna informacja. Miejsca R-049 i R-051 w kolejności dodał Claude przy zapisie, bo te wpisy powstały po propozycji.
- **Rozważane alternatywy:** kilka informacji naraz; dowolna kolejność.
- **Koszt / konsekwencje:** uczestnik może dostać drugą odmowę z innego powodu przy kolejnej próbie.
- **Warunek ponownego rozważenia:** uczestnicy dostają kolejne odmowy przy kolejnych próbach — wtedy pokazywać wszystkie powody naraz.
- **Powiązane pojęcia i wpisy:** Złożenie rezerwacji, R-037, R-047, R-049, R-051
- **Status wpisu:** aktualny

### R-055: Brak limitu rezerwacji jednej osoby w v1

- **Rodzaj:** Decyzja
- **Treść:** W v1 osoba może mieć dowolnie wiele rezerwacji, także u jednego prowadzącego.
- **Powód:** w v1 nie ma płatności; dwóch rezerwacji w tym samym czasie i tak nie da się mieć (R-036), a prowadzący może anulować (UC-4).
- **Rozważane alternatywy:** limit rezerwacji na osobę albo na osobę u jednego prowadzącego.
- **Koszt / konsekwencje:** jedna osoba może zająć dużą część grafiku prowadzącego.
- **Warunek ponownego rozważenia:** jedna osoba blokuje grafik prowadzącego.
- **Powiązane pojęcia i wpisy:** Rezerwacja, Zajętość, R-036
- **Status wpisu:** aktualny

### R-056: Domyślny krok rozpoczęć przelicza się z czasem zajętości

- **Rodzaj:** Decyzja
- **Treść:** Dopóki prowadzący nie ustawi własnego kroku rozpoczęć, krok równa się aktualnemu czasowi zajętości oferty i zmienia się razem z czasem trwania lub przerwą (np. przerwa 15 → 30 min przy 60 min zajęć: krok 75 → 90 min). Jeśli przez to wybrany termin przestał być kandydatem, obowiązuje R-037 (krok jest niewidoczny dla uczestnika, R-047).
- **Powód:** R-019 mówi, że domyślnie krok równa się czasowi zajętości; stały krok 75 przy zajętości 90 dawałby kandydatów kolidujących z poprzednim spotkaniem.
- **Rozważane alternatywy:** krok zapisany raz przy tworzeniu oferty.
- **Koszt / konsekwencje:** zmiana przerwy przesuwa godziny rozpoczęć widoczne w katalogu.
- **Warunek ponownego rozważenia:** prowadzący są zaskoczeni, że godziny rozpoczęć zmieniają się po zmianie przerwy.
- **Powiązane pojęcia i wpisy:** Krok rozpoczęć, Przerwa po spotkaniu, R-019, R-020, R-037, R-047
- **Status wpisu:** aktualny

### R-057: Brak minimalnego wyprzedzenia przy rezerwacji w v1

- **Rodzaj:** Decyzja
- **Treść:** Wolnym terminem jest każdy termin, który zaczyna się w przyszłości (słownik: Wolny termin), także za minutę. Dotyczy to też czasu zwolnionego tuż przed spotkaniem przez anulowanie.
- **Powód:** spójne z R-043, gdzie wyprzedzenie przy anulowaniu odrzucono.
- **Rozważane alternatywy:** minimalne wyprzedzenie, np. 1 h albo 24 h, ustawiane w ofercie lub dla całego systemu.
- **Koszt / konsekwencje:** prowadzący może dostać rezerwację na minutę przed spotkaniem.
- **Warunek ponownego rozważenia:** prowadzący dostają rezerwacje, do których nie zdążą się przygotować.
- **Powiązane pojęcia i wpisy:** Wolny termin, R-043, R-045
- **Status wpisu:** aktualny

### R-058: Szczegóły anulowanej rezerwacji widzą nadal obie strony

- **Rodzaj:** Decyzja
- **Treść:** Po anulowaniu uczestnik i prowadzący nadal widzą szczegóły rezerwacji; nikt inny ich nie widzi.
- **Powód:** rezerwacja zostaje w historii (słownik: Rezerwacja), a reguła „szczegóły widzą tylko prowadzący i uczestnik” nie zależy od stanu rezerwacji.
- **Rozważane alternatywy:** po anulowaniu tylko informacja o anulowaniu, bez szczegółów.
- **Koszt / konsekwencje:** szczegóły anulowanych rezerwacji trzeba przechowywać, a listy rezerwacji obu stron rosną o anulowane.
- **Warunek ponownego rozważenia:** przepisy o ochronie danych albo prośby stron wymagają ukrywania szczegółów po anulowaniu.
- **Powiązane pojęcia i wpisy:** Rezerwacja, Anulowanie, R-042
- **Status wpisu:** aktualny

### R-059: W v1 anulowanie tylko pojedynczo

- **Rodzaj:** Decyzja
- **Treść:** W v1 prowadzący i uczestnik anulują rezerwacje pojedynczo (UC-4); nie ma anulowania wielu rezerwacji naraz.
- **Powód:** R-042 wymaga pokazania szczegółów i zatwierdzenia każdej rezerwacji; kilkanaście zatwierdzeń to akceptowalny koszt v1.
- **Rozważane alternatywy:** anulowanie wszystkich rezerwacji w wybranym dniu lub okresie.
- **Koszt / konsekwencje:** chora prowadząca anuluje każdą rezerwację osobno, a przedziały usuwa osobno (R-041, UC-12).
- **Warunek ponownego rozważenia:** prowadzący często anulują cały dzień.
- **Powiązane pojęcia i wpisy:** Anulowanie, R-041, R-042
- **Status wpisu:** aktualny

### R-060: Zapisujemy, kto anulował rezerwację

- **Rodzaj:** Decyzja
- **Treść:** Anulowana rezerwacja zapisuje, kto ją anulował: uczestnik czy prowadzący. Obie strony widzą to na swoich listach rezerwacji.
- **Powód:** druga strona widzi anulowanie na liście (UC-4, wynik), a bez powiadomień (R-038) to jedyna informacja, czy anulowała ona, czy druga strona. Skutek anulowania się nie zmienia (R-041).
- **Rozważane alternatywy:** nie zapisywać, kto anulował.
- **Koszt / konsekwencje:** rezerwacja przechowuje jedną informację więcej, a obie strony widzą, kto anulował, także wtedy, gdy ta osoba wolałaby tego nie pokazywać.
- **Warunek ponownego rozważenia:** pojawi się potrzeba zapisywania powodu anulowania albo pełnej historii zmian.
- **Powiązane pojęcia i wpisy:** Anulowanie, R-038, R-041, R-042, R-043
- **Status wpisu:** aktualny

### R-061: Godziny grafiku w strefie z konta prowadzącego

- **Rodzaj:** Założenie
- **Treść:** Prowadzący wpisuje i widzi godziny przedziałów w strefie czasowej ustawionej na swoim koncie, nie w strefie urządzenia. Podróż nie przesuwa grafiku.
- **Powód:** kopiowanie liczy dzień w strefie prowadzącego (R-018), więc potrzebna jest jedna stała strefa.
- **Rozważane alternatywy:** strefa urządzenia, z którego prowadzący akurat korzysta.
- **Koszt / konsekwencje:** prowadzący w podróży musi pamiętać, że grafik jest w strefie z konta. Pełne zasady stref i zmiany czasu — krok 5.
- **Warunek ponownego rozważenia:** krok 5 (strefy czasowe).
- **Powiązane pojęcia i wpisy:** Grafik, Przedział dostępności, Kopiowanie grafiku, R-018
- **Status wpisu:** zastąpiony przez R-069

### R-062: Brak limitu długości przedziału dostępności

- **Rodzaj:** Decyzja
- **Treść:** Przedział dostępności może trwać dowolnie długo, także przez kilka północy (np. pt 18:00 – pon 08:00).
- **Powód:** R-018 nie ogranicza długości, a wolny termin i tak musi zmieścić się w przedziale i nie kolidować z zajętością.
- **Rozważane alternatywy:** górny limit długości przedziału, np. 24 h.
- **Koszt / konsekwencje:** pomyłka w dacie końca daje np. weekend wolnych terminów; prowadzący widzi przedział w grafiku (UC-11, wynik).
- **Warunek ponownego rozważenia:** prowadzący często mylą datę końca.
- **Powiązane pojęcia i wpisy:** Przedział dostępności, R-018
- **Status wpisu:** aktualny

### R-063: Zmiana i kopiowanie grafiku a istniejące rezerwacje

- **Rodzaj:** Decyzja
- **Treść:** Zmiana lub usunięcie przedziału dostępności nie zmienia istniejących rezerwacji; przedział przestaje tylko dawać nowe wolne terminy. Rezerwacje prowadzący anuluje osobno (R-009, R-041). Kopiowanie grafiku na tydzień, w którym są już przedziały, działa jak dodawanie: wszystkie albo żaden (R-044); system pokazuje, które kopiowane przedziały się nakładają (R-012).
- **Powód:** każda zmiana istniejącej rezerwacji to osobna, świadoma czynność (R-007, R-009); jedna zasada dodawania dla UC-11 i UC-13.
- **Rozważane alternatywy:** usunięcie przedziału anuluje rezerwacje w nim; kopiowanie zapisuje tylko przedziały, które się nie nakładają.
- **Koszt / konsekwencje:** rezerwacja może zostać poza przedziałem dostępności; jedno nakładanie blokuje całe kopiowanie. UC-12 i UC-13 nie mają jeszcze opisu.
- **Warunek ponownego rozważenia:** prowadzący zapominają anulować rezerwacje po usunięciu przedziału i zostają rezerwacje poza grafikiem.
- **Powiązane pojęcia i wpisy:** Przedział dostępności, Grafik, Kopiowanie grafiku, Rezerwacja, R-009, R-012, R-041, R-044
- **Status wpisu:** aktualny

### R-064: Rezerwacja ma dwa stany: aktywna i anulowana

- **Rodzaj:** Decyzja
- **Treść:** Rezerwacja powstaje od razu jako aktywna: uczestnik ją składa, a Nestumi potwierdza, jeśli w chwili złożenia termin jest nadal wolny. Nie ma rezerwacji niepotwierdzonej ani stanu „w trakcie składania” — nieudana próba niczego nie tworzy (R-023). Aktywna przechodzi w anulowaną przez anulowanie uczestnika lub prowadzącego przed rozpoczęciem spotkania (R-041, R-043). Anulowana jest stanem końcowym (R-042). Nazwa „aktywna” jak w słowniku (Zajętość) i w R-043.
- **Powód:** potwierdzenie jest automatyczne i natychmiastowe (słownik: Potwierdzenie), więc stan pośredni niczego by nie zmieniał w tym, co wolno zrobić.
- **Rozważane alternatywy:** stan „złożona” / niepotwierdzona między złożeniem a potwierdzeniem; nazwa „potwierdzona” (słowo niejednoznaczne według słownika).
- **Koszt / konsekwencje:** ręczna akceptacja prowadzącego (poza v1) będzie wymagała nowego stanu przed aktywną. Ponowne złożenie na ten sam czas nie zmienia istniejącej rezerwacji, tylko kończy się odmową nowej (R-053).
- **Warunek ponownego rozważenia:** ręczna akceptacja prowadzącego albo płatność przed potwierdzeniem.
- **Powiązane pojęcia i wpisy:** Rezerwacja, Złożenie rezerwacji, Potwierdzenie, Anulowanie, R-023, R-041, R-042, R-043, R-053, R-065
- **Status wpisu:** aktualny

### R-065: Rezerwacja nie ma stanów zależnych od czasu

- **Rodzaj:** Decyzja
- **Treść:** Rezerwacja nie ma stanów „w trakcie” ani „zakończona”. To, czy spotkanie trwa albo się odbyło, system wylicza z dat i chwili obecnej. Zakaz anulowania po rozpoczęciu jest warunkiem przejścia (R-043), a nie osobnym stanem.
- **Powód:** w v1 żadna czynność nie jest dozwolona w trakcie spotkania, a zabroniona po nim (ani odwrotnie), więc takie stany nie różniłyby się tym, co wolno. Zapisany stan zależny od zegara byłby nieprawdziwy, dopóki ktoś go nie przestawi.
- **Rozważane alternatywy:** stany aktywna → w trakcie → zakończona, przestawiane przez system o godzinie rozpoczęcia i zakończenia.
- **Koszt / konsekwencje:** ze stanu nie widać, czy spotkanie minęło — podział na nadchodzące i minione liczy się z dat. Stan „zakończona” można dodać później i uzupełnić wstecz z dat, bo nic nie ginie.
- **Warunek ponownego rozważenia:** pojawi się czynność po spotkaniu albo skutek jego zakończenia: oznaczenie nieobecności, ocena, płatność lub rozliczenie po wizycie.
- **Powiązane pojęcia i wpisy:** Rezerwacja, R-038, R-043, R-064
- **Status wpisu:** aktualny

### R-066: Stany oferty: szkic, opublikowana, wycofana

- **Rodzaj:** Decyzja
- **Treść:** Prowadzący tworzy ofertę jako szkic w ramach swojego profilu. Szkic przechodzi w opublikowaną przez publikację, jeśli ma wypełnione wymagane dane. Opublikowaną prowadzący może wycofać (R-050), a wycofaną opublikować ponownie na tych samych warunkach. Edycja jest dozwolona w każdym stanie i go nie zmienia; w opublikowanej i wycofanej nie zmienia istniejących rezerwacji (R-007). Szkicu nie da się wycofać, bo nie ma go w katalogu.
- **Powód:** wycofanie bywa tymczasowe (urlop, sezon) albo pomyłkowe, a prowadzący może poprawić ofertę przed ponowną publikacją. Szkic i wycofana różnią się tym, co wolno: szkic można usunąć, wycofanej nie (R-067).
- **Rozważane alternatywy:** wycofana jako stan końcowy; odwracalny stan „schowana” obok końcowej „wycofanej”; nazwy szkic / aktywna / nieaktywna (nieaktywna = miękkie usunięcie); zakaz edycji opublikowanej oferty (najpierw wycofanie) — sprzeczny z R-007, R-047, R-056.
- **Koszt / konsekwencje:** wycofane oferty zostają na liście prowadzącego (R-067). Nazwa „wycofana” zostaje, bo jest już w R-050, R-051, R-054; etykieta w interfejsie może być inna. Dane wymagane do publikacji — R-071.
- **Warunek ponownego rozważenia:** prowadzący chcą usuwać stare oferty z listy → stan archiwalny.
- **Powiązane pojęcia i wpisy:** Oferta, R-006, R-007, R-047, R-050, R-051, R-056, R-067
- **Status wpisu:** aktualny

### R-067: Usunąć można tylko szkic oferty

- **Rodzaj:** Decyzja (przyjmuje propozycję z R-006)
- **Treść:** Prowadzący może usunąć szkic; usunięty szkic przestaje istnieć i nic po nim nie zostaje. Opublikowanej ani wycofanej oferty nie da się usunąć — opublikowaną można zamiast tego wycofać.
- **Powód:** do opublikowanej lub wycofanej oferty mogą prowadzić rezerwacje, które straciłyby punkt odniesienia w historii (R-006, R-050). Szkic nie ma rezerwacji.
- **Rozważane alternatywy:** miękkie usunięcie opublikowanej oferty; usuwanie oferty, która nie ma żadnej rezerwacji.
- **Koszt / konsekwencje:** oferta opublikowana choć raz zostaje na zawsze, nawet bez rezerwacji.
- **Warunek ponownego rozważenia:** jak w R-066.
- **Powiązane pojęcia i wpisy:** Oferta, R-006, R-050, R-066
- **Status wpisu:** aktualny

### R-068: Przedział dostępności nie ma stanów

- **Rodzaj:** Decyzja
- **Treść:** Przedział dostępności nie ma stanów: istnieje od dodania (UC-11) do usunięcia. Przyszły, trwający i miniony to fakty z dat, a to, że przedział jest zajęty, wynika z rezerwacji.
- **Powód:** dozwolone czynności (zmiana, kopiowanie, usunięcie) nie zależą od sytuacji przedziału (R-049, R-059, R-063).
- **Rozważane alternatywy:** stany przyszły / trwający / miniony.
- **Koszt / konsekwencje:** zmiana i usunięcie przedziału minionego albo trwającego — warunek czasowy na czynności, a nie stan (R-072).
- **Warunek ponownego rozważenia:** pojawi się czynność dozwolona tylko w jakiejś sytuacji przedziału.
- **Powiązane pojęcia i wpisy:** Przedział dostępności, R-045, R-049, R-059, R-063
- **Status wpisu:** aktualny; czynności zależą od dat — R-072

### R-069: Jedna strefa czasowa w v1 — czas polski

- **Rodzaj:** Decyzja — zastępuje R-061
- **Treść:** W v1 wszyscy — prowadzący, uczestnik i anonimowy odwiedzający — wpisują i widzą godziny w czasie polskim, z dopiskiem „czas polski”. Strefy nie ustawia się na koncie ani na profilu. Przedział i rezerwacja to nadal odcinki od chwili do chwili (R-018); czas polski służy tylko do wpisywania i wyświetlania, a dzień przy kopiowaniu grafiku liczy się w czasie polskim.
- **Powód:** prosty, łatwy do wyjaśnienia model v1, którego celem jest nauka. Znikają pytania o zmianę strefy na koncie, o strefę profilu albo konta i o strefę anonimowego odwiedzającego.
- **Rozważane alternatywy:** strefa z konta prowadzącego (R-061); strefa ustawiana na profilu zawodowym; strefa urządzenia.
- **Koszt / konsekwencje:** osoba za granicą (np. na spotkaniu online) sama przelicza godziny i może się pomylić; prowadzący spoza Polski nie ma sensownego grafiku — v1 jest w praktyce na Polskę. Późniejsze strefy to dodanie ustawienia (dotychczasowi użytkownicy dostają „Polska”) oraz zmiana wyświetlania i kopiowania, bez zmiany istniejących danych — pod warunkiem, że chwile są zapisane jednoznacznie, a nie jako godzina bez strefy (przypomnieć w etapie 4). Zmiana czasu przy kopiowaniu — R-070.
- **Warunek ponownego rozważenia:** użytkownicy spoza Polski albo spotkania online z osobami z innych stref.
- **Powiązane pojęcia i wpisy:** Grafik, Przedział dostępności, Kopiowanie grafiku, Wolny termin, R-018, R-061
- **Status wpisu:** aktualny

### R-070: Kopiowanie grafiku zachowuje godziny na zegarze, także przy zmianie czasu

- **Rodzaj:** Decyzja
- **Treść:** Skopiowany przedział ma te same godziny w czasie polskim (R-069) co przedział źródłowy. W noc zmiany czasu przedział trwa przez to godzinę krócej (marzec) albo dłużej (październik). Godzina, której tej nocy nie ma (np. 2:30 w marcu), przesuwa się na 3:00; godzina, która występuje dwa razy (np. 2:30 w październiku), oznacza jej pierwsze wystąpienie. Kopiowanie nie odrzuca takich przedziałów.
- **Powód:** prowadzący ustawia grafik według zegara; kopia wygląda tak samo jak tydzień źródłowy. Odrzucanie przedziałów przy zasadzie „wszystkie albo żaden” (R-063) blokowałoby kopię całego tygodnia przez jeden przedział nocny.
- **Rozważane alternatywy:** kopia zachowuje długość przedziału (w marcu 22:00–05:00 staje się 22:00–06:00); odrzucenie przedziałów obejmujących godzinę, której nie ma albo która jest dwa razy.
- **Koszt / konsekwencje:** w tygodniu zmiany czasu grafik ma o godzinę mniej lub więcej czasu na rezerwacje. Spotkanie trwające w chwili zmiany wygląda na zegarze inaczej, niż trwa (np. godzinne spotkanie 1:30–3:30 w marcu) — model się zgadza, bo rezerwacja to odcinek od chwili do chwili (R-018), ale osoba może się zdziwić. Dotyczy tylko przedziałów obejmujących 2:00–3:00 w dwie niedziele w roku.
- **Warunek ponownego rozważenia:** dodanie stref czasowych (R-069); zgłoszenia prowadzących, że grafik w tygodniu zmiany czasu się nie zgadza.
- **Powiązane pojęcia i wpisy:** Kopiowanie grafiku, Przedział dostępności, R-018, R-063, R-069
- **Status wpisu:** aktualny

### R-071: Do publikacji wymagane są wszystkie dane oferty

- **Rodzaj:** Decyzja
- **Treść:** Szkic albo wycofaną ofertę można opublikować tylko wtedy, gdy ma wypełnione wszystkie dane: nazwę, rodzaj usługi, profesję, opis, czas trwania, co najmniej jedną formę spotkania i cenę. Charakter usługi, przerwa po spotkaniu i krok rozpoczęć są wypełnione od początku (R-030, R-015, R-019). „Wypełnione” znaczy: tekst nie jest pusty, czas trwania jest większy od 0, cena może wynosić 0 zł (spotkanie bezpłatne). Edycja opublikowanej oferty, która usunęłaby któreś z tych danych, jest odrzucana, a oferta zostaje bez zmian. Szkic i wycofana mogą być niekompletne.
- **Powód:** jedna zasada do wyjaśnienia: oferta w katalogu jest zawsze kompletna. Osoba w katalogu i w podsumowaniu rezerwacji widzi wszystko, czego potrzebuje do decyzji.
- **Rozważane alternatywy:** wymagana tylko część danych (np. bez opisu); usunięcie wymaganej danej automatycznie wycofuje ofertę — odrzucone, bo edycja nie zmienia stanu (R-066).
- **Koszt / konsekwencje:** nie da się opublikować oferty z ceną „do ustalenia”. Zamiana jedynej formy w opublikowanej ofercie wymaga najpierw dodania nowej, potem usunięcia starej. Nowe pole oferty: nazwa.
- **Warunek ponownego rozważenia:** prowadzący chcą publikować bez ceny; pojawią się dane naprawdę opcjonalne (np. zdjęcie).
- **Powiązane pojęcia i wpisy:** Oferta, Rodzaj usługi, Charakter usługi, Profesja, Forma spotkania, Czas trwania, Przerwa po spotkaniu, Krok rozpoczęć, R-010, R-015, R-019, R-023, R-030, R-066
- **Status wpisu:** aktualny

### R-072: Miniony przedział jest tylko do odczytu; zmieniony spełnia warunki nowego

- **Rodzaj:** Decyzja
- **Treść:** Przedziału dostępności, który skończył się przed chwilą zapisu, nie da się zmienić ani usunąć. Trwający przedział można usunąć albo zmienić, jeśli po zmianie spełnia te same warunki co przy dodaniu — w szczególności nie leży w całości w przeszłości (R-045). Przykład: o 10:00 zmiana 8:00–17:00 na 8:00–12:00 jest dozwolona, na 8:00–9:00 odrzucona. Przyszły przedział można zmieniać i usuwać bez tego ograniczenia. To warunek czasowy na czynności, nie stan przedziału (R-068).
- **Powód:** jedna reguła dla dodawania i zmiany — zmiana nie może stworzyć przedziału, którego nie dałoby się dodać. Usunięcia minionego przedziału nie dałoby się cofnąć, bo R-045 nie pozwala dodać go ponownie (np. utracony tydzień źródłowy do kopiowania grafiku).
- **Rozważane alternatywy:** zmiana i usunięcie dozwolone zawsze, bo rezerwacje i tak się nie zmieniają (R-063) — niespójne z R-045, pomyłkowe usunięcie nieodwracalne; trwający przedział też tylko do odczytu — prowadzący, który zachoruje o 10:00, nie zamknie reszty dnia.
- **Koszt / konsekwencje:** prowadzący nie usuwa starych przedziałów — zostają w grafiku jako historia. W trwającym przedziale można zmienić jego miniony początek (np. 8:00 → 7:00); nic to nie zmienia, bo wolne terminy zaczynają się w przyszłości.
- **Warunek ponownego rozważenia:** prowadzący potrzebują sprzątania starych przedziałów.
- **Powiązane pojęcia i wpisy:** Przedział dostępności, Grafik, Kopiowanie grafiku, Wolny termin, R-045, R-063, R-068, UC-12
- **Status wpisu:** aktualny

### R-073: Filtry katalogu w v1 — rodzaj usługi i forma spotkania

- **Rodzaj:** Decyzja
- **Treść:** Katalog w v1 ma dwa filtry: rodzaj usługi (jeden z zamkniętej listy, R-031, albo żaden) i forma spotkania (online, stacjonarnie albo dowolna). Oferta pasuje, gdy spełnia każdy wybrany filtr; przy formie wystarczy, że wybrana forma jest wśród form oferty. Prowadzący jest w wynikach, jeśli ma co najmniej jedną opublikowaną ofertę pasującą do filtrów; jego wolne terminy pochodzą tylko z pasujących ofert (R-013), a przy filtrze formy — tylko z terminów, w których ta forma jest możliwa. Bez filtrów katalog pokazuje wszystkich prowadzących z opublikowanymi ofertami. Gdy nic nie pasuje, katalog pokazuje informację o braku wyników, a filtry zostają. Przykład: filtr „joga, online” — Anna ma „Jogę indywidualną” (online lub stacjonarnie) i „Medytację” (online); jest w wynikach, a jej wolne terminy pochodzą tylko z jogi i tylko z przedziałów z formą online.
- **Powód:** filtry wymienione w briefie (sekcja „Katalog ofert”); jedna zasada do wyjaśnienia: wszystkie wybrane filtry naraz.
- **Rozważane alternatywy:** wybór kilku rodzajów naraz („lub” wewnątrz filtra); filtr po dacie — wymaga liczenia wolnych terminów w wyszukiwaniu; filtr po charakterze usługi — wynika z rodzaju (R-030).
- **Koszt / konsekwencje:** nie da się filtrować po dacie, cenie, profesji ani mieście; filtr „stacjonarnie” bez lokalizacji jest mało przydatny; kto szuka dwóch rodzajów, przeszukuje katalog dwa razy.
- **Warunek ponownego rozważenia:** etap 9 (wyszukiwanie w promieniu), etap 15 (wyszukiwanie tekstowe); użytkownicy szukają po dacie albo cenie.
- **Powiązane pojęcia i wpisy:** Rodzaj usługi, Forma spotkania, Charakter usługi, Oferta, Wolny termin, Anonimowy odwiedzający, R-013, R-030, R-031, R-040, R-051, UC-1
- **Status wpisu:** aktualny

<!--
Szablon nowego wpisu:

### R-XXX: <krótki tytuł>

- **Rodzaj:**
- **Treść:**
- **Powód:**
- **Rozważane alternatywy:**
- **Koszt / konsekwencje:**
- **Warunek ponownego rozważenia:**
- **Powiązane pojęcia i wpisy:**
- **Status wpisu:** aktualny / zastąpiony przez R-…

Założenie: wystarczą Treść i Powód.
Otwarte: zamiast Powodu wpisz, czego brakuje do decyzji i w którym kroku wracamy.
-->
