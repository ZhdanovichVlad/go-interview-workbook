# 05. Интерфейсы

Method set, typed nil, assertion к интерфейсу, сравнение двух nil, eface и iface.

### Что выведет следующий код? Почему?
**Смотришь код, думаешь, что выведет, фиксируешь ответ и почему он такой**

```go
type I interface{ M() }

type T struct{}

func (t *T) M() {}

func main() {
	var i I = T{}
	i.M()
}
```

> [!success]- Решение
> Код **не скомпилируется**: `T does not implement I (method M has pointer receiver)`
>
> Method set:
>
> - у **значения** `T` — только методы с value receiver
> - у **указателя** `*T` — методы и с value, и с pointer receiver
>
> Значение в интерфейсе не адресуемо, поэтому Go не может автоматически взять `&T{}`. Исправление: `var i I = &T{}`.

---
### Что выведет следующий код? Почему?
**Смотришь код, думаешь, что выведет, фиксируешь ответ и почему он такой**

```go
func main() {
	var a interface{} = []int{1, 2}
	var b interface{} = []int{1, 2}
	fmt.Println(a == b)
}
```

> [!success]- Решение
> ```
> panic: runtime error: comparing uncomparable type []int
> ```
>
> Сравнение интерфейсов: сначала сравниваются **типы**, потом **значения**. Типы совпали (`[]int`), рантайм пытается сравнить значения — а срезы несравнимы → **паника в рантайме** (не ошибка компиляции, потому что статически тип `interface{}`).
>
> Такая же паника прячется в `switch a { case b: }` и в ключах мапы `map[any]...`.

---
### Что выведет следующий код? Почему?
**Смотришь код, думаешь, что выведет, фиксируешь ответ и почему он такой**

```go
func describe(i interface{}) {
	switch v := i.(type) {
	case nil:
		fmt.Println("nil")
	case int:
		fmt.Println("int", v)
	case *int:
		fmt.Println("*int")
	default:
		fmt.Println("unknown")
	}
}

func main() {
	var p *int
	describe(p)
	describe(nil)
	describe(42)
}
```

> [!success]- Решение
> ```
> *int
> nil
> int 42
> ```
>
> `case nil` в type switch срабатывает **только для чистого nil-интерфейса** (тип и значение оба nil). Типизированный nil `(*int)(nil)` попадает в `case *int` — тип-то есть! Это то же правило, что и с `err != nil` для typed nil.

---
### Что выведет следующий код? Почему?
**Смотришь код, думаешь, что выведет, фиксируешь ответ и почему он такой**

```go
func main() {
	var i interface{} = "hello"

	s := i.(string)
	fmt.Println(s)

	n, ok := i.(int)
	fmt.Println(n, ok)

	f := i.(float64)
	fmt.Println(f)
}
```

> [!success]- Решение
> ```
> hello
> 0 false
> panic: interface conversion: interface {} is string, not float64
> ```
>
> Type assertion в двух формах:
>
> - `v, ok := i.(T)` — безопасная, при неудаче `ok=false` и zero value
> - `v := i.(T)` — при неудаче **паника**
>
> На ревью однозначная форма без ok — красный флаг, если тип не гарантирован.

---
### Что выведет следующий код? Почему?
**Смотришь код, думаешь, что выведет, фиксируешь ответ и почему он такой**

```go
type Foo struct{}

func (f *Foo) A() {}
func (f *Foo) B() {}
func (f *Foo) C() {}

type AB interface {
	A()
	B()
}
type BC interface {
	B()
	C()
}

func main() {
	var f AB = &Foo{}
	y := f.(BC)
	y.A()
	_ = y
}
```

> [!success]- Решение
> `y := f.(BC)` **пройдёт**. Type assertion к интерфейсу смотрит на **динамический** тип: `*Foo` умеет и `B()`, и `C()`, даже если статически `f` имеет тип `AB`.
>
> `y.A()` **не скомпилируется**: у `y` тип `BC`, в нём нет `A()`. Что объект «на самом деле» `*Foo` — компилятору всё равно, он смотрит на тип переменной.
>
> Достать `A` можно только новым assertion: `y.(AB).A()` или `f.(*Foo).A()`.

