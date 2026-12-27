# Конспект 11. Стандартная библиотека и контекст

> **Источник:** Джон Боднер, «Go: идиомы и паттерны проектирования», 2-е изд. — главы 13 (с. 365–396) и 14 (с. 397–418).
> **Навигация:** [Конспект 10. Конкурентность](10-concurrency.md) ← | → [Конспект 12. Тестирование, reflect, unsafe, cgo](12-testing-deep-dive.md)

---

# Часть I. Стандартная библиотека (глава 13)

## 1. Пакет io

### io.Reader и io.Writer

```go
type Reader interface {
    Read(p []byte) (n int, err error)
}
type Writer interface {
    Write(p []byte) (n int, err error)
}
```

- Второй и третий по частоте интерфейсы Go (первый — `error`).
- `Read` модифицирует переданный срез вместо возврата нового. Причины дизайна:
  1. **контроль памяти:** буфер создаётся один раз и переиспользуется (даже из пула буферов); возврат `[]byte` требовал бы выделения в куче на каждый вызов — нагрузка на сборщик мусора;
  2. значение `n` показывает, сколько байтов заполнено — обрабатывать `buf[:n]`;
  3. конец данных — сигнальная ошибка `io.EOF` (не настоящая ошибка); неожиданное окончание — `io.ErrUnexpectedEOF`.
- Особенность `Read`: при ошибке сначала обрабатывать прочитанные байты, потом проверять ошибку (данные могут быть возвращены вместе с ошибкой).
- Пример типового использования:

```go
func countLetters(r io.Reader) (map[string]int, error) {
    buf := make([]byte, 2048)
    out := map[string]int{}
    for {
        n, err := r.Read(buf)
        for _, b := range buf[:n] { /* обработка */ }
        if err == io.EOF { return out, nil }
        if err != nil { return nil, err }
    }
}
```

### Декораторы и вспомогательные функции

- Реализации `io.Reader` состыковываются цепочкой (паттерн «Декоратор»): `strings.NewReader(s)`, `gzip.NewReader(r)` поверх `*os.File`; функция возвращает reader и замыкание для закрытия ресурсов.
- Функции пакета io: `io.Copy(dst, src)`; `io.MultiReader` (последовательное чтение нескольких readers); `io.LimitReader` (ограничение числа байтов); `io.MultiWriter` (запись в несколько writers); `io.ReadAll` (всё в срез байтов — только для малых объёмов).
- Прочие интерфейсы с одним методом: `io.Closer` (`Close() error`; вызывать через `defer`; **не применять defer в цикле** — срабатывает только при выходе из функции; в цикле закрывать в конце каждой итерации и при выходе по ошибке); `io.Seeker` (`Seek` с константами `io.SeekStart/Current/End`; параметр `whence` — тип `int`, недосмотр дизайна).
- Комбинированные интерфейсы: `io.ReadCloser`, `io.ReadWriter`, `io.ReadWriteCloser` и др. — использовать их в сигнатурах вместо конкретных типов: универсальность + явное выражение намерения.
- `io.NopCloser(r)` — добавляет пустой `Close()` к reader'у через **встраивание**:

  ```go
  type nopCloser struct { io.Reader }
  func (nopCloser) Close() error { return nil }
  ```

  Паттерн «встраивание для соответствия интерфейсу» — применять для оснащения типа недостающими методами. (Исключение из правила «не возвращать интерфейсы» — стабильный адаптер стандартной библиотеки.)
- Файлы: `os.ReadFile`/`os.WriteFile` — малые объёмы; `os.Create/NewFile/Open/OpenFile` — большие; `*os.File` реализует `io.Reader` и `io.Writer`.

## 2. Пакет time

