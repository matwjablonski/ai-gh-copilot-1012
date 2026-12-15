# Tworzenie zadania w TaskFlow

## Przepływ żądania

1. **Formularz** — [`index.html`](../src/main/resources/static/index.html), formularz `#task-form` ładowany razem z `app.js`. Zawiera ukryte pole `#task-id`, tytuł i opis. Przeglądarka wymaga tytułu i ogranicza jego długość do 255 znaków, a opisu do 2000.
2. **Obsługa formularza** — [`app.js`](../src/main/resources/static/app.js), anonimowy handler `submit` zarejestrowany przez `form.addEventListener`. Blokuje domyślne wysłanie formularza. Gdy `taskId.value` jest puste (tryb tworzenia), wywołuje `api('/api/tasks', ...)` z metodą `POST` i JSON-em `{ title, description }` pobranym z pól. Gdy identyfikator nie jest pusty, ta sama obsługa wykonuje zamiast tego aktualizację metodą `PUT`.
3. **Klient HTTP** — [`app.js`](../src/main/resources/static/app.js), `api(path, options)`. Wywołuje `fetch` z nagłówkiem `Content-Type: application/json`; przy odpowiedzi innej niż 2xx zgłasza błąd z kodem HTTP, a odpowiedź 201 odczytuje jako JSON.
4. **Kontroler** — [`TaskController.java`](../src/main/java/com/taskflow/task/TaskController.java), `create(TaskRequest)`. Połączenie `@RequestMapping("/api/tasks")` i `@PostMapping` mapuje żądanie `POST /api/tasks` na tę metodę. `@RequestBody` wiąże JSON z rekordem [`TaskRequest`](../src/main/java/com/taskflow/task/TaskRequest.java), zawierającym `title` i `description`. Kontroler przekazuje go do `service.create(request)`.
5. **Serwis** — [`TaskService.java`](../src/main/java/com/taskflow/task/TaskService.java), `create(TaskRequest)`. W transakcji tworzy `new Task(request.title(), request.description())`, przekazuje encję do `repository.save(task)` i wynik mapuje przez `TaskResponse.from(...)`. Serwis jest wstrzykiwany do kontrolera przez konstruktor, a repozytorium do serwisu również przez konstruktor.
6. **Repozytorium** — [`TaskRepository.java`](../src/main/java/com/taskflow/task/TaskRepository.java), odziedziczona metoda `save(...)` interfejsu `JpaRepository<Task, Long>`. Implementacja Spring Data JPA zapisuje encję; metoda nie jest osobno zadeklarowana w `TaskRepository`. Encja [`Task`](../src/main/java/com/taskflow/task/Task.java) jest mapowana na tabelę `tasks`, ma identyfikator generowany strategią `IDENTITY` i domyślny status `TODO`. Status jest przechowywany jako tekst. Domyślna konfiguracja wskazuje plikową bazę H2 `./data/taskflow` ([`application.properties`](../src/main/resources/application.properties)).

## Odpowiedź i odświeżenie widoku

[`TaskResponse.from(Task)`](../src/main/java/com/taskflow/task/TaskResponse.java) tworzy odpowiedź z polami `id`, `title`, `description` i `status`. `TaskController.create` zwraca ją w odpowiedzi **201 Created** z nagłówkiem `Location: /api/tasks/{id}`.

Po pomyślnym `api(...)` handler formularza nie wykorzystuje zwróconego obiektu: wywołuje `resetForm()`, a następnie `loadTasks()` w [`app.js`](../src/main/resources/static/app.js). `loadTasks()` pobiera listę przez `GET /api/tasks`, opcjonalnie z aktualnym filtrem statusu, po czym przekazuje ją do `render(tasks)`. Żądanie GET obsługuje `TaskController.list`, który wywołuje `TaskService.list`; serwis wybiera odpowiednią metodę odczytu `TaskRepository` i mapuje wyniki na `TaskResponse`. Dlatego nowe zadanie może nie być widoczne przy filtrze innym niż `TODO`.

Jeśli żądanie utworzenia się nie powiedzie, handler wyświetla komunikat błędu i nie resetuje formularza. Błąd ponownego pobrania listy jest obsługiwany osobno przez `loadTasks()`, które wyświetla komunikat po wcześniejszym zresetowaniu formularza.

Ograniczenia pól wynikają z formularza HTML: `TaskController.create` i `TaskService.create` nie zawierają osobnej walidacji tytułu ani opisu, więc sam interfejs API nie wymusza tych reguł w pokazanej ścieżce.
