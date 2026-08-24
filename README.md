# Go Interview Workbook

Моя подборка задач для подготовки к собеседованиям на Go.
Формат как на живом интервью: сначала сам, потом решение.

Слайсы, мапы, интерфейсы, конкурентность, контекст, «напиши код» и код-ревью — то, что я сам разбирал и продолжаю дополнять.

<p align="center">
  <img alt="Go" src="https://img.shields.io/badge/Go-1.22+-00ADD8?logo=go&logoColor=white">
  <img alt="Tasks" src="https://img.shields.io/badge/задач-95-2ea44f">
  <img alt="Language" src="https://img.shields.io/badge/язык-RU-red">
  <img alt="License" src="https://img.shields.io/badge/license-MIT-blue">
</p>

---

## Как устроены задачи

Решение спрятано под спойлер. Перед тем как его читать:

1. Скажи вслух, **что выведет код и почему** — не только ответ, но и причину.
2. На код-ревью засеки 10 минут, выпиши проблемы по полкам: падает / race / утечка / безопасность / стиль.
3. Практические задачи пиши в редакторе без подсказок, потом сверяйся.

На собеседовании почти всегда спрашивают *почему*, а не *что напечатается*.

---

## Как смотреть

Заметки заточены под [Obsidian](https://obsidian.md): решения спрятаны в свёрнутые callout (`> [!success]- Решение`). Так код подсвечивается, таблицы не разъезжаются, ответ не торчит сразу под условием.

Открой папку репозитория как vault: **Open folder as vault**. Другие редакторы тоже подойдут, если понимают callout:

- [Obsidian](https://obsidian.md) — лучший вариант
- [Logseq](https://logseq.com), [Foam](https://foambubble.github.io/foam/) — похожий markdown
- VS Code / Cursor с превью, которое умеет GitHub-style alerts / callout

На GitHub текст читается, но спойлеры превращаются в обычные цитаты: решение видно сразу, без «сначала подумай». Для тренировки лучше локальный vault.

---

## Содержание

| # | Раздел | Задач | О чём спрашивают |
|---|--------|------:|------------------|
| 01 | [Слайсы и массивы](01-slices.md) | 10 | backing array, `append`, `range`, чужой `cap` |
| 02 | [Map](02-maps.md) | 8 | nil map, копия значения, конкурентная запись, ключи |
| 03 | [Строки и руны](03-strings.md) | 5 | байты vs руны, UTF-8, `strings.Builder` |
| 04 | [Указатели и структуры](04-pointers.md) | 8 | receiver, копирование, перестановка указателя |
| 05 | [Интерфейсы](05-interfaces.md) | 9 | method set, typed nil, assertion, два nil |
| 06 | [Defer, panic, recover](06-defer.md) | 7 | аргументы defer, именованный return, recover |
| 07 | [Замыкания](07-closures.md) | 5 | захват переменной, Go 1.22+ |
| 08 | [Горутины и каналы](08-goroutines.md) | 11 | deadlock, `select`, порядок `<-worker()` |
| 09 | [Мьютексы и атомики](09-mutex.md) | 7 | копирование mutex, race, голый `bool` |
| 10 | [Контекст](10-context.md) | 4 | отмена, таймаут, `Value` |
| 11 | [Практические задачи](11-practice/) | 13 | fan-in, once, or, WaitGroup, LRU… |
| 12 | [Код-ревью](12-review/) | 8 | найди все ошибки в «почти рабочем» коде |

**Всего 95 задач.** Три формата: «что выведет», «напиши функцию», «проведи ревью».

---

## Практические задачи

То, что чаще всего просят написать руками — по файлу на задачу, в [11-practice](11-practice/):

- [Merge (fan-in)](11-practice/merge.md)
- [Rate limiter](11-practice/rate-limiter.md)
- [Семафор на канале](11-practice/semaphore.md)
- [Mutex на канале](11-practice/chan-mutex.md)
- [Once на канале](11-practice/once.md)
- [or-канал](11-practice/or.md)
- [Своя WaitGroup](11-practice/waitgroup.md)
- [Retry с backoff](11-practice/retry.md)
- [Таймаут задачи](11-practice/timeout.md)
- [Цепочка inc](11-practice/inc-chain.md)
- [Слияние отсортированных каналов](11-practice/merge-sorted.md)
- [Concurrent LRU](11-practice/lru.md)
- [Пересечение слайсов](11-practice/intersect.md)

## Код-ревью

Восемь коротких сервисов с намеренными дырами — в [12-review](12-review/):

- [HTTP-прокси](12-review/http-proxy.md)
- [Параллельная загрузка](12-review/parallel-fetch.md)
- [Конкурентный кеш](12-review/concurrent-cache.md)
- [Первый успешный](12-review/first-success.md)
- [Работа с БД](12-review/db.md)
- [Обработчик событий](12-review/event-handler.md)
- [Загрузка пользователя](12-review/load-user.md)
- [Graceful shutdown](12-review/graceful-shutdown.md)

---

## Лицензия

[MIT](LICENSE) — можно форкать, решать, тащить в свои конспекты.