- `time.Duration` — int64, наносекунды; константы `time.Hour`, `time.Minute`, … — образец полезных типизированных констант: `d := 2*time.Hour + 30*time.Minute`; парсинг строк `"2h45m"` — `time.ParseDuration`; методы `String`, `Truncate`, `Round` и преобразования в единицы.
- `time.Time` — момент времени с часовым поясом. `time.Now()`, `time.Parse`, метод `Format`.
- **Сравнение моментов: не `==`, а методы `Equal`, `After`, `Before`** — из-за информации о часовом поясе.
- Форматирование: уникальная схема Go — образцовая дата **01/02 03:04:05PM ’06 -0700** (`January 2, 2006, 3:04:05PM MST`; числа 1–7 по порядку). Константы для частых форматов (`time.RFC822Z` и др.).
- Методы: `Day/Month/Year/Hour/Minute/Second/Weekday/Clock/Date`, `Sub` (Duration), `Add` (Time + Duration), `AddDate`, `Truncate`, `Round`. Все методы принимают приёмник по значению — `time.Time` не изменяется.
- **Монотонное время:** системное время может скачкообразно смещаться (летнее время, секунды координации, NTP). Таймеры и `time.Now()` автоматически используют монотонное время; `Sub` считает по монотонному времени, если оба момента получены через `Now()`.
- Таймеры: `time.After` (однократно), `time.Tick` (интервально; **только простые программы** — внутренний тикер не останавливается и не собирается мусорщиком), `time.NewTicker` (останавливаемый `*time.Ticker`), `time.AfterFunc` (отложенный вызов функции).

## 3. Пакет encoding/json

- Маршалинг — Go → JSON (`json.Marshal`); демаршалинг — JSON → Go (`json.Unmarshal(data, &o)` — параметр-указатель: многократное использование структуры и контроль памяти).
- **Теги структур** — метаданные после полей:

  ```go
  type Order struct {
      ID          string    `json:"id"`
      DateOrdered time.Time `json:"date_ordered"`
      CustomerID  string    `json:"customer_id,omitempty"`
      Internal    string    `json:"-"`
  }
  ```

  - без тега: имя поля JSON = имени поля (при демаршалинге без учёта регистра; при маршалинге — с заглавной, т.к. поля экспортируемые);
  - рекомендация: теги указывать всегда явно;
  - `-` — исключить поле; `omitempty` — исключить пустое (срез/отображение нулевой длины — пустые, нулевая структура — **не** пустая);
  - теги компилятор не проверяет, проверяет `go vet`;
  - поля должны быть экспортируемыми.
- Философия тегов: в отличие от Java-аннотаций, теги никогда не обрабатываются автоматически — только при передаче структуры в функцию; ясность важнее лаконичности.

### Декодер и кодировщик

- `json.Marshal`/`Unmarshal` работают со срезами байтов; для потоков — `json.NewEncoder(io.Writer)` и `json.NewDecoder(io.Reader)`.
- Чтение потока JSON-объектов (JSON Lines, массив без загрузки целиком):

  ```go
  dec := json.NewDecoder(strings.NewReader(streamData))
  for {
      err := dec.Decode(&t)
      if err != nil {
          if errors.Is(err, io.EOF) { break }
          panic(err)
      }
      // обработка t
  }
  ```

- Запись потока — `enc.Encode(t)` в цикле (в `bytes.Buffer`, файл, соединение).

### Нестандартный маршалинг

- Вариант 1 — пользовательский тип для поля с реализацией `json.Marshaler`/`json.Unmarshaler` (методы `MarshalJSON`/`UnmarshalJSON`); встраивание `time.Time` сохраняет остальные методы. Недостаток: формат JSON определяет тип поля структуры.
- Вариант 2 — методы на самой структуре с трюком «дубликата»:

  ```go
  func (o Order) MarshalJSON() ([]byte, error) {
      type Dup Order          // без методов — иначе бесконечная рекурсия
      tmp := struct {
          DateOrdered string `json:"date_ordered"`
          Dup
      }{Dup: (Dup)(o)}
      tmp.DateOrdered = o.DateOrdered.Format(time.RFC822Z)
      return json.Marshal(tmp)
  }
  ```

  Поле с тем же именем во вмещающей анонимной структуре затеняет поле встроенной — переопределяется только нестандартное поле.
- Рекомендация при сложных форматах: **две структуры** — JSON-совместимая и бизнес-тип с копированием между ними; бизнес-логика не зависит от протокола.
- Не использовать `map[string]any` для реальных данных — только для экспериментов; типы документируют данные.
- `encoding/gob` и `net/rpc` — не применять: формат связи только для Go; для удалённых вызовов — стандартные протоколы (gRPC), чтобы сервисы были доступны из других языков.

## 4. Пакет net/http

### Клиент

