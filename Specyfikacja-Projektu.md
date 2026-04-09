# `Specyfikacja`
## `Cel projektu:`
Budujemy aplikację webową do zarządzania zadaniami dla zespołów pracujących w metodyce Scrum.
System implemetuje podstawowe komponenty Scrum:
- backlog 
- sprint
- przydzielanie/tworzenie zadań 
- tworzenie zespołu + podział na role

### `Definicja pojęć`
**Backlog** - lista zadań z określonym priorytetem, którą kierują się programiści przy podejmowaniu decyzji, co dostarczyć w następnej kolejności.
Product Owner prowadzi backlog produktu i ustala jego priorytety, aby mieć pewność, że zespół skupi się na pracy o największej wartości i największym wpływie dla celów biznesowych. 

**Product owner** - porozumiewa zespół z klientem, zarząda backlogiem, ustawuając w nim priorytety i dodając tam funkcjonalności klienta.   Omawia cel planowanego sprintu i elementy backlogu, których realizacja zagwarantuje osiągnięcie celu sprintu. Product owner łączy w sobie kilka światów biznes, doświadczenia użytkownika i technologię.

**Sprint** - krótki, ograniczony czasowo okres, w którym zespoły koncentrują się na wykonaniu określonej ilości pracy. Ma jasno zdefiniowane cele, dobrze przygotowany backlog i realistyczne zobowiązania. Podczas sprintu wybierany jest tkz. backlog sprintu czyli podzbiór elementów wybranych do wykonania podczas konkretnego sprintu. Wybór odpowiednich elementów pracy do sprintu jest wspólnym wysiłkiem podejmowanym przez product ownera, scrum mastera i zespół tworzący oprogramowanie.

**Backlog sprintu** -  Backlog sprintu jest utworzony podczas planowania sprintu i przedstawia zobowiązania zespołu dotyczące danej iteracji. Elenety do wykonania wybierane są z backlogu głównego.

_Źródła,: https://www.atlassian.com/pl/agile/scrum/sprints, https://www.atlassian.com/pl/agile/scrum/backlogs, https://mfiles.pl/pl/index.php/Metodyka_SCRUM, https://www.atlassian.com/pl/agile/product-management_

## `Frontend`
Celem zespołu Frontendu implementacja widzialnych funkcjonalności metodyki Scrum. Całość zrobiona w sposób przejrzysty i intuicyjny.

- Framework: **React**
- Stylizacja: **Tailwind CSS**
- Komunikacja z backendem: **REST**

### Elementy Frontendu związene ze Scrumem:
Ogólna tabalica backlog
Interfejs do tworzenia zadań:
 * nadawanie zadań sobie i innym
 * nadawanie priorytetów (krytyczne, pilne, ważne, neutralne)
 * dodawanie typu zadania (bug, feature, documentation, question)
 * oznaczania zadań (do zrobienia, w trakcie, ukończone)

Panel dla scrum mastera do rozpoczęcia projektu:
* tytuł projektu
* dodanie członków zespołu
* nadanie ról członkom zespołu

Panel dla każdego z członków proejktu:
* scrum master
* product owner
* programmer

W pózniejszych fazach tworzenie sprintów.
* backlog sprintu
* interfejs do tworzenia zadań
* tworzenie sprintów w ramach czasowych

### Szczegółowy opis frontendu

Interfejs został zaprojektowany w modelu jednostronicowym, zapewniając płynne przejścia między kluczowymi modułami systemu.
- Widok Główny: Centralny punkt operacyjny zespołu. Wykorzystuje tablicę kanbanową do wizualizacji stanu prac w bieżącym Sprincie.
- Widok Backlogu: Lista priorytetyzowana zadań, służąca do planowania długoterminowego i zarządzania zakresem projektu.
- Panel Administracyjny: Moduł konfiguracji zespołu, przypisywania ról (Scrum Master, Product Owner, Programmer) oraz definiowania ram czasowych projektu.

**Wizualizacja Przepływu (Workflow):**
- Podział na trzy kolumny stanów: Do zrobienia, W trakcie, Ukończone.
- Implementacja mechanizmu drag & drop do zmiany statusu zadań.

