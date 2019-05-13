Вы можете использовать метод **Where** у билдера, для добавления условий к запросу.
````golang
res, err := connection.Table("users").Where("id", 1).Get()
````

По умолчанию условие сравнение проверяется через равенство "=", но вы можете изменить это поведение передав все три аргумента в метод **Where**.
````golang
res, err := connection.Table("users").Where("id", ">=", 1).Get()
// select `id`, `last_name` from `users` where `id` >= ?

res, err := connection.Table("users").Where("id", "<>", 1).Get()
// select `id`, `last_name` from `users` where `id` <> ?

res, err := connection.Table("users").Where("last_name", "like", "admi%").Get()
// select `id`, `last_name` from `users` where `id` like ?
````

Вы можете группировать условия написав их друг за другом. Тогда они будут объединены с логическим оператором **and**.
````golang
res, err := connection.Table("users").
            Where("id", 1).
            Where("last_name", "admin").
            Get()
// select `id`, `last_name` from `users` where `id` = ? and `last_name` = ?
````

Если требуется объединение по логике **or** используйте метод **OrWhere**.
````golang
res, err := connection.Table("users").
            Where("id", 1).
            OrWhere("id", 2).
            Get()
// select `id`, `last_name` from `users` where `id` = ? or `id` = ?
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
// select `id`, `last_name` from `users` where (`id` = ? or `id` = ?) or (`id` = ? and `last_name` = ?)
````