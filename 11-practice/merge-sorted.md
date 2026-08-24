# Слияние отсортированных каналов

`mergeSorted` принимает два канала, из которых значения уже идут по возрастанию, и возвращает один отсортированный. Как merge в сортировке слиянием, только потоки.

```go
func mergeSorted(a, b <-chan int) <-chan int {
	// ваш код
}

func main() {
	a, b := make(chan int), make(chan int)
	go func() { a <- 1; a <- 2; a <- 4; close(a) }()
	go func() { b <- 1; b <- 4; b <- 5; close(b) }()
	for v := range mergeSorted(a, b) {
		fmt.Print(v, " ")
	}
	// 1 1 2 4 4 5
}
```

> [!success]- Решение
> ```go
> func mergeSorted(a, b <-chan int) <-chan int {
> 	out := make(chan int)
> 	go func() {
> 		defer close(out)
>
> 		va, oka := <-a
> 		vb, okb := <-b
> 		for oka && okb {
> 			if va <= vb {
> 				out <- va
> 				va, oka = <-a
> 			} else {
> 				out <- vb
> 				vb, okb = <-b
> 			}
> 		}
> 		for oka {
> 			out <- va
> 			va, oka = <-a
> 		}
> 		for okb {
> 			out <- vb
> 			vb, okb = <-b
> 		}
> 	}()
> 	return out
> }
> ```
>
> Держим по «головному» элементу каждого канала и всегда отдаём меньший — классический merge. Когда один канал закрылся, дочитываем хвост второго.
>
> `select` по обоим каналам **ломает порядок**: кто первый пришёл, того и записали, сортировка разъедется. `default` внутри select ещё хуже — можно выйти, пока продюсеры ещё не успели послать следующее число.
>
> Закрывает `out` только merge, когда оба входа исчерпаны. Иначе `range` в `main` повиснет.