---
### Что выведет следующий код? Почему?
**Смотришь код, думаешь, что выведет, фиксируешь ответ и почему он такой**

```go
type MyErr struct{}

func (e *MyErr) Error() string { return "my error" }

func find() *MyErr { return nil }

func do() error { return find() }

func main() {
	if err := do(); err != nil {
		fmt.Println("got error:", err)
	} else {
		fmt.Println("no error")
	}
}
```

> [!success]- Решение
> ```
> got error: my error
> ```
>
> Классика «typed nil». Интерфейс — это пара (тип, значение), и он равен nil, только если **оба** слова nil. `do()` возвращает `error` с типом `*MyErr` и значением nil → `err != nil` истинно, хотя «ошибки» нет.
>
> Дальше `fmt` вызывает `Error()` на nil-получателе. Это **разрешено**: метод с pointer receiver прекрасно вызывается на nil, пока не разыменовывает поля. Наш `Error()` возвращает константу → печатается `my error`.
>
> Если бы `Error()` читал поле (`e.Code`), был бы nil dereference — но паники все равно не увидишь: `fmt` ловит панику форматирования и печатает `<nil>`. Обе ветки одинаково коварны, ошибка «есть» в обоих случаях.
>
> Правило: **не возвращать nil-указатель конкретного типа как error**. Возвращать надо литеральный `nil`:
>
> ```go
> func do() error {
>     e := find()
>     if e == nil {
>         return nil // явный nil, интерфейс тоже nil
>     }
>     return e
> }
> ```

---
### Что выведет следующий код? Почему?
**Смотришь код, думаешь, что выведет, фиксируешь ответ и почему он такой**

```go
type I interface{ C() }
type impl struct{}

func (*impl) C() {}

func A() I { return nil }

func B() I {
	var ret *impl
	return ret
}

func main() {
	fmt.Println(A() == B())
}
```

> [!success]- Решение
> ```
> false
> ```
>
> Оба «как будто nil», но интерфейсы сравниваются по **паре** (тип, значение).
>
> - `A()` возвращает литеральный `nil` → тип nil, значение nil
> - `B()` возвращает `var ret *impl` → тип `*impl`, значение nil
>
> Типы разные — сразу `false`, значения даже не смотрят. Это та же ловушка, что в задаче про `error`, только без `Error()`: два типизированных/нетипизированных nil не равны друг другу.

---
### Что выведет следующий код? Почему?
**Смотришь код, думаешь, что выведет, фиксируешь ответ и почему он такой**

```go
type Animal interface{ Sound() string }

type Dog struct{}
func (Dog) Sound() string { return "woof" }

type Cat struct{}
func (Cat) Sound() string { return "meow" }

func main() {
	var a Animal = Dog{}
	var b Animal = Dog{}
	var c Animal = Cat{}

	fmt.Println(a == b)
	fmt.Println(a == c)
	fmt.Printf("%T\n", a)
}
```

> [!success]- Решение
> ```
> true
> false
> main.Dog
> ```
>
> Интерфейсы сравнимы, если их динамические значения сравнимы: равны когда совпадают **и тип, и значение**. `Dog{} == Dog{}` — пустые структуры равны. `Dog` vs `Cat` — разные типы, сразу `false` (значения даже не сравниваются). `%T` показывает динамический тип.

---
### Вопрос: во что «разворачивается» интерфейс в рантайме? В чем разница eface и iface?

> [!success]- Решение
> Интерфейс — это два слова (16 байт на amd64):
>
> ```
> eface (interface{} / any):        iface (интерфейс с методами):
> ┌─────────┬─────────┐            ┌─────────┬─────────┐
> │ _type   │  data   │            │  itab   │  data   │
> └─────────┴─────────┘            └─────────┴─────────┘
> ```
>
> - `eface`: указатель на описание типа + указатель на данные
> - `iface`: указатель на **itab** (тип + таблица методов, кешируется) + данные
>
> Следствия:
>
> - упаковка значения в интерфейс часто = **аллокация** (значение копируется в кучу; мелкие значения — исключения)
> - вызов метода через интерфейс — косвенный (по itab), обычно не инлайнится
> - интерфейс nil, только когда **оба** слова nil → отсюда все задачи про typed nil