```go
client := &http.Client{Timeout: 30 * time.Second}   // свой клиент, не DefaultClient
req, err := http.NewRequestWithContext(ctx, http.MethodGet, url, nil)
req.Header.Add("X-My-Client", "Learning Go")
res, err := client.Do(req)
defer res.Body.Close()
if res.StatusCode != http.StatusOK { ... }
err = json.NewDecoder(res.Body).Decode(&data)
```

- `DefaultClient` и функции `http.Get/Head/Post` — без тайм-аутов; в реальных приложениях не использовать.
- Один экземпляр `http.Client` обрабатывает множество одновременных запросов (горутины).
- `res.Body` — `io.ReadCloser`; совместим с `json.Decoder`.

### Сервер

```go
s := http.Server{
    Addr:         ":8080",
    ReadTimeout:  30 * time.Second,
    WriteTimeout: 90 * time.Second,
    IdleTimeout:  120 * time.Second,
    Handler:      HelloHandler{},
}
s.ListenAndServe()   // http.ErrServerClosed — штатное завершение
```

- Обработчик — `http.Handler` (`ServeHTTP(ResponseWriter, *Request)`).
- Порядок вызовов `ResponseWriter`: `Header()` (заголовки) → `WriteHeader(код)` (можно опустить для 200) → `Write(тело)`. Коды состояния — нетипизированные константы (`http.StatusOK` и др.).
- **Тайм-ауты сервера задавать обязательно** (по умолчанию отсутствуют) — защита от вредоносных и некорректных клиентов.
- Маршрутизация — `http.NewServeMux()`: `Handle(путь, handler)`, `HandleFunc(путь, функция)` (функция → `http.HandlerFunc`); Go 1.22: методы HTTP и переменные пути — `"GET /hello/{name}"`, значение — `r.PathValue("name")`.
- Функции `http.Handle/HandleFunc/ListenAndServe` — работают с глобальным `DefaultServeMux` и сервером без тайм-аутов; сторонние модули могут регистрировать свои обработчики в нём; применять только в тестовых программах.
- Вложенные маршрутизаторы: `mux.Handle("/person/", http.StripPrefix("/person", person))`.

### Промежуточный слой

```go
func RequestTimer(h http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        start := time.Now()
        h.ServeHTTP(w, r)
        slog.Info("request time", "path", r.URL.Path, "duration", time.Since(start))
    })
}

func TerribleSecurityProvider(password string) func(http.Handler) http.Handler {
    return func(h http.Handler) http.Handler {
        return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
            if r.Header.Get("X-Secret-Password") != password { /* 401 */ return }
            h.ServeHTTP(w, r)
        })
    }
}

mux.Handle("/hello", terribleSecurity(RequestTimer(handlerFunc)))
wrappedMux := terribleSecurity(RequestTimer(mux))   // на весь маршрутизатор
```

- Функция `func(http.Handler) http.Handler`; настраиваемые промежуточные слои — фабрика, возвращающая такую функцию (замыкание в замыкании).
- Сторонние библиотеки: `alice` (цепочки), `gorilla mux`, `chi` (идиоматичны — используют `http.Handler`); фреймворки Echo, Gin — с адаптерами для `http.Handler`.

### http.ResponseController (Go 1.20)

- Способ развития API без изменения интерфейса: конкретный тип-обёртка с новыми методами:

  ```go
  rc := http.NewResponseController(rw)
  err = rc.Flush()
  if err != nil && !errors.Is(err, http.ErrNotSupported) { ... }
  ```

- Отсутствие поддержки — ошибка `http.ErrNotSupported`; проверка — стандартная, без утверждений типа. Сюда же относятся `SetReadDeadline`/`SetWriteDeadline`. Вероятный образец для будущего развития `http.ResponseWriter`.

## 5. Структурированное журналирование: log/slog (Go 1.21)

- Мотивация: миллионы пользователей требуют машинно-обрабатываемых журналов; раздробленность сторонних решений (zap, logrus, go-kit log) мешает управлять выводом и уровнями; стандартное решение — для совместимости модулей.
- Решения дизайна: отдельный пакет (не расширение `log` — сразу видно `slog.Info` vs `log.Print`); масштабируемый API.

```go
slog.Debug("debug log message")     // DEBUG по умолчанию не выводится
slog.Info("user login", "id", userID, "login_count", loginCount)
// 2023/04/20 23:36:38 INFO user login id=fred login_count=20

options := &slog.HandlerOptions{Level: slog.LevelDebug}
handler := slog.NewJSONHandler(os.Stderr, options)
mySlog := slog.New(handler)
```

