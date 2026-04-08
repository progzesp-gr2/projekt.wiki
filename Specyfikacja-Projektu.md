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

### Elementy Frontendu związene ze Scrumem:
Ogólna tabalica backlog
Interfejs do tworzenia zadań:
 * nadawanie zadań sobie i innym
 * nadawanie priorytetów (krytyczne, pilne, ważne, neutralne)
 * dodawanie typu zadania (bug, feature, documentation, question)
 * oznaczania zadań (wykonane, w toku)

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

## `Backend Server`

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
Może coś w tym stylu?  

| typ         | Atrubut  | przykład |
| -------     | -------- | -------  |
| Primary Key | id       | 1        |
| Varchar(16) | name     | Mike     |

