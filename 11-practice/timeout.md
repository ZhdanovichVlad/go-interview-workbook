# Таймаут вокруг зависшей задачи

`executeTask` может висеть сколько угодно. Напишите `executeTaskWithTimeout(ctx)`: вернуть результат задачи или `ctx.Err()`, что раньше.

```go
func executeTask() error {
	time.Sleep(time.Duration(rand.Intn(3)) * 100 * time.Millisecond)
	return nil
}

func executeTaskWithTimeout(ctx context.Context) error {
	// ваш код
}
```

> [!success]- Решение
> ```go
> func executeTaskWithTimeout(ctx context.Context) error {
> 	errCh := make(chan error, 1)
> 	go func() {
> 		errCh <- executeTask()
> 	}()
>
> 	select {
> 	case <-ctx.Done():
> 		return ctx.Err()
> 	case err := <-errCh:
> 		return err
> 	}
> }
> ```
>
> Буфер `1` обязателен: если выиграли по `ctx.Done()`, горутина всё равно допишет в канал. Без буфера она зависнет навсегда — утечка.
>
> Честно проговорить на собеседовании: **саму `executeTask` мы не убиваем**. Контекст её не отменяет, если она его не принимает. Обёртка только перестаёт ждать. Если задача зависла навечно, горутина утечёт. Настоящая отмена — протащить `ctx` внутрь `executeTask` и проверять `ctx.Done()` / `NewRequestWithContext`.
>
> `time.After` в `select` вместо `ctx` хуже: таймер до Go 1.23 не собирался до срабатывания, и отмену снаружи не уважает.
