# Авторизация

POST /auth/login  

Параметры запроса:
* login - Логин пользователя
* password - Пароль пользователя

**Ответ:**  
```javascript
{  
  error: 0,   /* Если 0 - выполнено успешно, любая другая цифра - код ошибки. */
  token: "59e781884b830d16a97fd40cf8c369db", /* Авторизационный токен пользователя */
  fullname: "Администратор", /* Имя пользователя */
  ip: "::1" /* IP пользователя */
}
```

В дальнейшем во всех запросах следует передавать параметр token.

# Получение списка звонков
GET /cdr/list  

Параметры запроса:
* token - Токен пользователя
* filter[time] - время звонка в формате JSON: { start: "YYYY-MM-DD HH:MM:SS", end: "YYYY-MM-DD HH:MM:SS"}
* filter[src] - номер звонящего
* filter[dst] - набираемый номер
* filter[user] - ID пользователя, совершившего звонок (для исходящих) или ответившего на звонок (для входящих)
* lcd - время последней полученной записи в формате YYYY-MM-DD HH:MM:SS (будут возвращены все записи за час до этого времени, если параметр не указан - но записи за час с времени первой записи в соответствии с фильтрами)
* filter[queue] - очередь
* filter[reason] - результат (Не дождался ответа, Разговор состоялся, Завершен администратором, Администратор не ответил, Не ответили, Брошенный, Не удачный, Занято, Завершен клиентом)
* filter[direction] - направление звонка (Входящее, Исходящее)
* filter[agent] - сотрудник

**Ответ:**
```javascript
{
  "data": [
    {  
       "uid": "1558643497.16185", /* ID звонка */
       "time":"2019-05-23 23:31:49", /* Время звонка */
       "src":"89201170225", /* Номер звонящего */
       "dst":"2502", /* Набранный номер */
       "queue":"stalinit", /* Очередь */
       "reason":"RINGDECLINE", /* Результат звонка*/
       "answered":false, /* Был ответ или нет*/
       "direction":"in", /* Входящий (in) или Исходящий (out)*/
       "agent":"2502", /* Сотрудник */
       "hold":4, /* Время ожидания ответа */
       "talk":34 /* Время разговора */
     },
   ... ],
  "total_count": "416730", /* Всего звонков по данным критериям */
  "pos":0,
  "server_footer" :
    {
      "total":"498181", /* Всего звонков по данным критериям */
      "sum_billsec":"9856936", /* Итоговое время разговора в секундах */
      "sum_duration":"12144661", /* Итоговое время в секундах (с учетом времени дозвона) */
      "count_answered":"264000", /* Количество отвеченных звонков */
      "sum_answered":"12144661" /* Суммарное время отвеченных звонков */
     }
}
```

## Получение записи разговора
GET /recording/[id]

Здесь ID звонка следует передать в пути запроса, например **/recording/1558643497.16185**

Параметры запроса:
* token - Токен пользователя

## Совершение звонка
POST /action/call

Параметры запроса:
* token - Токен пользователя
* number - Набираемый номер

**Ответ:**  
```javascript
{  
  error: 0,   /* Если 0 - выполнено успешно, любая другая цифра - код ошибки. */
}
```

## Установка статуса оператора
POST /action/state

Параметры запроса:
* token - Токен пользователя
* state - статус оператора (1 - готов, 0 - не готов)

**Ответ:**  
```javascript
{  
  error: 0,   /* Если 0 - выполнено успешно, любая другая цифра - код ошибки. */
}
```

## Получение информации о пропущенных звонках
GET /calls/missed

Параметры запроса:
* token - Токен пользователя

**Ответ:**  
```javascript
[
  {
     "number":"9500218855", /* Номер телефона звонившего */
     "date":"2019-07-23 18:55:22", /* Дата и время последнего звонка */
     "queuecode":"barre", /* Код очереди */
     "queue":"Barre.one", /* Название очереди */
     "agent":"" /* Имя агента, который не взял трубку (если распределение на агента произошло)*/
   },
   ...
]
```

## Получение списка пользователей
GET /users/list 

Параметры запроса:
* token - Токен пользователя
* filter[name] - логин пользователя (string)
* filter[fullname] - Ф.И.О. пользователя (string)
* filter[phone] - номер пользователя (string)
* filter[state] - статус пользователя (int от 1 до 4 где 1 - активен, 2 - заблокирован, 3 - Удален, 4 - скрытый)

**Ответ:**
```javascript
{
  "data": [
    {  
       "id": "1", /* id */
       "name":"admin", /* логин */
       "phone":"89060293865", /* номер */
       "state":"1", /* статус*/
       "fullname":"Тест Тестовый Тестович", /* Ф.И.О.*/
       "description": "Это я ", /*описание*/
       "user_groups":"["Bus4us","Мострансавто33","Гожик Дожик"]", /* массив названий групп, в которые входит пользователь*/
       "user_groups_ids":"["1","2","3"]", /* массив id групп, в которые входит пользователь*/
     },
   ... ],
  "total_count": "416730",
  "pos":0
}
```
## Добавление\изменение пользователя

POST /users/{id}/save

