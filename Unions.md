Конструктор запросов также обеспечивает быстрый способ объединения двух запросов, с помощью метода **Union**. Если вам необходимо поведение "union all", то используйте метод **UnionAll**.
````golang
builder := connection.Table("user_images").
	   Where("id", 1)

res, err := connection.Table("users").
            Union(builder).
            OrderBy("id", "asc")
            Get()

// (select * from `users`) union (select * from `user_images` where `id` = ?) order by `id` asc
````