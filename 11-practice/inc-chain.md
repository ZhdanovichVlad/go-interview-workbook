# Цепочка inc

`inc` читает число из канала, пишет `n+1` в новый и закрывает его. В `main` соберите цепочку длины `n`, чтобы программа не запаниковала.

```go
func main() {
	first := make(chan int)
	var last <-chan int
	n := 10

	// соберите цепочку: last = inc(inc(...inc(first)))

	first <- 0
	close(first)
	if n != <-last {
		panic("wrong code")
	}
}

func inc(in <-chan int) <-chan int {
	// ваш код
}
```

> [!success]- Решение
> ```go
> func inc(in <-chan int) <-chan int {
> 	out := make(chan int)
> 	go func() {
> 		defer close(out)
> 		for v := range in {
> 			out <- v + 1
> 		}
> 	}()
> 	return out
> }
>
> func main() {
> 	first := make(chan int)
> 	last := (<-chan int)(first)
> 	n := 10
>
> 	for i := 0; i < n; i++ {
> 		last = inc(last)
> 	}
>
> 	first <- 0
> 	close(first)
> 	if n != <-last {
> 		panic("wrong code")
> 	}
> }
> ```
>
> `0` проходит через десять `inc` и становится `10`. Каждая стадия — своя горутина, иначе цепочка из небуферизованных каналов сразу упрётся в deadlock.
>
> `for v := range in` сам закончится, когда закроют вход, и закроет выход — так close «проталкивается» по пайплайну. Если закрыть `out` не после чтения, а сразу, следующий `inc` получит zero value.
>
> Частая ошибка: руками написать три `inc` вместо цикла по `n`. Или забыть `close(first)` — тогда `range` в первом `inc` повиснет, `main` не дождётся `<-last`.
