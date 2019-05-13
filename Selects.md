### Простой select

Вы можете начать строить запрос используя метод **Table**, первым аргументом которого указывается название таблицы. Либо получить объект построителя запросов напрямую через метод **Query**, в изначальном виде, без указания таблицы из которой производится выборка.
````golang
builder := connection.Query()
builder.From("users") // equal connection.Table("users")
````

Для того, чтобы ограничить выборку колонок из базы данных, мы можете использовать метод **Select**. Если его опустить, то будут выбраны все колонки.
````golang
res, err := connection.Table("users").Select("id").Get()
````

Вы также можете передать несколько колонок, через запятую.
````golang
res, err := connection.Table("users").Select("id", "name", "email").Get()
````

Вы можете составить произвольный select, с помощью метода **SelectRaw**.
````golang
res, err := connection.Table("users").
            SelectRaw("updated_at as last_update").
            Get()

res, err := connection.Table("users").
            SelectRaw("TIMESTAMPDIFF(DAY, created_at, NOW()) as reg_days").
            Get()
````

Все дополнительные аргументы в **SelectRaw** будут считать как параметры запроса.
````golang
res, err := connection.Table("users").
            SelectRaw("likes_cnt >= ? as is_popular", 10).
            Get()
````

### Вложенные select

Для реализации вложенных запросов используйте метод **SelectSub**.
````golang
res, err := connection.Query().
            Select("id", "last_name").
            SelectSub("select `last_name` from `users` where `id` = 1", "admin_last_name").
            From("users").
            Get()
// select `id`, `last_name`, (select `last_name` from `users` where `id` = 1) as `admin_last_name` from `users`
````
Либо вы можете передать функцию в качестве первого аргумента, для построения запроса с помощью билдера.
````golang
res, err := connection.Query().
            Select("id", "last_name").
            SelectSub(func(q contracts.QueryBuilder) {      
                q.Select("last_name").
	          From("users").
		  Where("id", 1)
            }, "admin_last_name").
            From("users").
            Get()
// select `id`, `last_name`, (select `last_name` from `users` where `id` = ?) as `admin_last_name` from `users`
````

### Отладка запросв

Для отладки и проверки составленного запроса замените метод **Get** на метод **ToSql**. В качестве результата будет возвращена строка содержащая запрос к бд.
````golang
query := connection.Table("users").
         Select("id").
         SelectRaw("likes_cnt >= ? as is_popular", 10).
         ToSql()
// select `id`, likes_cnt >= ? as is_popular from `users`
````