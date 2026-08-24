# Своя WaitGroup

Реализуйте `Add` / `Done` / `Wait` без `sync.WaitGroup`. `Wait` блокируется, пока счётчик не станет нулём. Отрицательный счётчик — паника, как у стандартной.

```go
type WaitGroup struct {
	// ваш код
}

func (wg *WaitGroup) Add(delta int) {}
func (wg *WaitGroup) Done()         {}
func (wg *WaitGroup) Wait()         {}
```

> [!success]- Решение
> ```go
> type WaitGroup struct {
> 	n    atomic.Int64
> 	wait chan struct{}
> }
>
> func NewWaitGroup() *WaitGroup {
> 	return &WaitGroup{wait: make(chan struct{})}
> }
>
> func (wg *WaitGroup) Add(delta int) {
> 	v := wg.n.Add(int64(delta))
> 	if v < 0 {
> 		panic("negative WaitGroup counter")
> 	}
> 	if v == 0 {
> 		close(wg.wait)
> 	}
> }
>
> func (wg *WaitGroup) Done() { wg.Add(-1) }
>
> func (wg *WaitGroup) Wait() {
> 	if wg.n.Load() == 0 {
> 		return
> 	}
> 	<-wg.wait
> }
> ```
>
> Счётчик — `atomic`, сигнал «ноль» — закрытие канала: все `Wait` просыпаются сразу (broadcast). `Done` = `Add(-1)`. Проверка `n == 0` нужна, чтобы `Wait` без единого `Add` не завис — у `sync.WaitGroup` он в этом случае сразу возвращается.
>
> Это **одноразовая** группа: после `close` повторный `Add` уже не откроет канал. `sync.WaitGroup` умеет переиспользовать цикл «Add → Wait → Add». На собеседовании это стоит сказать вслух.
>
> Плохой вариант — крутиться в `for atomic.Load() > 0 { time.Sleep(...) }`: лишняя задержка и лишняя нагрузка. Канал проще и честнее.
>
> Все `Add` с положительной дельтой нужно сделать **до** первого `Wait` (или пока счётчик ещё > 0). Иначе `Wait` может увидеть 0 слишком рано и закрыть канал, а поздний `Add` уже не спасёт.