- Пары «ключ — значение» после сообщения; уровни Debug/Info/Warn/Error.
- Настройка: `slog.HandlerOptions{Level}` + `slog.NewJSONHandler(w, options)` (или текстовый) + `slog.New`; свой формат — своя реализация `slog.Handler`.
- Производительность: `LogAttrs(ctx, level, msg, slog.String("id", v), slog.Time(...), slog.Any(...))` — меньше выделений памяти, чем чередование ключей/значений.
- Мост к старому пакету: `slog.NewLogLogger(mySlog.Handler(), slog.LevelDebug)` → `log.Logger`.

---

# Часть II. Контекст (глава 14)

## 6. Назначение и правила

- Задача: метаданные запроса — данные для обработки (идентификаторы отслеживания) и сигналы прекращения обработки. Локальные переменные потока в Go неприменимы (у горутин нет идентификаторов; неявность «магии»).
- Контекст — экземпляр интерфейса `context.Context`, передаваемый **явно первым параметром** (соглашение, парное к «error — последнее возвращаемое значение»):

  ```go
  func logic(ctx context.Context, info string) (string, error)
  ```

- Создание: `context.Background()` — корневой (точка входа программы); `context.TODO()` — временная заглушка на этапе разработки, в окончательном коде недопустима.
- Все дополнения — **обёртыванием** родительского контекста дочерним; контекст неизменяем; передача — только вниз по слоям, никогда наверх.

## 7. Контекст и HTTP

- `http.Request`: `Context()` — извлечь; `WithContext(ctx)` — новый запрос с новым контекстом (в интерфейс `http.Handler` параметр добавить нельзя — обязательство совместимости).

```go
func Middleware(handler http.Handler) http.Handler {
    return http.HandlerFunc(func(rw http.ResponseWriter, req *http.Request) {
        ctx := req.Context()
        // обернуть контекст значениями
        req = req.WithContext(ctx)
        handler.ServeHTTP(rw, req)
    })
}
```

- Исходящий запрос: `http.NewRequestWithContext(ctx, метод, url, body)` — тайм-ауты и отмена родительского контекста распространяются на вызов другого сервиса (клиент стандартной библиотеки поддерживает отмену).

## 8. Значения в контексте

- `context.WithValue(родитель, ключ, значение)`; чтение — `ctx.Value(ключ)`, приведение типа — «запятая-ok»: `myVal, ok := ctx.Value(key).(int)`.
- Ограничения: поиск по цепочке — линейный; десятки значений на запрос — повод для рефакторинга; значение любого типа, ключ — сравнимого типа.
- **Ключи — не строки и не экспортируемые типы** (конфликты между пакетами, трудноотлаживаемые проблемы). Два паттерна гарантии уникальности:
  1. неэкспортируемый тип на базе `int` + неэкспортируемые константы через iota (для набора связанных ключей);
  2. неэкспортируемый тип — пустая структура `type userKey struct{}` (для единственного ключа).
- Доступ — через функции-обёртки: `ContextWithUser(ctx, user)` (префикс `ContextWith…`), `UserFromContext(ctx)` (суффикс `…FromContext`) с идиомой «запятая-ok».
- Правила применения значений:
  - данные, нужные бизнес-логике, — извлекать из контекста и **передавать явными параметрами**;
  - в контексте оставлять только служебную информацию, проходящую сквозь стандартные API (пример: GUID отслеживания — промежуточный слой кладёт в контекст, `Logger.Log(ctx, msg)` и декоратор исходящих запросов достают оттуда; бизнес-логика ничего не знает об отслеживании — внедрение зависимостей из конспекта 6).

## 9. Отмена

```go
ctx, cancelFunc := context.WithCancel(parent)
defer cancelFunc()
```

