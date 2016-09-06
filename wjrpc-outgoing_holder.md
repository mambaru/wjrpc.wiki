## [outgoing_holder](../blob/master/wjrpc/outgoing/outgoing_holder.hpp)

[<< Назад](home)

Контейнер исходящих запросов с функцией отложенной сериализации сообщений. 

Типы:

| Имя | Определение | Описание |
|------|----------------|----------------|
| `result_handler_t`   | `std::function< void(incoming_holder) >` | Обработчик результата для исходящего запроса |
| `basic_serializer_t`   | `std::function< data_ptr() >` | общий сериализатор   |
| `request_serializer_t`   | `std::function< data_ptr(const char* name, call_id_t id) >` | сериализатор исходящих запросов   |
| `notify_serializer_t`   | `std::function< data_ptr(const char* name) >` | сериализатор исходящих уведомлений |

### Конструкторы

`outgoing_holder();` - пустой объект 
  
```cpp
outgoing_holder(data_ptr d);
``` 
Без отложенной сериализации
* **d** - полностью сериализованный result, error

```cpp
outgoing_holder(const char* name, data_ptr d);
``` 
Полностью сериализованный notify. Для других типов сообщений не имеет смысла, т.к. запросы требуют обработчика результата, а сообщения result или error, не содержат поля **method**
* **name** - имя метода
* **d** - полностью сериализованное сообщение типа notify

```cpp
outgoing_holder(basic_serializer_t serializer);
``` 
Отложенная сериализация result или error
* **serializer** - функция сериализации

```cpp
outgoing_holder(
  const char* name, 
  data_ptr d, 
  result_handler_t rh, 
  call_id_t call_id );
```
Полностью сериализованный request
* **name** - имя метода
* **d** - полностью сериализованное сообщение типа request
* **rh** - обработчик результата запроса 
* **call_id** - идентификатор вызова

```cpp
outgoing_holder(
  const char* name, 
  notify_serializer_t ns, 
  request_serializer_t rs, 
  result_handler_t rh, 
  call_id_t call_id);
``` 
Отложенная сериализация исходящих запросов и уведомлений. 
* **name** - имя метода
* **ns** - сериализатор для уведомлений (==nullptr для запросов)
* **rs** - сериализатор для запросов (==nullptr для уведомлний)
* **rh** - обработчик результата запроса 
* **call_id** - идентификатор вызова (для запросов)

[<< Назад](home)