# Параллельная загрузка

```go
package main

import (
	"io"
	"net/http"
	"sync"
)

func fetchAll(urls []string) []string {
	var results []string
	var wg sync.WaitGroup

	for _, url := range urls {
		go func() {
			wg.Add(1)
			resp, _ := http.Get(url)
			defer resp.Body.Close()

			body, _ := io.ReadAll(resp.Body)
			results = append(results, string(body))
			wg.Done()
		}()
	}

	wg.Wait()
	return results
}
```

> [!success]- Решение
> **Синхронизация:**
> 1. `wg.Add(1)` **внутри** горутины — race с `wg.Wait()`: Wait может увидеть счетчик 0 и вернуться до того, как горутины вообще стартовали. `Add` всегда вызывается **до** `go`
> 2. `results = append(results, ...)` из многих горутин без мьютекса — **data race** (append читает и пишет заголовок среза). Мьютекс или запись по индексу в заранее созданный срез
> 3. До Go 1.22 замыкание захватывает одну переменную `url` → все горутины скачали бы последний URL (в 1.22+ исправлено на уровне языка, но проговорить надо)
>
> **Падения:**
> 4. Ошибка `http.Get` игнорируется: при ошибке `resp == nil` → паника на `resp.Body.Close()`
>
> **Ресурсы:**
> 5. Нет лимита горутин — на 100k URL создадим 100k горутин и соединений (нужен семафор/worker pool)
> 6. Нет таймаутов и контекста
>
> **Логика:**
> 7. Порядок в `results` недетерминирован — если важно соответствие url→результат, писать по индексу
> 8. `wg.Done()` лучше через `defer` — иначе при панике счетчик не уменьшится
>
> Исправленная версия:
>
> ```go
> func fetchAll(ctx context.Context, urls []string) ([]string, error) {
> 	results := make([]string, len(urls)) // запись по индексу — без мьютекса
> 	g, ctx := errgroup.WithContext(ctx)
> 	g.SetLimit(10)
>
> 	client := &http.Client{Timeout: 5 * time.Second}
>
> 	for i, url := range urls {
> 		g.Go(func() error {
> 			req, err := http.NewRequestWithContext(ctx, http.MethodGet, url, nil)
> 			if err != nil {
> 				return err
> 			}
> 			resp, err := client.Do(req)
> 			if err != nil {
> 				return err
> 			}
> 			defer resp.Body.Close()
>
> 			body, err := io.ReadAll(resp.Body)
> 			if err != nil {
> 				return err
> 			}
> 			results[i] = string(body)
> 			return nil
> 		})
> 	}
>
> 	if err := g.Wait(); err != nil {
> 		return nil, err
> 	}
> 	return results, nil
> }
> ```
>
> Три вещи, которые стоит проговорить вслух по этой версии:
>
> - `results[i] = ...` из разных горутин **не требует мьютекса**: каждая пишет в свою ячейку, а сам заголовок среза не меняется. Мьютекс нужен был только из-за `append`
> - замыкание берет `i` и `url` прямо из `range` — это корректно с **Go 1.22+**. На старых версиях их пришлось бы передавать параметрами
> - `errgroup.WithContext` отменяет общий ctx при первой ошибке, поэтому остальные запросы обрываются, а не дорабатывают впустую
