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
