# HTTP-прокси

```go
package main

import (
	"io"
	"net/http"
)

var visits = make(map[string]int)

func handleProxy(w http.ResponseWriter, r *http.Request) {
	url := r.URL.Query().Get("url")

	visits[url]++

	resp, err := http.Get(url)
	if err != nil {
		http.Error(w, err.Error(), http.StatusBadRequest)
	}

	body, _ := io.ReadAll(resp.Body)

	w.WriteHeader(http.StatusOK)
	w.Header().Set("Content-Type", "text/plain")
	w.Write(body)
}

func main() {
	http.HandleFunc("/proxy", handleProxy)
	http.ListenAndServe(":8080", nil)
}
```

> [!success]- Решение
> **Падает:**
> 1. После `http.Error(...)` нет `return` — код продолжает выполняться, `resp == nil` → **nil pointer dereference** при `resp.Body`
>
> **Race:**
> 2. `visits[url]++` — глобальная мапа без мьютекса, а каждый запрос обрабатывается в **своей горутине** → `fatal error: concurrent map writes` (не ловится recover). Нужен `sync.Mutex` или `atomic` + `sync.Map`
>
> **Утечки/ресурсы:**
> 3. `resp.Body` нигде не закрывается → утечка соединений (пул keep-alive не переиспользуется)
> 4. `http.Get` — без таймаута (`http.DefaultClient` не имеет Timeout) и без контекста запроса. Нужно `http.NewRequestWithContext(r.Context(), ...)` + клиент с таймаутом
> 5. `io.ReadAll` без лимита — злоумышленник подсунет гигантский URL-ответ → OOM. Нужен `io.LimitReader`
>
> **Безопасность:**
> 6. **SSRF** — сервер ходит по произвольному URL от пользователя (можно заставить сходить в internal-сеть, метаданные облака и т.д.)
> 7. `err.Error()` наружу — утечка внутренней информации
>
> **Логика/стиль:**
> 8. `w.Header().Set(...)` **после** `w.WriteHeader(...)` — заголовок не применится: хедеры фиксируются в момент WriteHeader
> 9. Не проверяется пустой `url`, не проверяется метод запроса
> 10. Ошибки `io.ReadAll` и `http.ListenAndServe` игнорируются
>
> Исправленный каркас:
>
> ```go
> var (
> 	mu     sync.Mutex
> 	visits = make(map[string]int)
> )
>
> var client = &http.Client{Timeout: 10 * time.Second}
>
> func handleProxy(w http.ResponseWriter, r *http.Request) {
> 	url := r.URL.Query().Get("url")
> 	if url == "" {
> 		http.Error(w, "url is required", http.StatusBadRequest)
> 		return
> 	}
> 	// + валидация URL по allowlist (защита от SSRF)
>
> 	mu.Lock()
> 	visits[url]++
> 	mu.Unlock()
>
> 	req, err := http.NewRequestWithContext(r.Context(), http.MethodGet, url, nil)
> 	if err != nil {
> 		http.Error(w, "bad url", http.StatusBadRequest)
> 		return
> 	}
>
> 	resp, err := client.Do(req)
> 	if err != nil {
> 		http.Error(w, "upstream error", http.StatusBadGateway)
> 		return
> 	}
> 	defer resp.Body.Close()
>
> 	// заголовки — строго до WriteHeader
> 	w.Header().Set("Content-Type", "text/plain")
> 	w.WriteHeader(http.StatusOK)
>
> 	if _, err := io.Copy(w, io.LimitReader(resp.Body, 10<<20)); err != nil {
> 		// статус уже отправлен, менять его поздно — только логируем
> 		log.Printf("proxy %s: copy body: %v", url, err)
> 	}
> }
> ```
>
> Обрати внимание на последний блок: после `WriteHeader` вернуть клиенту ошибку уже нельзя, поэтому единственное осмысленное действие — записать в лог. Это типичный вопрос «а что делать с ошибкой, если ответ уже начали писать?».
