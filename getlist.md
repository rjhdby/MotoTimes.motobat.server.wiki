# getlist
### Положительный ответ
* **id** = int
* **owner** = int (vk_id)
* **created** = int (unixtime)
* **lat** = float (latilude)
* **lng** = float (longitude)
* **karma** = signed int

### Ошибки
* **NO ACTUAL EVENTS**

### Примеры ответов

    {"ERROR":{"text":"NO ACTUAL EVENTS","object":null}}

    {"RESULT":[{"id":1,"owner":84317954,"created":1436607401,"lat":37.678783416748,"lng":55.727878570557,"karma":0},{"id":2,"owner":84317954,"created":1436607426,"lat":37.678771972656,"lng":55.727180480957,"karma":0}]}