- `WithCancel` возвращает дочерний контекст и `CancelFunc`. **Функцию отмены вызывать всегда** (при успехе и при ошибке) — иначе утечка памяти и горутин; повторные вызовы безвредны.
- Обнаружение: метод `Done()` возвращает канал `struct{}` (пустая структура — ноль памяти); при отмене канал закрывается → закрытый канал всегда читаем. У неотменяемого контекста `Done()` возвращает `nil` — чтение из него вне select приведёт к зависанию.
- Координация горутин: каждая горутина пишет в общий канал через for-select с ветвью `ctx.Done()`; при сбое одной горутины она вызывает `cancelFunc()` — остальные завершаются; основная горутина выходит из цикла по `Done` и ждёт всех через `WaitGroup`.
- Причина отмены: `context.WithCancelCause(parent)` — функция отмены принимает ошибку; `context.Cause(ctx)` возвращает ошибку первого вызова отмены (функция, а не метод — развитие API с минимальным влиянием на существующий код, Go 1.20).

## 10. Контексты с ограниченным сроком действия

- Ограничения нагрузки сервера: число одновременных запросов (число горутин), размер очереди (буферизованные каналы), время выполнения запроса (контекст).
- `context.WithTimeout(parent, duration)` — отмена через промежуток; `context.WithDeadline(parent, момент)` — отмена в момент времени; оба возвращают контекст и функцию немедленной отмены (её вызывать хотя бы раз — через defer). Момент в прошлом — уже отменённый контекст.
- Метод `Deadline()` возвращает момент и признак установленности («запятая-ok»).
- **Дочерний тайм-аут ограничен родительским:** родитель 2 с, дочерний 3 с → отмена через 2 с.
- Метод `Err()`: `nil` — активен; `context.Canceled` — явная отмена; `context.DeadlineExceeded` — тайм-аут.
- Для пользовательской ошибки по тайм-ауту — `context.WithTimeoutCause` / `context.WithDeadlineCause`; либо обернуть контекст с тайм-аутом в `WithCancelCause` и defer-ить обе функции отмены.

## 11. Обработка отмены в собственном коде

- Обычно не требуется: передавайте контекст в вызовы HTTP/БД — библиотеки управляют отменой сами.
- Два случая собственной обработки:
  1. for-select — добавить ветвь `case <-ctx.Done():` (выход даже если другие горутины не обработали отмену);
  2. длительные вычисления — периодическая проверка:

     ```go
     for {
         if err := context.Cause(ctx); err != nil {
             return partialResult, err   // или значение по умолчанию
         }
         // прикладная логика
     }
     ```

---

## Схема: цепочка контекстов

```
 context.Background()
   |
   +-- WithTimeout(2s)  ----> cancel (defer)   [родитель]
         |
         +-- WithTimeout(3s)  -> cancel (defer)  [дочерний]
         |
         +-- WithCancelCause    -> cancel(err)   [причина отмены]
         |
         +-- WithValue(key, val)                 [значения - только вниз]

 ctx.Done()  --закрытие--> все ветви case <-ctx.Done() срабатывают
 ctx.Err()   = context.Canceled | context.DeadlineExceeded
 context.Cause(ctx) = ошибка первого cancelFunc(err)
```

---

## Резюме глав

1. Интерфейсы io — минимум памяти (буфер переиспользуется), конец данных — `io.EOF`; декораторы и однометодные интерфейсы — основа компонуемости ввода-вывода.
2. `time`: Duration с константами, Time с часовым поясом (сравнение — Equal/After/Before), формат-образец 01/02 03:04:05PM ’06 -0700, автоматическое монотонное время для таймеров.
3. JSON: теги структур (`-`, `omitempty`), Decoder/Encoder для потоков, нестандартные поля — через типы-обёртки или трюк «дубликата»; для сложных форматов — два типа (JSON- и бизнес-).
4. net/http: свой `Client` с тайм-аутом, `Server` с обязательными тайм-аутами, `ServeMux` (Go 1.22 — методы и переменные пути), промежуточный слой `func(http.Handler) http.Handler`, `ResponseController` как способ развития API.
5. log/slog — стандартное структурированное журналирование с уровнями, обработчиками JSON/текст и оптимизированным LogAttrs.
6. Контекст передаётся явно первым параметром, дополняется только обёртыванием и только вниз по слоям; ключи значений — неэкспортируемые типы; бизнес-данные — явными параметрами.
7. Отмена — `WithCancel`/`WithCancelCause` + defer cancel; тайм-ауты — `WithTimeout`/`WithDeadline` (дочерний ограничен родительским); обнаружение — `Done`, `Err`, `Cause`.

---

**Далее:** [Конспект 12. Тестирование, reflect, unsafe, cgo](12-testing-deep-dive.md)
