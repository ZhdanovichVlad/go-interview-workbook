# Retry с backoff

Напишите функцию retry с экспоненциальным backoff: повторяет операцию до maxAttempts раз, уважает отмену контекста.

> [!success]- Решение
> ```go
> func retry(ctx context.Context, maxAttempts int, baseDelay time.Duration,
> 	fn func(ctx context.Context) error) error {
>
> 	var err error
> 	delay := baseDelay
>
> 	timer := time.NewTimer(0)
> 	defer timer.Stop()
> 	<-timer.C // осушаем первое срабатывание
>
> 	for attempt := 1; attempt <= maxAttempts; attempt++ {
> 		if err = fn(ctx); err == nil {
> 			return nil
> 		}
>
> 		if attempt == maxAttempts {
> 			break
> 		}
>
> 		timer.Reset(delay)
> 		select {
> 		case <-timer.C:
> 			delay *= 2 // экспоненциальный рост
> 		case <-ctx.Done():
> 			return fmt.Errorf("retry canceled: %w", ctx.Err())
> 		}
> 	}
>
> 	return fmt.Errorf("after %d attempts: %w", maxAttempts, err)
> }
> ```
>
> Ключевые пункты, которые проверяют:
>
> 1. ожидание между попытками через `select` с `ctx.Done()`, а не голый `time.Sleep` — иначе retry невозможно отменить
> 2. последняя попытка не ждет впустую
> 3. исходная ошибка оборачивается через `%w`, чтобы наверху работал `errors.Is/As`
>
> Один переиспользуемый `time.Timer` вместо `time.After` на каждой итерации — по той же причине, что и в rate limiter: `time.After` создает таймер, который до Go 1.23 жил до самого срабатывания, даже если контекст отменили секунду назад. На трех попытках это неважно, на горячем пути с тысячами вызовов — заметно.
>
> В проде добавляют jitter (случайный разброс), чтобы упавшие клиенты не били по восстановившемуся серверу синхронно, и проверяют, что ошибка вообще имеет смысл повторять (400 повторять бессмысленно, 503 — да).
