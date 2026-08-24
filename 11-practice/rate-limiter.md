# Rate limiter

Напишите rate limiter: функция должна обрабатывать поток задач, но не более N запусков в секунду.

```go
func main() {
	jobs := make(chan int)
	go func() {
		for i := 0; i < 10; i++ {
			jobs <- i
		}
		close(jobs)
	}()

	// обработать jobs со скоростью не более 5 задач в секунду
}
```

> [!success]- Решение
> ```go
> func main() {
> 	jobs := make(chan int)
> 	go func() {
> 		for i := 0; i < 10; i++ {
> 			jobs <- i
> 		}
> 		close(jobs)
> 	}()
>
> 	const rps = 5
> 	limiter := time.NewTicker(time.Second / rps)
> 	defer limiter.Stop()
>
> 	for job := range jobs {
> 		<-limiter.C // ждем «токен»
> 		fmt.Println(time.Now().Format("15:04:05.000"), "processing", job)
> 	}
> }
> ```
>
> Тикер выдает «токен» каждые 200мс — читая из `limiter.C` перед задачей, получаем равномерные ≤5 запусков в секунду. Обязательно `defer limiter.Stop()`, иначе тикер утекает.
>
> Продолжение: как разрешить **бёрсты** (например, до 5 сразу, потом равномерно)? — токен-бакет: буферизованный канал на 5 токенов, который наполняется тикером:
>
> ```go
> const burst = 5
>
> tokens := make(chan struct{}, burst)
> for range burst {
> 	tokens <- struct{}{} // ведро полное на старте
> }
>
> refill := time.NewTicker(time.Second / rps)
> defer refill.Stop()
>
> go func() {
> 	for range refill.C {
> 		select {
> 		case tokens <- struct{}{}:
> 		default: // ведро полное — токен сгорает
> 		}
> 	}
> }()
> // перед задачей: <-tokens
> ```
> Именно `time.NewTicker` + `Stop`, а не `time.Tick`: у `time.Tick` нет способа остановить тикер, и в документации он прямо помечен как пригодный только для программ, живущих до конца процесса. На ревью это ловят.
>
> В проде — `golang.org/x/time/rate`, он умеет и лимит, и бёрст, и `Wait(ctx)`.
