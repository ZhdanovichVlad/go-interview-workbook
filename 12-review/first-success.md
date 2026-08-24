# Первый успешный результат

```go
package main

func fetch(url string) string {
	// долгий сетевой запрос
	return "data from " + url
}

func firstResult(urls []string) string {
	results := make(chan string)

	for _, url := range urls {
		go func(url string) {
			results <- fetch(url)
		}(url)
	}

	return <-results
}
```

> [!success]- Решение
> Классическая **утечка горутин**:
>
> 1. Канал небуферизованный, а читатель забирает **только одно** значение. Остальные N-1 горутин навсегда зависают на `results <- ...` — они никогда не завершатся и держат память (сама горутина, ее стек, замыкание, буферы ответа). На сервере такая функция на каждый запрос — медленное «протекание» памяти до OOM
> 2. Нет обработки ошибок fetch и нет таймаута — если все fetch зависли, `<-results` заблокирует вызывающего навсегда
>
> Исправления (любое из):
>
> ```go
> // 1. Минимальное: буфер на все горутины — писать всегда есть куда,
> //    поэтому ни одна не зависнет на отправке
> results := make(chan string, len(urls))
>
> // 2. Правильное: контекст, чтобы проигравшие не доделывали работу впустую
> func fetch(ctx context.Context, url string) (string, error) { /* ... */ }
>
> func firstResult(ctx context.Context, urls []string) (string, error) {
> 	ctx, cancel := context.WithCancel(ctx)
> 	defer cancel() // отменяем проигравших при любом выходе
>
> 	results := make(chan string, len(urls))
> 	for _, url := range urls {
> 		go func() {
> 			res, err := fetch(ctx, url)
> 			if err != nil {
> 				return
> 			}
> 			results <- res // буфер есть — не заблокируемся
> 		}()
> 	}
>
> 	select {
> 	case res := <-results:
> 		return res, nil
> 	case <-ctx.Done():
> 		return "", ctx.Err()
> 	}
> }
> ```
>
> Здесь важно не обмануть себя: буфер `len(urls)` — это то, что **чинит утечку**, потому что отправка перестает блокировать. Контекст решает другую задачу: он останавливает саму работу внутри `fetch` (обрывает HTTP-запрос), чтобы проигравшие не грузили сеть и БД. Нужны оба.
>
> Частая ошибка в такой «оптимизации» — обернуть отправку в `select` с `ctx.Done()`, но оставить канал небуферизованным и вызвать `fetch` прямо в case:
>
> ```go
> select {
> case results <- fetch(ctx, url): // fetch отработает ПОЛНОСТЬЮ до входа в select
> case <-ctx.Done():
> }
> ```
>
> Go вычисляет отправляемое значение **до** того, как select начнет ждать, так что от долгого `fetch` это не спасает.
>
> Вопрос-продолжение: как **обнаружить** утечку горутин? — `runtime.NumGoroutine()`, pprof `/debug/pprof/goroutine`, в тестах — `goleak`.
