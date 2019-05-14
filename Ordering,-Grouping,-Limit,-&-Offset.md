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

````golang
res, err := connection.Table("users").
            Select("last_name").
            SelectRaw("count(*) as cnt").
            GroupBy("last_name").
            Having("cnt", "<=", 1).
            Get()
// 
````