**Inteligentne Filtrowanie:**
- Wyszukiwarka tekstowa przeszukująca tytuły i opisy.
- Filtry kategoryczne: priorytet (Niski, Średni, Wysoki) oraz typ (Bug, Feature, itp.).
- Personalizacja widoku: przełącznik „Tylko moje zadania”, ułatwiający pracę programistom w dużych zespołach.

**Personalizacja ról**

Interfejs dostosowuje się do roli użytkownika:
- Scrum Master: Dostęp do przycisków administracyjnych, zarządzania członkami i usuwania projektów.
- Product Owner: Pełna edycja priorytetów w backlogu i akceptacja zadań w kolumnie "Ukończone".
- Programmer: Podstawowa edycja zadań i zmiana ich statusów w obrębie tablicy.

**Panel logowania**

Za pomocą e-maila i hasła.

**Walidacja i komunikacja błędów**

- Formularze posiadają walidację po stronie klienta (np. blokada wysyłki przy pustym tytule).
- Błędy zwrócone z API są wyświetlane użytkownikowi w formie czytelnych komunikatów.

### Wstępna wizualizacja frontendu

#### Główny panel aplikacji

<img alt="image" src="https://github.com/user-attachments/assets/8813b133-4201-4968-9ad5-3124ff459fac" />

#### Dodawanie zadań

<img width="502" height="711" alt="image" src="https://github.com/user-attachments/assets/98cc71d8-55b4-4f44-b15b-829caf069ee9" />

#### Panel administracyjny

<img alt="image" src="https://github.com/user-attachments/assets/f6108305-002c-47b3-91a7-111d613306fb" />

## `Backend Server`


Celem warstwy serwerowej (Backend) jest 
*  zarządzanie logiką biznesową aplikacji, 
*  zapewnienie integralności danych oraz dostarczanie bezpiecznego interfejsu komunikacyjnego (API) dla aplikacji frontendowej. 

Serwer działa w architekturze "stateless" (bezstanowej).

Technologie i Architektura:

* Framework Bazowy: Python + Django.

* API: Django REST Framework (DRF) wykorzystywany do budowy interfejsu wymiany danych.

* Format Danych: Komunikacja z frontendem odbywa się wyłącznie za pomocą ustrukturyzowanego formatu JSON.

* Architektura: Decoupled (rozdzielona) – backend i frontend to osobne, niezależne byty, co umożliwia łatwą skalowalność i ewentualne podpięcie aplikacji mobilnej w przyszłości.

Główne Odpowiedzialności i Logika Biznesowa:

1. Obsługa API (Endpoints):
Serwer wystawia zestawy końcówek (tzw. endpointów) odpowiadających strukturze bazy danych, z wykorzystaniem standardowych metod HTTP (GET, POST, PUT/PATCH, DELETE):

* /api/projects/ - zarządzanie projektami i ich zespołami.
* /api/sprints/ - tworzenie i śledzenie iteracji czasowych.

* /api/tasks/ - zarządzanie backlogiem oraz tablicą zadań.

* /api/comments/ - asynchroniczne dodawanie dyskusji do zadań.

2. Automatyzacja i Integralność:

    Generowanie Identyfikatorów: Backend automatycznie generuje i przypisuje czytelne identyfikatory zadań na podstawie klucza projektu  
    (np. połączenie project.key "WEB" z kolejnym numerem zadania daje identyfikator "WEB-12").

    Zarządzanie Stanem: Serwer pilnuje logiki przejść – w danym projekcie może być aktywny tylko jeden sprint w tym samym czasie.

    Kaskadowe Usuwanie: Zgodnie ze strukturą bazy danych, system dba o to, by usunięcie projektu powodowało usunięcie wszystkich przypisanych do niego sprintów, epików i zadań.