Параметры запроса:
* token - Токен пользователя
* id - "1" id сохраняемого пользователя (int) /* 0 если добавляем пользователя */
* name - "test" -логин пользователя (string)
* fullname - "тест тестович" - Ф.И.О. пользователя (string)
* phone - "80123456543" -номер пользователя (string)
* state - "1" -статус пользователя (int от 1 до 4 где 1 - активен, 2 - заблокирован, 3 - Удален, 4 - скрытый)
* password - "qwe" - пароль пользователя (string)
* user_groups_ids - "1,2,3" - id групп в которые входит пользователь (strig)

**Ответ:**
```javascript
{
  "message": "Операция прошла успешно" (string)
  "result": "true" (bool)
}
```

## Получение списка групп

GET /groups/list 

Параметры запроса:
* token - Токен пользователя
* filter[name] - название группы(string)
* filter[description] - описание группы (string)

**Ответ:**
```javascript
{
  "data": [
    {  
       "id": "1", /* id */
       "name":"admin", /* имя группы */      
       "description": "Это я ", /*описание*/
       "user_groups":"["login","ligon_test","qwe"]", /* массив логинов пользователе которые входят в группу*/
       "list_users_ids":"["1","2","3"]", /* массив id пользователей которые входят в группу*/
     },
   ... ],
  "total_count": "416730",
  "pos":0
}
```

## Добавление\изменение  группы

POST /groups/{id}/save

Параметры запроса:
* token - Токен пользователя
* id - "1" id сохраняемой группы (int) /* 0 если добавляем группу */
* name - "test" - наименование группы (string)
* description- "тест " - описание группы (string)
* list_users_ids- "1,2,3" - id пользователей  которые входят в группу(strig)

**Ответ:**
```javascript
{
  "message": "Операция прошла успешно" (string)
  "result": "true" (bool)
}
```
## Получение списка телефонов
GET /phones/list 

Параметры запроса:
* token - Токен пользователя
* filter[mac] - MAC-адресс (string)
* filter[model] - Модель (int)
* filter[phone] - Номер (string)
* filter[user_id] - ID пользователя (int)
* filter[login] - Логин (string)
* filter[rules] - ID правила набора (int)

**Ответ:**
```javascript
{
  "data": [
    {  
       default_phone: null
       id: "1"
       login: "login"
       mac: "12:13:14:15:16:18:20"
       model: "1"
       phone: "ph_21345_G432"
       rules: "1"
       user_id: "405"
     },
   ... ],
  "total_count": "416730",
  "pos":0
}
```
## Добавление\изменение телефона

POST /phones/{id}/save

Параметры запроса:
* token - Токен пользователя
* id: 0
* phone: "phone_new"
* model: "1"
* mac: "mac"
* user_id: 1
* login: "login_new"
* password: "password"
* rules: 1
* default_phone: "default_pphone"

**Ответ:**
```javascript
{
  "message": "Операция прошла успешно" (string)
  "result": "true" (bool)
}
```
## Получение списка очередей
GET /queues/list 

Параметры запроса:
* token - Токен пользователя
* filter[id]: 1
* filter[name]: "name"
* filter[fullname]: "fullname"
* filter[url]: "erpico.ru"
* filter[close_on_hangup]: 1
* filter[sl]: 20
* filter[viq]: 1
* filter[service_id]: 0
* filter[pattern]: "pattern_name"
* filter[hidden]: 0

**Ответ:**
```javascript
{
  "data": [
    {  
       close_on_hangup: "1"
       description: "qwertttttt"
       fullname: "Тестовая"
       hidden: "0"
       id: "14"
       name: "main"
       pattern: "first"
       service_id: "0"
       sl: "20"
       url: "about:blank"
       viq: "1"
     },
   ... ],
  "total_count": "416730",
  "pos":0
}
```
## Добавление\изменение очереди

POST /queues/{id}/save

Параметры запроса:
* token - Токен пользователя
* id: 0
* name: code
* fullname: name
* description: description
* url: url
* close_on_hangup: 20
* sl: 1447
* pattern: first
* service_id: 8
* viq: 1
* hidden: 0

**Ответ:**
```javascript
{
  "message": "Операция прошла успешно" (string)
  "result": "true" (bool)
}
```
## Получение списка каналов
GET /channels/list 

Параметры запроса:
* token - Токен пользователя
* filter[id]: 1
* filter[provider]: 1
* filter[login]: "login"
* filter[phone]: "phone_number"
* filter[rules]: 4

**Ответ:**
```javascript
{
  "data": [
    {  
      id: "1"
      login: "admin"
      phone: "phone_number"
      provider: "1"
      rules: "1"
     },
   ... ],
  "total_count": "416730",
  "pos":0
}
```
## Добавление\изменение канала

POST /channels/{id}/save

Параметры запроса:
* token - Токен пользователя
* id: 0 - id канала
* phone: phne_test - телефон
* provider: 2 - id провайдера
* login: admin_test - логин
* password: admin_testtt - пароль
* rules: 2 - id правила

**Ответ:**
```javascript
{
  "message": "Операция прошла успешно" (string)
  "result": "true" (bool)
}
```