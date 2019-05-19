Построитель запросов также может использоваться для удаления записей из таблицы с помощью метода **Delete**. Вы можете ограничить операторы **Delete**, добавив оператор **Where**.
````golang
res := connection.Table("users").
       Where("name", "Test").
       Delete()
````

Если вам необходимо полностью очистить таблицу, то используйте метод **Truncate**.
````golang
res := connection.Table("users").Truncate()
````