3. Autoryzacja i Bezpieczeństwo:

    Dostęp do API jest chroniony systemem autoryzacji.

    Zaimplementowano kontrolę dostępu opartą na uprawnieniach (Permission Classes) – tylko przypisani członkowie projektu mogą modyfikować jego zasoby.

    Ochrona przed popularnymi atakami internetowymi (wbudowane mechanizmy Django chroniące przed SQL Injection oraz CSRF).



4. Zarządzanie Pozycją (Drag & Drop): ( da się to zrobić przy uzyciu biblioteki @hello-pangea/dnd (frontend) )
Serwer udostępnia dedykowany mechanizm do błyskawicznej aktualizacji wybranego pola w bazie (np. statusu zadania po jego przeniesieniu do innej kolumny lub zmiany jego pozycji order_index w obrębie tablicy). Wymaga to minimalnego obciążenia sieci poprzez żądania typu PATCH



## `Testowanie`

Celem testów jest zapewnienie, że system zgodnie z założeniami oraz wymaganiami. Testy mają potwierdzić m.in. poprawność logiki biznesowej, stabilność interfejsu użytkownika, bezpieczeństwo danych.

Testy obejmują:

- Testy jednostkowe (unit tests) — weryfikacja logiki biznesowej.
- Testy integracyjne — sprawdzenie współdziałania modułów.
- Testy end‑to‑end (E2E) — symulacja zachowań użytkownika w przeglądarce.
- Testy wydajnościowe — ocena czasu odpowiedzi aplikacji i zachowania pod obciążeniem (opcjonalnie, zależnie od etapu projektu).
- Testy bezpieczeństwa — podstawowa weryfikacja odporności na błędy autoryzacji, niepoprawne dane wejściowe i próby naruszenia integralności danych.
    
Technologie testowe

- Narzędzia testowe wbudowane w Django
- Selenium, używany do symulacji zachowania użytkownika w przeglądarce
- unittest z biblioteki standardowej Python
- GitHub Actions do automatyzacji

Należy dążyć do jak najlepszego pokrycia kodu testami, ale bez zachodzenia na siebie nawzajem.
Testy muszą przechodzić automatycznie w środowisku CI, bez regresji ani będów krytycznych.

## `Baza danych`
### `project`

*Reprezentuje tworzony produkt. Projekt zawiera wiele epików, sprintów i zadań.*

| Nazwa | Typ | Ograniczenia | Klucz obcy | Dodatkowe info |
| --- | --- | --- | --- | --- |
| `id` | INTEGER | `PRIMARY KEY AUTOINCREMENT` | - | - |
| `name` | VARCHAR(255) | `NOT NULL` | - | - |
| `key` | VARCHAR(10) | `NOT NULL`, `UNIQUE` | - | Unikalny identyfikator projektu |
| `description` | TEXT | `NOT NULL` | - | - |
| `owner_id` | INTEGER | `NULL` | `auth_user(id) ON DELETE SET NULL` | - |
| `created_at` | DATETIME | `NOT NULL` | - | - |
| `updated_at` | DATETIME | `NOT NULL` | - | - |

### `sprint`

*Reprezentuje iterację (zazwyczaj 1-4 tygodnie), podczas której realizowany jest określony zestaw zadań.*

| Nazwa | Typ | Ograniczenia | Klucz obcy | Dodatkowe info |
| --- | --- | --- | --- | --- |
| `id` | INTEGER | `PRIMARY KEY AUTOINCREMENT` | - | - |
| `name` | VARCHAR(255) | `NOT NULL` | - | - |
| `project_id` | INTEGER | `NOT NULL` | `project(id) ON DELETE CASCADE` |- |
| `goal` | TEXT | `NOT NULL` | - | - |
| `start_date` | DATE | `NULL` | - | - |
| `end_date` | DATE | `NULL` | - | - |
| `status` | VARCHAR(20) | `NOT NULL` | - | PLANNED, ACTIVE, COMPLETED |

### `epic`

*Reprezentuje duży nakład pracy, który można podzielić na mniejsze zadania.*

