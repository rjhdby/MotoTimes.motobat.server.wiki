# setrole
### Обязательные параметры
* **userid** - идентификатор пользователя полученный при авторизации в VK
* **role** - роль

### Допустимые значения **role**
* readonly
* standart
* moderator
* advanced
* administrator

### Положительный ответ
* **response** = "**ok**"

### Ошибки
* **PREREQUISITES**
* **NO USER**
* **ALREADY IN ROLE**
* **NO SUCH ROLE**