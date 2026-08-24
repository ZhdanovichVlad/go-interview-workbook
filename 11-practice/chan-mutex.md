# Mutex на канале

Реализуйте Mutex на канале (Lock/Unlock, без пакета sync).

> [!success]- Решение
> ```go
> type ChanMutex struct {
> 	ch chan struct{}
> }
>
> func NewChanMutex() *ChanMutex {
> 	return &ChanMutex{ch: make(chan struct{}, 1)}
> }
>
> func (m *ChanMutex) Lock() {
> 	m.ch <- struct{}{} // занято, пока в буфере лежит токен
> }
>
> func (m *ChanMutex) Unlock() {
> 	select {
> 	case <-m.ch:
> 	default:
> 		panic("unlock of unlocked mutex")
> 	}
> }
>
> // Бонус, которого нет у sync.Mutex: TryLock с таймаутом
> func (m *ChanMutex) TryLockTimeout(d time.Duration) bool {
> 	select {
> 	case m.ch <- struct{}{}:
> 		return true
> 	case <-time.After(d):
> 		return false
> 	}
> }
> ```
>
> Канал с буфером 1: первый `Lock` кладет токен и проходит, второй блокируется, пока `Unlock` не вычитает токен. Паника при Unlock свободного мьютекса повторяет поведение sync.Mutex. Фишка решения на канале — легко добавить TryLock/таймаут/отмену по контексту, чего у sync.Mutex нет (TryLock появился только в Go 1.18).
