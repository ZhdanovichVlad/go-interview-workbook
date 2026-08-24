# 10. Контекст

Отмена, таймаут, `WithValue`, утечка горутин.

### Что выведет следующий код? Почему?
**Смотришь код, думаешь, что выведет, фиксируешь ответ и почему он такой**

```go
func main() {
	ctx, cancel := context.WithTimeout(context.Background(), 100*time.Millisecond)
	defer cancel()

	child, cancelChild := context.WithTimeout(ctx, time.Hour)
	defer cancelChild()

	start := time.Now()
	<-child.Done()
	fmt.Println(time.Since(start).Round(50*time.Millisecond), child.Err())
}
```

> [!success]- Решение
> ```
> 100ms context deadline exceeded
> ```
>
> Дочерний контекст **не может пережить родителя**: отмена родителя каскадно отменяет всех детей. Таймаут ребенка (час) больше родительского (100мс) — реально сработает родительский. `WithTimeout` умеет только **уменьшать** оставшееся время, но не увеличивать.

---
### Что выведет следующий код? Почему?
**Смотришь код, думаешь, что выведет, фиксируешь ответ и почему он такой**

```go
type key string

func main() {
	ctx := context.WithValue(context.Background(), key("user"), "alice")
	ctx2, cancel := context.WithCancel(ctx)
	defer cancel()

	fmt.Println(ctx2.Value(key("user")))
	fmt.Println(ctx2.Value("user"))
}
```

> [!success]- Решение
> ```
> alice
> <nil>
> ```
>
> `Value` ищет ключ вверх по **цепочке родителей** (ctx2 → ctx → Background), поэтому «alice» найдена через производный контекст.
>
> Вторая строка — nil: ключ `key("user")` (тип `key`) и `"user"` (тип `string`) — **разные значения** при сравнении интерфейсов, даже с одинаковым текстом. Именно поэтому идиома — свой неэкспортируемый тип ключа: защита от коллизий между пакетами.

---
### Что не так с этим кодом? (не совсем «что выведет»)

```go
func fetchData(id int) ([]byte, error) {
	ctx, _ := context.WithTimeout(context.Background(), time.Second)

	req, _ := http.NewRequestWithContext(ctx, "GET",
		fmt.Sprintf("https://api.example.com/items/%d", id), nil)

	resp, err := http.DefaultClient.Do(req)
	if err != nil {
		return nil, err
	}
	defer resp.Body.Close()

	return io.ReadAll(resp.Body)
}
```

> [!success]- Решение
> 1. **Потерян `cancel`**: `ctx, _ := context.WithTimeout(...)` — cancel-функцию обязательно вызывать (обычно `defer cancel()`), иначе таймер и контекст живут до истечения секунды даже после быстрого ответа — утечка ресурсов. `go vet` (lostcancel) это ловит
> 2. `context.Background()` внутри — функция должна **принимать `ctx context.Context` первым аргументом** и наследоваться от него, иначе отмена сверху (например, отвал клиента HTTP-запроса) не прервет вызов
> 3. Игнорируется ошибка `http.NewRequestWithContext`
> 4. Не проверяется `resp.StatusCode`

---
### Что выведет следующий код? Почему?
**Смотришь код, думаешь, что выведет, фиксируешь ответ и почему он такой**

```go
func worker(ctx context.Context, out chan<- int) {
	n := 0
	for {
		select {
		case <-ctx.Done():
			fmt.Println("worker stopped:", ctx.Err())
			return
		case out <- n:
			n++
		}
	}
}

func main() {
	ctx, cancel := context.WithCancel(context.Background())
	out := make(chan int)

	go worker(ctx, out)

	fmt.Println(<-out, <-out, <-out)
	cancel()
	time.Sleep(50 * time.Millisecond)
}
```

> [!success]- Решение
> ```
> 0 1 2
> worker stopped: context canceled
> ```
>
> Эталонный паттерн отменяемого продюсера: каждая отправка конкурирует в select с `ctx.Done()`, поэтому горутина **не утекает** — после cancel она гарантированно завершится, даже если читателей больше нет.
>
> Дополнительные вопросы, которые задают следом:
>
> - чем `ctx.Err()` отличается после cancel и после таймаута? (`context.Canceled` vs `context.DeadlineExceeded`)
> - что будет, если worker пишет в канал без select? (горутина зависнет навсегда = leak)
