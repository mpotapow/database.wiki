### Создание конфига
Для того, чтобы начать работать с нашей базой данных, вначале необходимо создать конфиг, с настройками подключения. Для этого нужно заполнить структуру **DatabaseConfig**. 
В примере мы будем заполнять структуру из json файла, вы можете использовать любой другой формат.
````golang
func main() {
    var conf = loadDatabaseConfig()
    // ...
}

func loadDatabaseConfig() *config.DatabaseConfig {
    var conf = kernel.NewDatabaseConfig()
    content, _  := ioutil.ReadFile("config/database.json")

    err := json.Unmarshal(content, &conf)
    if err != nil {
        panic(err)
    }

    return conf
}
````
Пример файла database.json
````json
{
  "default": "mysql",
  "connections": {
    "mysql": {
      "driver": "mysql",
      "host": "localhost",
      "port": "3306",
      "database": "database",
      "password": "guest",
      "username": "guest",

      "strict": true,
      "timezone": "",
      "charset": "utf8mb4",
      "collation": "utf8mb4_unicode_ci"
    }
  }
}
````
### Создание подключения
После того как мы получили структуру с конфигурацией подключения, можно приступать к создания менеджера подключений и самого соединения с базой данных.
````golang
func main() {
    // ...
    var manager = kernel.NewDatabaseManager(conf)
    var connection = manager.Connection("mysql")
}
````
Подключение к бд происходит в момент получения соединения у менеджера подключений, причем оно будет одно для всех последующих вызовов. На данный момент поддерживается всего один драйвер работы с базой данных - **mysql**.