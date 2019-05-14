### OrderBy

Метод **OrderBy** позволяет вам сортировать результат запроса, по переданной колонке.
````golang
res, err := connection.Table("users").OrderBy("id", "desc").Get()
res, err := connection.Table("users").OrderByDesc("id").Get() // is equal
// select * from `users` order by `id` desc
````

Вы также можете указать более сложный алгоритм сортировки с помощью метода **OrderByRaw**.
````golang
res, err := connection.Table("users").
            OrderByDesc("id")
            OrderByRaw("(updated_at - created_at) desc").
            Get()
// select * from `users` order by `id` desc, updated_at - created_at asc
````

### GroupBy / Having 
Для группировки результатов запроса используются методы **GroupBy** и **Having**. Метод **Having** по сигнатуре идентичен методу **Where**.
````golang
res, err := connection.Table("users").
            Select("last_name").
            SelectRaw("count(*) as cnt").
            GroupBy("last_name").
            Having("cnt", "<=", 1).
            Get()
// 
````
Вы также можете составить произвольное условие фильтрации группировки с помощью метода **HavingRaw**.
````golang
res, err := connection.Table("users").
            Select("last_name").
            GroupBy("last_name").
            HavingRaw("max(id) > ?", 15).
            Get()
// select `last_name` from `users` group by `last_name` having min(id) < ?
````

### Offset / Limit

Для ограничения результатов выборки вы можете использовать методы **Offset** и **Limit**.
````golang
res, err := connection.Table("users").Offset(10).Limit(5).Get()
// select * from `users` limit 5 offset 10
````