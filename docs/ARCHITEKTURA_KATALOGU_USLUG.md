# Katalog usług Fix&Spacebook — taksonomia robocza 0.2

**Status:** implementacja przygotowana w gałęzi Draft PR #2; do przeglądu przed scaleniem.  
**Punkt odniesienia interfejsu:** https://rochucki.github.io/fix-spacebook/frontend/#start  
**Zakres:** uporządkowanie kategorii i usług w istniejącym interfejsie, bez przebudowy layoutu i bez zmian Supabase.

## 1. Zasady produktu

- Ogłoszenia „Zlecę pracę” i „Wykonam” są przeznaczone dla osób prywatnych jako wykonawców; nie są kanałem ofertowym dla firm.
- Katalog koncentruje się na małych i średnich pracach, które osoba prywatna może realnie wykonać.
- Szersze obszary z pierwotnej biblioteki nie są automatycznie kasowane. Są przenoszone do odpowiednich grup, ograniczane do bezpiecznego zakresu albo oznaczane jako wymagające osobnej decyzji.
- Nazwy mają opisywać zadanie zrozumiałe dla klienta, a nie wyłącznie zawód wykonawcy.
- Każda usługa ma jedno główne przypisanie. Synonimy i frazy wyszukiwania nie tworzą kolejnych kopii usługi.
- Tryb zdalny/stacjonarny, lokalizacja, termin, pilność, cena i dostępność są atrybutami/filtrami, a nie kategoriami.
- Sprzedaż, wynajem i wypożyczanie przedmiotów nie są usługami i wymagają osobnego modelu.

## 2. Model danych

Trzy poziomy widoczne dla użytkownika:

1. **Grupa** — szeroki obszar na ekranie kategorii.
2. **Kategoria** — rodzaj prac wewnątrz grupy.
3. **Usługa** — konkretne zadanie wybierane w formularzu.

Dodatkowo, poza hierarchią:
- synonimy i frazy potoczne — do wyszukiwarki;
- atrybuty — lokalizacja, zdalnie/stacjonarnie, termin, pilność, budżet, dostępność;
- ograniczenia — kwalifikacje, bezpieczeństwo i zakres prawny.

## 3. Docelowe grupy i kategorie

### 1. Dom i mieszkanie
- Drobne prace budowlane
- Elektryka — drobne prace
- Hydraulika — drobne prace
- Malowanie i odświeżanie
- Meble i zabudowy
- Remont i wykończenie
- Złota rączka

### 2. Sprzątanie i porządki
- Mieszkania i domy
- Dodatkowe porządki

### 3. Ogród i otoczenie
- Pielęgnacja ogrodu
- Prace wokół domu

### 4. Transport i przeprowadzki
- Transport rzeczy
- Pomoc przy przeprowadzce

### 5. Motoryzacja i rowery
- Rowery i hulajnogi
- Samochód — pielęgnacja i drobna pomoc

### 6. Opieka i pomoc codzienna
- Opieka nad zwierzętami
- Pomoc w codziennych sprawach
- Pomoc rodzinie (ograniczenia bezpieczeństwa; zakres do osobnego zatwierdzenia)

### 7. Nauka, szkolenia i języki
- Korepetycje i nauka
- Umiejętności i szkolenia

### 8. Projektowanie, kreatywne i wydarzenia
- Projektowanie i grafika
- Fotografia i wideo
- Pomoc przy wydarzeniach

### 9. Usługi zdalne i pomoc administracyjna
- Prosta pomoc biurowa
- Teksty i języki
- Wsparcie małej działalności
- Usługi specjalistyczne — zakres ograniczony

### 10. Uroda i pielęgnacja
- Usługi kosmetyczne i pielęgnacyjne (niemedyczne)

Pełna lista usług oraz przykłady do formularzy są utrzymywane w jednym źródle danych: `frontend/services.js`. Interfejs kategorii i oba formularze korzystają z tego samego katalogu.

## 4. Mapowanie pierwotnych 20 pozycji

| Pozycja źródłowa | Nowe miejsce / decyzja |
|---|---|
| Budowa domu | Dom i mieszkanie → Drobne prace budowlane; prace konstrukcyjne i duże budowy nie są typowym zakresem prywatnych zleceń MVP |
| Elektryk | Dom i mieszkanie → Elektryka — drobne prace; czynności wymagające kwalifikacji tylko przez uprawnione osoby |
| Hydraulik | Dom i mieszkanie → Hydraulika — drobne prace |
| Malarz | Dom i mieszkanie → Malowanie i odświeżanie |
| Meble i zabudowa | Dom i mieszkanie → Meble i zabudowy |
| Montaż i naprawa | Rozdzielone według miejsca i rodzaju pracy: meble, remont, złota rączka, rowery |
| Motoryzacja | Motoryzacja i rowery |
| Ogród | Ogród i otoczenie |
| Organizacja imprez | Projektowanie, kreatywne i wydarzenia → Pomoc przy wydarzeniach |
| Projektowanie | Projektowanie, kreatywne i wydarzenia → Projektowanie i grafika |
| Remont | Dom i mieszkanie → Remont i wykończenie |
| Sprzątanie | Sprzątanie i porządki |
| Szkolenia i języki obce | Nauka, szkolenia i języki |
| Transport | Transport i przeprowadzki |
| Usługi dla biznesu | Usługi zdalne i pomoc administracyjna → Wsparcie małej działalności; tylko proste zadania możliwe dla osoby prywatnej |
| Usługi finansowe | Nie uruchamiać doradztwa finansowego/inwestycyjnego jako zwykłej usługi P2P; dopuszczona wyłącznie techniczna pomoc administracyjna po osobnej weryfikacji |
| Usługi prawne i administracyjne | Prosta pomoc administracyjna; doradztwo i reprezentacja prawna poza zwykłym katalogiem |
| Usługi zdalne | Atrybut realizacji, nie osobna grupa; konkretna usługa pozostaje w swojej dziedzinie |
| Zdrowie i uroda | Uroda i pielęgnacja — wyłącznie niemedyczne usługi; świadczenia zdrowotne i diagnostyczne wymagają odrębnego modelu |
| Złota rączka | Dom i mieszkanie → Złota rączka; pomoc codzienna przeniesiona do grupy Opieka i pomoc codzienna |

