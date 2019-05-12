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
res, err := connection.Table("users").SelectRaw("updated_at as last_update").Get() // or

res, err := connection.Table("users").SelectRaw("TIMESTAMPDIFF(DAY, created_at, NOW()) as reg_days").Get()
````
Все дополнительные аргументы в **SelectRaw** будут считать как параметры запроса.
````golang
res, err := connection.Table("users").SelectRaw("likes_cnt >= ? as is_popular", 10).Get()
````
### Отладка запросв
Для отладки и проверки составленного запроса замените метод **Get()** на метод **ToSql()**. В качестве результата будет возвращена строка содержащая запрос к бд.
````golang
query := connection.Table("users").Select("id").SelectRaw("likes_cnt >= ? as is_popular", 10).ToSql()
// select `id`, likes_cnt >= ? as is_popular from `users`
````
