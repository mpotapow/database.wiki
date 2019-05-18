### Inner Join Clause

С помощью конструктора запросов, вы также можете писать join выражения. Для того чтобы выполнить запрос с "inner join" используется метод **Join**. В качестве первого аргумента передается название таблицы, а последующие аргументы отвечают за условие присоединения таблицы.
````golang
res, err := connection.Table("users").
            Select("users.id", "user_images.id").
            Join("user_images", "users.id", "=", "user_images.user_id").
            Get()
// select `users`.`id`, `user_images`.`id` from `users` inner join `user_images` where `users`.`id` = `user_images`.`user_id`
````

### Left Join / Right Join Clause

Если вам требуется построить запрос с использованием "left join" или "right join" используйте соответствующие методы **LeftJoin** и **RightJoin**.
````golang
res, err := connection.Table("users").
            LeftJoin("user_images", "users.id", "=", "user_images.user_id").
            Get()
// select * from `users` left join `user_images` where `users`.`id` = `user_images`.`user_id`

res, err := connection.Table("users").
            RightJoin("user_images", "users.id", "=", "user_images.user_id").
            Get()
// select * from `users` right join `user_images` where `users`.`id` = `user_images`.`user_id`
````

### Cross Join Clause

Чтобы выполнить перекрестное соединение, используйте метод **CrossJoin** с именем таблицы, к которой вы хотите выполнить перекрестное соединение. Перекрестные объединения генерируют декартово произведение между первой таблицей и объединенной таблицей.
````golang
res, err := connection.Table("sizes").
            CrossJoin("colours").
            Get()
// select * from `sizes` cross join `colours`
````

### Advanced Join Clauses

Вы также можете указать более сложные условия соединения. Для начала передайте функцию в качестве второго аргумента в метод join. Функция получит объект **JoinQueryBuilder**, который позволяет вам указать ограничения на предложение join.
````golang
res, err := connection.Table("users").
            Join("user_images", func(q contracts.JoinQueryBuilder) {
	        q.On("users.id", "=", "user_images.user_id").
	        Where("users.id", 1)
	    }).
            Get()
// select * from `users` inner join `user_images` where `users`.`id` = `user_images`.`user_id` and `users`.`id` = ?
````

### Sub-Query Joins

Вы можете использовать методы **JoinSub**, **LeftJoinSub** и **RightJoinSub**, чтобы присоединить запрос к подзапросу.
````golang
builder := connection.Table("user_images").Where("id", 1)

res, err := connection.Table("users").
            JoinSub(builder, "um", "users.id", "=", "um.user_id").
            Get()
// select * from `users` inner join (select * from `user_images` where `id` = ?) as `um` where `users`.`id` = `um`.`user_id`

// is equal 
res, err := connection.Table("users").
            JoinSub(builder, "um", func(q contracts.JoinQueryBuilder) {
	        q.On("users.id", "=", "um.user_id")
	    }).
            Get()

// is equal
res, err := connection.Table("users").
            JoinSub(func(q contracts.QueryBuilder) {
	        q.From("user_images").Where("id", 1)
	    }, "um", "users.id", "=", "um.user_id").
            Get()
````