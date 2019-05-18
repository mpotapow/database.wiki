Построитель запросов также предоставляет метод **Insert** для вставки записей в таблицу базы данных. Метод, в качестве аргументов принимает массив имен и значений столбцов, а в ответ возвращает тип **sql.Result**.
````golang
user1 := map[string]interface{}{
    "age":       1,
    "last_name": "User1",
}

user2 := map[string]interface{}{
    "age":       2,
    "last_name": "User2",
}

res := connection.Table("users").Insert(user1, user2)
````