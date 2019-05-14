### Простой Where

Вы можете использовать метод **Where** у билдера, для добавления условий к запросу.
````golang
res, err := connection.Table("users").Where("id", 1).Get()
````

По умолчанию условие сравнение проверяется через равенство "=", но вы можете изменить это поведение передав все три аргумента в метод **Where**.
````golang
res, err := connection.Table("users").Where("id", ">=", 1).Get()
// select * from `users` where `id` >= ?

res, err := connection.Table("users").Where("id", "<>", 1).Get()
// select * from `users` where `id` <> ?

res, err := connection.Table("users").Where("last_name", "like", "admi%").Get()
// select * from `users` where `id` like ?
````

Вы можете группировать условия написав их друг за другом. Тогда они будут объединены с логическим оператором **and**.
````golang
res, err := connection.Table("users").
            Where("id", 1).
            Where("last_name", "admin").
            Get()
// select * from `users` where `id` = ? and `last_name` = ?
````

Если требуется объединение по логике **or** используйте метод **OrWhere**.
````golang
res, err := connection.Table("users").
            Where("id", 1).
            OrWhere("id", 2).
            Get()
// select * from `users` where `id` = ? or `id` = ?
````

Для организации группировки условий передайте в качестве первого аргумента функцию.
````golang
res, err := connection.Table("users").
            Where(func(q contracts.QueryBuilder) {
	        q.Where("id", 2).OrWhere("id", 3)
	    }).
	    OrWhere(func(q contracts.QueryBuilder) {
	        q.Where("id", 1).Where("last_name", "admin")
	    }).
            Get()
// select * from `users` where (`id` = ? or `id` = ?) or (`id` = ? and `last_name` = ?)
````

Рассмотрим несколько примеров различных вариаций условий, типичных для задач построения запроса. Полный список всех доступных условий смотрите в [контракте](https://github.com/mpotapow/database/blob/master/contracts/query_builder.go).
````golang
res, err := connection.Table("users").WhereNull("last_name").Get()
// select * from `users` where `last_name` is null

res, err := connection.Table("users").WhereNotNull("last_name").Get()
// select * from `users` where `last_name` is not null

res, err := connection.Table("users").WhereIn("id", 1, 2, 3).Get()
res, err := connection.Table("users").WhereIn("id", []interface{}{1, 2, 3}).Get() // is equal
// select * from `users` where `id` in (?, ?, ?)

res, err := connection.Table("users").WhereColumn("created_at", "updated_at").Get()
// select * from `users` where `created_at` = `updated_at`

res, err := connection.Table("users").WhereBetween("id", 1, 10).Get()
// select * from `users` where `id` between ? and ?

res, err := connection.Table("users").WhereDate("created_at", "2019-03-17 15:41:57").Get()
// select * from `users` where date(`created_at`) = ?

date := time.Date(2018, 12, 12, 22, 57, 9, 0, time.Local)
res, err := connection.Table("users").WhereDate("created_at", "!=", date).Get()
// select * from `users` where date(`created_at`) != ?
````

Вы можете составить произвольное условие where, с помощью метода **WhereRaw**. 
Первым аргументом метод принимает условие, а последующие расцениваются как параметры запроса. 
````golang
date := time.Date(2018, 12, 12, 22, 57, 9, 0, time.Local)

res, err := connection.Table("users").
            WhereRaw("created_at = ? or created_at = '2019-01-01 00:00:00'", date).
            Get()
// select * from `users` where created_at = ? or created_at = '2019-01-01 00:00:00'
````
### Вложенный Where

Вы можете писать вложенные запросы внутри метода **Where**, передав в качестве аргумента функцию.
````golang
res, err := connection.Table("users").
            Where("id", func(q contracts.QueryBuilder) {
	        q.Select("id").From("users").Where("id", 1)
	    }).
            Get()

res, err := connection.Table("users").
            WhereNotIn("id", func(q contracts.QueryBuilder) {
	        q.Select("id").
                  From("users").
                  Where("id", 1).
                  OrWhere("id", 2)
	    }).
            Get()
// select * from `users` where `id` not in (select `id` from `users` where `id` = ? or `id` = ?)
````