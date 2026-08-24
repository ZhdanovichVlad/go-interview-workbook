# Конкурентный кеш

```go
package main

import (
	"fmt"
	"sync"
)

type Cache struct {
	mu   sync.RWMutex
	data map[string]string
}

func NewCache() Cache {
	return Cache{data: make(map[string]string)}
}

func (c Cache) Get(key string) string {
	c.mu.RLock()
	defer c.mu.RUnlock()
	return c.data[key]
}

func (c Cache) Set(key, value string) {
	c.mu.Lock()
	defer c.mu.Unlock()
	c.data[key] = value
}

func main() {
	cache := NewCache()
	var wg sync.WaitGroup
	for i := 0; i < 100; i++ {
		wg.Add(1)
		go func(i int) {
			defer wg.Done()
			cache.Set(fmt.Sprintf("key%d", i), "value")
			_ = cache.Get("key0")
		}(i)
	}
	wg.Wait()
	fmt.Println(len(cache.data))
}
```

> [!success]- Решение
> Главный баг — **value receiver у методов с мьютексом**:
>
> 1. `func (c Cache) Get/Set` — на каждый вызов копируется вся структура, включая `sync.RWMutex`. Каждая горутина лочит **свою копию** мьютекса → взаимного исключения нет вообще. При этом мапа — ссылочный тип, она **общая** → реальный **data race** на мапе, вплоть до `fatal error: concurrent map writes`. `go vet` (copylocks) это ловит
> 2. `NewCache() Cache` возвращает структуру по значению — та же проблема копирования лока; конструктор должен возвращать `*Cache`
> 3. `len(cache.data)` в main читается без лока — тоже race
> 4. `Get` не различает «нет ключа» и «пустое значение» — нужна вторая переменная `(string, bool)`
>
> Исправление:
>
> ```go
> func NewCache() *Cache {
> 	return &Cache{data: make(map[string]string)}
> }
>
> func (c *Cache) Get(key string) (string, bool) {
> 	c.mu.RLock()
> 	defer c.mu.RUnlock()
> 	v, ok := c.data[key]
> 	return v, ok
> }
>
> func (c *Cache) Set(key, value string) {
> 	c.mu.Lock()
> 	defer c.mu.Unlock()
> 	c.data[key] = value
> }
>
> func (c *Cache) Len() int {
> 	c.mu.RLock()
> 	defer c.mu.RUnlock()
> 	return len(c.data)
> }
> ```
