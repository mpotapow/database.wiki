Вы можете использовать метод **Transaction** для того чтобы выполнить ваши операции внутри транзакции базы данных.
````golang
connection.Transaction(func(tc contracts.TransactionConnection) error {

    user := map[string]interface{}{
	"name": "Super Admin",
    }

    res := tc.Table("users").
	   Insert(user)
    
    return errors.New("Some error!")
})
````   
Вам не нужно следить за тем, чтобы в нужный момент зафиксировать или откатить транзакцию. Если функция возвратит ошибку, транзакция автоматически будет откачена. Если же передать **nil**, то транзакция будет зафиксирована.

### Manually Using Transactions

Если вам необходимо самостоятельно управлять фиксацией и откатом транзакции, то можно получить ее контекст, вызвав тот же метод **Transaction**.
````golang
tx := connection.Transaction()
````

После получения контекста транзакции, нам становятся доступны методы, **BeginTransaction()** для начала транзакции, **RollBack** отката и **Commit** для ее фиксации.
````golang
tx := connection.Transaction()
tx.BeginTransaction()
// ...
tx.Commit() // or
tx.RollBack(nil)
````

Метод **RollBack** принимает в качестве аргумента уровень вложенности транзакции для отката. Для создания еще одной транзакции, необходимо заново получить ее через **connection.Transaction()**.