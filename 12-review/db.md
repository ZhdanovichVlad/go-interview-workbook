# Работа с БД

```go
package main

import (
	"database/sql"
	"fmt"
)

func renameUsers(db *sql.DB, ids []int, prefix string) error {
	for _, id := range ids {
		tx, err := db.Begin()
		if err != nil {
			return err
		}
		defer tx.Rollback()

		query := fmt.Sprintf(
			"UPDATE users SET name = '%s_%d' WHERE id = %d",
			prefix, id, id,
		)
		if _, err := tx.Exec(query); err != nil {
			return err
		}

		tx.Commit()
	}
	return nil
}
```

> [!success]- Решение
> **Безопасность:**
> 1. **SQL-инъекция**: `prefix` пришел снаружи и вклеивается через Sprintf. `prefix = "x'; DROP TABLE users; --"` — и привет. Только плейсхолдеры: `tx.Exec("UPDATE users SET name = $1 WHERE id = $2", name, id)`
>
> **Ресурсы:**
> 2. `defer tx.Rollback()` **в цикле** — все defer копятся до выхода из функции: на 10k ids держим 10k объектов транзакций. Defer в цикле — почти всегда ошибка; выносить тело в отдельную функцию или откатывать явно
> 3. Нет `context` — невозможно отменить долгую операцию (`ExecContext`, `BeginTx`)
>
> **Ошибки:**
> 4. Ошибка `tx.Commit()` игнорируется — а именно на коммите БД чаще всего и отклоняет транзакцию (дедлок, нарушение constraint, разрыв соединения). Молча теряем факт, что данные не записались
> 5. `defer tx.Rollback()` откатывает транзакцию **всегда**, в том числе после успешного `Commit`. Само по себе это не баг (по закрытой транзакции Rollback вернет `sql.ErrTxDone`), но ошибка отбрасывается, и по коду невозможно понять, какой путь был задуман. Идиома — откатывать по именованному `err`, как в исправленной версии ниже
>
> **Архитектура:**
> 6. Транзакция **на каждый id** — теряется атомарность (упали на середине — половина переименована) и медленно. Либо одна транзакция на всё, либо один UPDATE с `WHERE id = ANY($1)`
>
> Исправление:
>
> ```go
> func renameUsers(ctx context.Context, db *sql.DB, ids []int, prefix string) (err error) {
> 	tx, err := db.BeginTx(ctx, nil)
> 	if err != nil {
> 		return fmt.Errorf("begin tx: %w", err)
> 	}
> 	defer func() {
> 		if err != nil {
> 			tx.Rollback()
> 		}
> 	}()
>
> 	for _, id := range ids {
> 		if _, err = tx.ExecContext(ctx,
> 			"UPDATE users SET name = $1 WHERE id = $2",
> 			fmt.Sprintf("%s_%d", prefix, id), id,
> 		); err != nil {
> 			return fmt.Errorf("update user %d: %w", id, err)
> 		}
> 	}
>
> 	if err = tx.Commit(); err != nil {
> 		return fmt.Errorf("commit: %w", err)
> 	}
> 	return nil
> }
> ```
