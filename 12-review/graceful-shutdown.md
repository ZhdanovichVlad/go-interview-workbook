# Graceful shutdown воркера

```go
package main

import (
	"fmt"
	"sync"
	"time"
)

type Worker struct {
	tasks chan func()
	quit  chan bool
	wg    sync.WaitGroup
}

func NewWorker() *Worker {
	w := &Worker{
		tasks: make(chan func(), 10),
		quit:  make(chan bool),
	}
	go w.loop()
	return w
}

func (w *Worker) loop() {
	for {
		select {
		case task := <-w.tasks:
			w.wg.Add(1)
			task()
			w.wg.Done()
		case <-w.quit:
			return
		}
	}
}

func (w *Worker) Submit(task func()) {
	w.tasks <- task
}

func (w *Worker) Stop() {
	w.quit <- true
	w.wg.Wait()
	fmt.Println("worker stopped")
}

func main() {
	w := NewWorker()
	for i := 0; i < 5; i++ {
		i := i
		w.Submit(func() { time.Sleep(50 * time.Millisecond); fmt.Println("task", i) })
	}
	w.Stop()
}
```

> [!success]- Решение
> 1. **Потеря задач при остановке**: в `loop` оба case равноправны — если готовы и `tasks`, и `quit`, select выберет **случайный**. При Stop() в буфере может остаться до 10 невыполненных задач, которые молча пропадут. Для graceful shutdown нужно: закрыть `tasks` и дочитать канал до конца (`for task := range w.tasks`)
> 2. **`wg.Add` бесполезен**: Add/Done вызываются вокруг синхронного вызова `task()` в той же горутине — к моменту `quit` счетчик всегда 0, Wait ничего не ждет. WaitGroup тут либо не нужна, либо задачи должны выполняться в отдельных горутинах
> 3. **Submit после Stop** — паника при закрытом канале или вечная блокировка при переполненном буфере и умершем loop. Нужен флаг closed под мьютексом или отдельная семантика
> 4. `quit <- true` — если loop уже вышел (двойной Stop), Stop зависнет навсегда. Идиома — `close(quit)` + `sync.Once`, close работает как broadcast и повторно безопасен через Once
> 5. `chan bool` для сигнала — стилистика: идиоматично `chan struct{}` (нулевой размер, семантика «только сигнал»)
>
> Исправленный каркас:
>
> ```go
> type Worker struct {
> 	tasks    chan func()
> 	done     chan struct{}
> 	stopOnce sync.Once
> }
>
> func NewWorker() *Worker {
> 	w := &Worker{
> 		tasks: make(chan func(), 10),
> 		done:  make(chan struct{}),
> 	}
> 	go w.loop()
> 	return w
> }
>
> func (w *Worker) loop() {
> 	defer close(w.done)
> 	for task := range w.tasks { // дочитывает всё до close
> 		task()
> 	}
> }
>
> func (w *Worker) Submit(task func()) {
> 	w.tasks <- task
> }
>
> func (w *Worker) Stop() {
> 	w.stopOnce.Do(func() { close(w.tasks) })
> 	<-w.done // ждем, пока loop дообработает буфер
> }
> ```