| Nazwa | Typ | Ograniczenia | Klucz obcy | Dodatkowe info |
| --- | --- | --- | --- | --- |
| `id` | INTEGER | `PRIMARY KEY AUTOINCREMENT` | - | -|
| `name` | VARCHAR(255) | `NOT NULL` | - | - |
| `description` | TEXT | `NOT NULL` | - | - |
| `project_id` | INTEGER | `NOT NULL` | `project(id) ON DELETE CASCADE` | - |
| `status` | VARCHAR(20) | `NOT NULL` | - | TODO, IN_PROGRESS, DONE |
| `created_at` | DATETIME | `NOT NULL` | - | - |

### `task`

*Reprezentuje pojedynczą jednostkę pracy w Scrumie. Może to być historyjka użytkownika, błąd lub ogólne zadanie.*

| Nazwa | Typ | Ograniczenia | Klucz obcy | Dodatkowe info |
| --- | --- | --- | --- | --- |
| `id` | INTEGER | `PRIMARY KEY AUTOINCREMENT` | - | - |
| `title` | VARCHAR(255) | `NOT NULL` | - | - |
| `description` | TEXT | `NOT NULL` | - | - |
| `task_type` | VARCHAR(10) | `NOT NULL` | - | STORY, TASK, BUG |
| `status` | VARCHAR(20) | `NOT NULL` | - | BACKLOG, TODO, IN_PROGRESS, IN_REVIEW, DONE |
| `priority` | VARCHAR(10) | `NOT NULL` | - | LOW, MEDIUM, HIGH, CRITICAL |
| `story_points` | INTEGER UNSIGNED | `NULL` | - | Szacowany wysiłek wymagany do wdrożenia tego zadania |
| `project_id` | INTEGER | `NOT NULL` | `project(id) ON DELETE CASCADE` | - |
| `epic_id` | INTEGER | `NULL` | `epic(id) ON DELETE SET NULL` | - |
| `sprint_id` | INTEGER | `NULL` | `sprint(id) ON DELETE SET NULL` | - |
| `assignee_id` | INTEGER | `NULL` | `auth_user(id) ON DELETE SET NULL` | - |
| `reporter_id` | INTEGER | `NULL` | `auth_user(id) ON DELETE SET NULL` | - |
| `created_at` | DATETIME | `NOT NULL` | - | - |
| `updated_at` | DATETIME | `NOT NULL` | - | - |

### `comment`

*Reprezentuje dyskusji lub notatkę do konkretnego zadania.*

| Nazwa | Typ | Ograniczenia | Klucz obcy | Dodatkowe info |
| --- | --- | --- | --- | --- |
| `id` | INTEGER | `PRIMARY KEY AUTOINCREMENT` | - | - |
| `task_id` | INTEGER | `NOT NULL` | `task(id) ON DELETE CASCADE` | - |
| `author_id` | INTEGER | `NOT NULL` | `auth_user(id) ON DELETE CASCADE` | - |
| `content` | TEXT | `NOT NULL` | - | - |
| `created_at` | DATETIME | `NOT NULL` | - | - |
| `updated_at` | DATETIME | `NOT NULL` | - | - |

### `auth_user` (wbudowana w Django)

*Reprezentuje użytkownika systemu.*

| Nazwa | Typ | Ograniczenia | Klucz obcy | Dodatkowe info |
| --- | --- | --- | --- | --- |
| `id` | INTEGER | `PRIMARY KEY AUTOINCREMENT` | - | - |
| `password` | VARCHAR(128) | `NOT NULL` | - | - |
| `last_login` | DATETIME | `NULL` | - | - |
| `is_superuser` | BOOLEAN | `NOT NULL` | - | - |
| `username` | VARCHAR(150) | `NOT NULL`, `UNIQUE` | - | - |
| `first_name` | VARCHAR(150) | `NOT NULL` | - | - |
| `last_name` | VARCHAR(150) | `NOT NULL` | - | - |
| `email` | VARCHAR(254) | `NOT NULL` | - | - |
| `is_staff` | BOOLEAN | `NOT NULL` | - | - |
| `is_active` | BOOLEAN | `NOT NULL` | - | - |
| `date_joined` | DATETIME | `NOT NULL` | - | - |