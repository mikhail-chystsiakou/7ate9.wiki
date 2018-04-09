# Design Specification

## Client Architecture

### Network module

Для взаимодействия с сервером клиент использует класс `com.yatty.sevennine.client.NetworkClient`, вынесенный в отдельную библиотеку. 

Инициализация `NetworkClient` производится с помощью класса `com.yatty.sevenatenine.client.network.ClientFactory` при нажатии пользователя на кнопку Connect (MainActivity). Затем `NetworkClient` сохраняется в `ApplicationContext` и используется в других Activity. 

###  ApplicationContext

Класс `com.yatty.sevenatenine.client.ApplicationContext` хранит глобальные переменные и настройки:

* authToken пользователя 
* Имя пользователя 
* Сетевой клиент 