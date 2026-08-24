# Обработчик событий

```go
package main

import (
	"log"
	"time"
)

type Event struct{ ID int }

func handle(e Event) {
	// обработка, может паниковать
}

func consume(ch <-chan Event) {
	for {
		select {
		case e := <-ch:
			go handle(e)
		case <-time.After(5 * time.Minute):
			log.Println("no events for 5 minutes")
		}
	}
}
```

> [!success]- Решение
> 1. **`time.After` в цикле**: на **каждой итерации** создается новый таймер. При частых событиях за 5 минут накопятся тысячи таймеров. До Go 1.23 они держались рантаймом до срабатывания (реальная утечка памяти, знаменитая проблема); с 1.23 собираются GC, но лишние аллокации остались. Правильно — один `time.NewTimer` + `Reset`
> 2. Канал читается без `ok`: когда `ch` закроют, `<-ch` начнет **мгновенно** возвращать zero value → горячий бесконечный цикл, спавнящий горутины. Нужно `case e, ok := <-ch: if !ok { return }`
> 3. `go handle(e)` — **неограниченный** спавн горутин, порядок обработки теряется, а паника внутри `handle` **убьет весь процесс** (recover другой горутины не поможет). Нужен worker pool + `defer recover` внутри воркера, если обработчики ненадежны
> 4. Нет способа остановить `consume` снаружи — принимать `ctx context.Context` и добавить `case <-ctx.Done(): return`
>
> Исправление:
>
> ```go
> func consume(ctx context.Context, ch <-chan Event) {
> 	idle := time.NewTimer(5 * time.Minute)
> 	defer idle.Stop()
>
> 	for {
> 		select {
> 		case <-ctx.Done():
> 			return
> 		case e, ok := <-ch:
> 			if !ok {
> 				return
> 			}
> 			if !idle.Stop() {
> 				<-idle.C // осушаем, если таймер успел сработать
> 			}
> 			idle.Reset(5 * time.Minute)
> 			handle(e) // или отправка в worker pool
> 		case <-idle.C:
> 			log.Println("no events for 5 minutes")
> 			idle.Reset(5 * time.Minute)
> 		}
> 	}
> }
> ```
>
> Про танец `Stop()` + осушение канала перед `Reset` спрашивают отдельно. Он нужен, потому что таймер мог сработать ровно между входом в select и вызовом `Reset` — тогда в `idle.C` останется старое значение, и следующая итерация «сработает» мгновенно.
>
> С **Go 1.23** канал таймера стал небуферизованным, и после `Stop`/`Reset` в нем гарантированно не остается устаревших значений — осушение больше не требуется, достаточно `idle.Reset(...)`. Но код с ручным осушением все еще повсеместно встречается, и на ревью надо уметь объяснить, зачем он был нужен.
