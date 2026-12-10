# TaskFlow

Niewielka aplikacja do zarządzania zadaniami zespołu. Udostępnia interfejs
przeglądarkowy oraz API opisane w `openapi.yml`.

## Wymagania

- Docker z Compose do uruchomienia projektu
- JDK 21 i Maven 3.6.3+ do lokalnego uruchomienia i testów Java
- Node.js 22, 24 lub 26 oraz npm do testów UI

## Uruchomienie

```sh
docker compose up --build -d
docker compose ps
```

Interfejs: <http://localhost:8080>. Budowanie obrazu uruchamia testy Maven.
Po zmianie kodu ponów `docker compose up --build -d`. Aby zatrzymać aplikację,
użyj `docker compose down`.

Baza H2 zapisuje dane w wolumenie Compose `taskflow-data`, więc dane pozostają
dostępne po restarcie kontenera. Aby wrócić do przykładowych zadań, wykonaj
`docker compose down -v`, a następnie uruchom aplikację ponownie. Ta operacja
usuwa dane zapisane w tym wolumenie. Operacje Git nie resetują bazy.
Nie potrzeba konta ani zewnętrznych usług.

Jeśli używasz dodatkowej kopii projektu, nadaj jej własną nazwę Compose,
na przykład `docker compose -p taskflow-kopia up --build -d`.
Późniejsze polecenia `ps` i `down` dla tej kopii uruchamiaj z tym samym `-p`.
Przed uruchomieniem drugiej kopii zatrzymaj pierwszą, bo obie używają portu 8080.

Lokalnie, bez Dockera, uruchom `mvn test` i `mvn spring-boot:run`. W tym trybie
H2 zapisuje dane w ignorowanym przez Git katalogu `data/`.

## API

| Operacja | Metoda i ścieżka |
| --- | --- |
| Lista, opcjonalnie `?status=TODO` | `GET /api/tasks` |
| Utworzenie | `POST /api/tasks` |
| Edycja | `PUT /api/tasks/{id}` |
| Zmiana statusu | `PATCH /api/tasks/{id}/status` |
| Usunięcie | `DELETE /api/tasks/{id}` |

Statusy: `TODO`, `IN_PROGRESS`, `DONE`. Przykładowe żądanie:

```sh
curl -X POST http://localhost:8080/api/tasks \
  -H 'Content-Type: application/json' \
  -d '{"title":"Przygotować demo","description":"Wersja na piątek"}'
```

Projekt nie zawiera priorytetów ani terminów wykonania.

### OpenAPI w Bruno i Postmanie

Gotowa [specyfikacja OpenAPI](./openapi.yml) opisuje wszystkie pięć endpointów
API i zawiera przykładowe dane dla żądań z treścią. Zaimportuj plik
`openapi.yml` jako OpenAPI w Bruno lub Postmanie, aby utworzyć kolekcję żądań.
Uruchom aplikację przed ich wysłaniem.
GET pobiera całą listę; aby filtrować, dodaj parametr `status` o wartości
`TODO`, `IN_PROGRESS` lub `DONE`. Żądania PUT, PATCH i DELETE używają
parametru `id` z przykładową wartością `1` — przed ich wysłaniem sprawdź przez
GET, czy takie zadanie istnieje, albo podmień ID na właściwe. DELETE usuwa
wskazane zadanie.

## Testy UI

Uruchom aplikację w osobnym terminalu. Następnie:

```sh
npm ci
npx playwright install chromium
npm run test:ui
```

Test UI korzysta z lokalnej aplikacji na porcie 8080. Inny adres można podać
przez `TASKFLOW_BASE_URL`. Testy Playwright i eksploracja przez Playwright MCP
to oddzielne sposoby pracy z przeglądarką.
