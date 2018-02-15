# API для общения с сервером.

Команды передаются в виде класса с полями, который передается в формате JSON. 

Возможные команды:

- [Connect][Connect]
- [ConnectResponse][ConnectResponse]
- [GameStarted][GameStarted]
- [Attempt][SendAttempt]
- [AttemptResponse][AttemptResponse]

Команды подробно:

### [Connect]: 
Отправляется клиентом для проверки подключения к серверу.  Сервер должен отправить компнду [ConnectResponse][ConnectResponse] в качестве ответа на эту команду.
Поля:
| Поле | Предназначение |
| -------- | ---------------------------|
|String: Name| Имя игрока|

### [ConnectResponse]:
Отет на команду [Connect][Connect] клинета.
Поля:
| Поле | Предназначение | 
| -------- | ---------------------------| 
| String: Name | Имя игрока | 
| Int: Error code | Код ошибки | 