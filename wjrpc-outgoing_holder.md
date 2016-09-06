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

```cpp
outgoing_holder();
``` 
Пустой объект 
  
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

### Методы

```cpp
data_ptr detach();
```
В зависимости от параметров инициализации сериализует и возвращает JSONRPC сообщение. После вызова этого метода объект становиться недействительным.

```cpp
outgoing_holder clone() const;
```
Клонировать как уведомление. Может использоваться для преобразования запроса в уведомление. Например, можно продублировать запрос в виде уведомления нескольким потребителям.

outgoing_holder clone(call_id_t call_id) const;
Клонировать как запрос с новым идентификатором вызова. Может использоваться для преобразования уведомление в запроса. В этом случае необходимо, чтобы при инициализации был задан сериализаторы и для запросов и для уведомлений. Как правило, так же потребуется заменить обработчик результата. Может использоваться для надежной доставки как запросов так и уведомлений.  

```cpp
bool is_result() const;
bool is_request() const;
bool is_notify() const;
```
Проверка типа сообщения.

```cpp
result_handler_t result_handler() const;
void result_handler(result_handler_t handler);
```
Обработчик результата, для исходящего запроса

```cpp
const char* name() const;
```
Имя метода для запроса или уведомления

```cpp
call_id_t call_id() const;
Идентификатор вызова для запроса
```
[<< Назад](home)
