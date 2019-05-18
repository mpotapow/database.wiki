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


### Advanced Join Clauses


### Sub-Query Joins
