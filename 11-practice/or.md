# or-канал

Напишите `or`: возвращаемый канал закрывается, как только **любой** из входных стал доступен для чтения или закрыт. В `main` ниже должно получиться ~1 секунда, не час.

```go
func or(channels ...<-chan struct{}) <-chan struct{} {
	// ваш код
}

func main() {
	sig := func(after time.Duration) <-chan struct{} {
		c := make(chan struct{})
		go func() {
			defer close(c)
			time.Sleep(after)
		}()
		return c
	}

	start := time.Now()
	<-or(
		sig(2*time.Hour),
		sig(5*time.Minute),
		sig(1*time.Second),
		sig(1*time.Hour),
		sig(1*time.Minute),
	)
	fmt.Println(time.Since(start))
}
```

> [!success]- Решение
> ```go
> func or(channels ...<-chan struct{}) <-chan struct{} {
> 	switch len(channels) {
> 	case 0:
> 		c := make(chan struct{})
> 		close(c)
> 		return c
> 	case 1:
> 		return channels[0]
> 	}
>
> 	done := make(chan struct{})
> 	var once sync.Once
> 	closeDone := func() { once.Do(func() { close(done) }) }
>
> 	for _, ch := range channels {
> 		go func() {
> 			select {
> 			case <-ch:
> 				closeDone()
> 			case <-done:
> 			}
> 		}()
> 	}
> 	return done
> }
> ```
>
> На каждый вход — горутина. Кто первый прочитал (или увидел close), закрывает `done`. Остальные выходят по `case <-done`, а не висят до своего часа. `sync.Once` нужен, чтобы два победителя не закрыли `done` дважды.
>
> Замыкание берёт `ch` прямо из `range` — с Go 1.22 переменная цикла своя на каждой итерации. На версиях до 1.22 канал нужно было передавать параметром: `go func(ch <-chan struct{}){...}(ch)`.
>
> Наивный цикл `for _, ch := range channels { <-ch }` ждёт каналы **по очереди** — тогда «1 секунда» окажется в конце списка и программа уснёт на часы. `select` с `time.After` внутри or — тоже ловушка: искусственный таймаут ломает условие.
>
> Пустой `or()` закрываем сразу: читать не из чего. Один канал можно вернуть как есть, без лишней горутины.
>
> Ограничение этой реализации: по одной горутине на вход, они живут, пока не сработает `done`. Для десятков каналов нормально; для тысяч — рекурсивный `or` в стиле Rob Pike (дерево `select` из двух).
