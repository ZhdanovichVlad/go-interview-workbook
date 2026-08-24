# Concurrent LRU

Реализуйте конкурентно-безопасный LRU-кеш с операциями Get/Put за O(1).

> [!success]- Решение
> ```go
> type entry struct {
> 	key, value int
> }
>
> type LRU struct {
> 	mu    sync.Mutex
> 	cap   int
> 	items map[int]*list.Element // ключ -> узел списка
> 	order *list.List            // front = самый свежий
> }
>
> func NewLRU(capacity int) *LRU {
> 	if capacity <= 0 {
> 		panic("lru: capacity must be positive")
> 	}
> 	return &LRU{
> 		cap:   capacity,
> 		items: make(map[int]*list.Element, capacity),
> 		order: list.New(),
> 	}
> }
>
> func (c *LRU) Get(key int) (int, bool) {
> 	c.mu.Lock()
> 	defer c.mu.Unlock()
>
> 	el, ok := c.items[key]
> 	if !ok {
> 		return 0, false
> 	}
> 	c.order.MoveToFront(el)
> 	return el.Value.(*entry).value, true
> }
>
> func (c *LRU) Put(key, value int) {
> 	c.mu.Lock()
> 	defer c.mu.Unlock()
>
> 	if el, ok := c.items[key]; ok {
> 		el.Value.(*entry).value = value
> 		c.order.MoveToFront(el)
> 		return
> 	}
>
> 	if c.order.Len() >= c.cap {
> 		oldest := c.order.Back()
> 		c.order.Remove(oldest)
> 		delete(c.items, oldest.Value.(*entry).key)
> 	}
>
> 	c.items[key] = c.order.PushFront(&entry{key, value})
> }
> ```
>
> Классика: мапа дает O(1) доступ по ключу, двусвязный список (`container/list`) — O(1) обновление порядка «свежести». Get/Put двигают узел в начало, вытеснение забирает хвост. Мьютекс делает кеш конкурентно-безопасным — без него на собеседовании обязательно спросят «а что будет из нескольких горутин?».
>
> Два места, где на ревью валят это решение:
>
> - условие вытеснения пишут как `Len() == c.cap`. Работает, только пока размер меняется строго по одному; безопаснее `>=`, иначе при любом рассинхроне кеш молча растет без границ
> - `NewLRU(0)` без проверки дает `order.Back() == nil` и панику внутри `Remove`. Либо валидируем capacity в конструкторе, либо возвращаем ошибку
>
> Дополнительный вопрос, который задают следом: почему храним `key` внутри `entry`, если он и так ключ мапы? — при вытеснении у нас на руках только узел списка, а из него надо узнать, какой ключ удалять из мапы.
