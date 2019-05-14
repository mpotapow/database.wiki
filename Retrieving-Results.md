Вы можете начать строить запрос используя метод **Table**, первым аргументом которого указывается название таблицы. Либо получить объект построителя запросов напрямую через метод **Query**, в изначальном виде, без указания таблицы из которой производится выборка.
````golang
builder := connection.Query()
builder.From("users") // equal connection.Table("users")
````

Если требуется более сложная логика в указании таблицы, используйте метод **FromRaw**.
````golang
builder := connection.Query().FromRaw("users as u")
````

Вы также можете сделать вложенный запрос используя метод **FromSub**.
````golang
builder := connection.Query().
           FromSub("select `id` from `users` where `id` = 1", "u")
// select * from (select `id` from `users` where `id` = 1) as `u`
````
Также вы можете составить вложенный запрос используя билдер, передав в качестве первого аргумента функцию.
````golang
builder := connection.Query().
           FromSub(func(q contracts.QueryBuilder) {
	       q.Select("id").From("users").Where("id", 1)
	   }, "u").
// select * from (select `id` from `users` where `id` > ?) as `u`
````

Для непосредственно совершения запроса в базу данных и получения результата используйте метод **Get**.
Метод возвращает объект типа *sql.Rows и в случае ошибки объект error в качестве второго возвращаемого результата.
````golang
res, err := connection.Table("users").Get()
defer res.Close() // Не забудьте закрыть результат
````
### Debugging

Для отладки и проверки составленного запроса замените метод **Get** на метод **ToSql**. В качестве результата будет возвращена строка содержащая запрос к бд.
````golang
query := connection.Table("users").
         Select("id").
         SelectRaw("likes_cnt >= ? as is_popular", 10).
         ToSql()
// select `id`, likes_cnt >= ? as is_popular from `users`
````

### Aggregates

Конструктор запросов также предоставляет различные агрегатные методы, такие как **count**, **max**, **min**, **avg**, и **sum**.
````golang
res, err := c.Table("users").Count("*")

res, err := c.Table("users").Max("id")
// ...
````