Oryginalna lista 20 pozycji pozostaje zachowana jako materiał źródłowy. Powyższe mapowanie nie oznacza, że wszystkie rodzaje usług specjalistycznych są automatycznie dopuszczone do publikacji.

## 5. Wspólne reguły formularzy i zapisu

- Ekran kategorii pokazuje grupy jako istniejące karty rozwijane.
- Wewnątrz karty są kategorie, a pod nimi konkretne usługi.
- Wybór usługi w karcie prowadzi do istniejącego formularza „Dodaj zlecenie” i ustawia tę samą usługę w polu wyboru.
- Formularz „Wykonam usługi” korzysta z identycznego katalogu.
- Wartość przekazywana do istniejącego pola tekstowego `jobs.category` jest czytelną ścieżką: `Grupa / Kategoria / Usługa`.
- Nie dodano nowej kolumny, migracji, tabeli ani polityki RLS. Nie zmieniono backendu.
- Stare wpisy w `jobs.category` pozostają bez zmian; ta wersja nie wykonuje migracji historycznych rekordów.

## 6. Wyszukiwanie i atrybuty

Wyszukiwarka obejmuje nazwy grup, kategorii i usług. W kolejnej iteracji należy rozszerzyć aliasy o pełny zestaw synonimów z oryginalnej biblioteki i nazwy potoczne.

Atrybuty do rozwoju poza hierarchią:
- lokalizacja i promień;
- zdalnie / stacjonarnie / z dojazdem;
- termin i pilność;
- budżet lub proponowana cena;
- dostępność wykonawcy.

## 7. Bezpieczeństwo i ograniczenia zakresu

- Elektryka, instalacje, prace konstrukcyjne, motoryzacja i inne prace podwyższonego ryzyka wymagają oceny kwalifikacji oraz zgodności z prawem.
- Opieka nad dziećmi i osobami wymagającymi szczególnej opieki wymaga osobnych zasad bezpieczeństwa i weryfikacji.
- Usługi zdrowotne, diagnostyczne, prawne, podatkowe, inwestycyjne i księgowe nie mogą być oferowane bez osobnego ustalenia wymogów, kwalifikacji i odpowiedzialności.
- Interfejs nie może sugerować, że sama obecność kategorii jest potwierdzeniem uprawnień wykonawcy.
- Firmy nie są wykonawcami ogłoszeń „Wykonam”; katalog jest przeznaczony dla osób prywatnych.

## 8. Wzorce rynkowe i wnioski

Analiza rynku platform usług lokalnych z 28–29.11.2026 obejmuje Airtasker, TaskRabbit, Thumbtack, Handy, OLX i Fixly oraz platformy pracy zdalnej. Z raportu wynikają trzy istotne wnioski projektowe:
- katalog powinien być zorientowany na konkretne zadania klienta, a nie na samą listę zawodów;
- drobne prace domowe, montaż mebli, sprzątanie, ogród, transport i pomoc lokalna stanowią czytelny zakres startowy dla modelu P2P;
- nie należy kopiować modelu płatnych kontaktów bez gwarancji zlecenia ani zakładać popytu bez danych. Raport nie dostarcza wiarygodnej publicznej wielkości polskiego rynku drobnych usług P2P.

To są wskazówki produktowe, nie dowód popytu na każdą pozycję katalogu.

## 9. Testy i ograniczenia tej iteracji

- Wspólny katalog jest źródłem danych dla kart i formularzy.
- Należy sprawdzić w przeglądarce: rozwijanie grup, wyszukiwanie po polskich znakach, wybór usługi z karty, wybór usługi w obu formularzach oraz poprawność wartości wysyłanej do `jobs.category`.
- Nie przeprowadzono testu zapisu w Supabase ani migracji danych.
- Nie zmieniono CSS poza ewentualnym minimalnym stylem nagłówków podkategorii; bazowy układ, kolory, karty, nawigacja i sekcje pozostają takie jak w istniejącym frontendzie.

## 10. Poza zakresem tej iteracji

- Nowy layout lub nowa aplikacja.
- Zmiana wyglądu nagłówka, hero, nawigacji, kart, konta i formularzy.
- Zmiany Supabase, RLS, migracje i modyfikacja istniejących rekordów.
- Wdrożenie na `main` i publikacja produkcyjna.
- Pełna walidacja kwalifikacji wykonawców oraz regulamin usług specjalistycznych.
