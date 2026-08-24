# Загрузка пользователя

```go
package main

import (
	"encoding/json"
	"log"
	"os"
)

type User struct {
	Name string `json:"name"`
}

func LoadUser(id string) (*User, error) {
	var u *User

	data, err := os.ReadFile("users/" + id + ".json")
	if err != nil {
		log.Fatal(err)
	}

	if err := json.Unmarshal(data, u); err != nil {
		return nil, nil
	}

	return u, nil
}
```

> [!success]- Решение
> 1. **`log.Fatal` в библиотечной функции** — убивает весь процесс (`os.Exit(1)` внутри), defer не выполняются. Функция и так возвращает error — нужно `return nil, fmt.Errorf("read user file: %w", err)`
> 2. **`json.Unmarshal(data, u)`** — `u` это **nil-указатель** `*User`, а Unmarshal требует ненулевой указатель: вернется ошибка `json: Unmarshal(nil *main.User)`. Правильно: `json.Unmarshal(data, &u)` (указатель на указатель — json сам аллоцирует) или `u := &User{}`
> 3. **Проглоченная ошибка**: `return nil, nil` при ошибке парсинга — вызывающий получит «нет пользователя и нет ошибки» и, скорее всего, словит nil dereference дальше. Ошибку всегда возвращаем/оборачиваем
> 4. **Path traversal**: `id = "../../etc/passwd"` (ну или другой json в системе) — чтение произвольных файлов. Валидировать id (allowlist символов) или `filepath.Base(id)` + проверять, что итоговый путь внутри каталога
> 5. Мелочь: функция не принимает `context`, путь `"users/"` захардкожен
>
> Исправление:
>
> ```go
> func LoadUser(id string) (*User, error) {
> 	if !validID.MatchString(id) { // например ^[a-zA-Z0-9_-]+$
> 		return nil, fmt.Errorf("invalid user id %q", id)
> 	}
>
> 	data, err := os.ReadFile(filepath.Join("users", id+".json"))
> 	if err != nil {
> 		return nil, fmt.Errorf("read user %s: %w", id, err)
> 	}
>
> 	var u User
> 	if err := json.Unmarshal(data, &u); err != nil {
> 		return nil, fmt.Errorf("parse user %s: %w", id, err)
> 	}
> 	return &u, nil
> }
> ```
