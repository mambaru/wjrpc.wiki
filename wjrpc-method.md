[<< Назад](home)

### [method](../blob/master/wjrpc/wjrpc/method/method.hpp)

Предназначен для включения в список методов обработчика запросов [jsonrpc::handler](jsonrpc_handler). Предоставляет имя метода, обработчик входящих запросов, механизмы для отправки запросов и обработки ответов.

```cpp
template< typename... Args>
struct method;
```

##### Параметры шаблона

* Args - список параметров должен включать конструкции `name` (обязательно), `invoke`(опционально), `call`(если необходим), в произвольном порядке. 

```cpp
JSONRPC_TAG(foo)

struct foo: method<
  name<_foo_>,
  invoke< json::value<int>, json::value<int>, foo_handler >,
  call< json::value<int>, json::value<int> >
>
{};
```

Этот метод может принимать запросы и уведомления вида:

```json
{"jsonrpc":"2.0","method":"foo","params":1,"id":1234}
{"jsonrpc":"2.0","method":"foo","params":1}
```
Варианты ответа:
```json
{"jsonrpc":"2.0","result":1,"id":1234}
{"jsonrpc":"2.0","error":{"code":-32602,"message":"Invalid params."},"id":1234}
```

В зависимости от комбинаций включения, возможны следующие варианты построения обработчика jsonrpc-метода:

| name |  invoke | call | результат включения |  
|----------|------------|-------|--------------------------------|
| -  | -  | -  | Ошибка компиляции  |
| -  | -  | + | Ошибка компиляции  |
| -  | + | -  | Ошибка компиляции  |
| -  | + | + | Ошибка компиляции  |
| + | -  | -  | На входящий запрос автоматический ответ сообщением об ошибке (-32001, "Method not implementation."). Исходящие запросы невозможны (ошибка компиляции)                                  |
| + | -  | + | Возможно делать исходящие запросы. На входящий запрос автоматический ответ сообщением об ошибке (-32001, "Method not implementation.").  |
| + | + | -  | Обработка только входящих запросов. Исходящие запросы невозможны (ошибка компиляции)  |
| + | + | + | Обработка входящих запросов, отправка запросов и получения ответов.  |

#### Входящие запросы  `invoke`

```cpp
template<typename JParams, typename JResult, typename Handler, typename JError = error_json>
struct invoke;
```

* *JParams* - json описание запроса
* *JResult*   - json описание ответа
* *Handler* - обработчик запроса
* *JError* - json описание ошибки

На вход `invoke` приходит уже распарсенный объект [jsonrpc::incoming_holder](jsonrpc_incoming_holder), с помощью которого десериализуется поле params запроса, если это не уведомление то формируется callback обертка, которые передаются  обработчику метода *Handler*. 

Обработчик *Handler* должен реализовывать шаблонный operator() со следующими параметрами:

* **t** - контекст вызова. . Если `method` включен список методов `jsonrpc::handler` то это ссылка на [jsonrpc::handler](jsonrpc_handler)
* **params** - запрос `std::unique_ptr< JParams::target >` ( JParams::target - исходный тип запроса, заданный в json)
* **callback** - функция обратного вызова, для отправки ответа. Формат функции:
  * **result** - ответ `std::unique_ptr< JResult::target >` ( JResult::target - исходный тип запроса, заданный в json)
  * **err** - сообщение об ошибке

Параметр **params** может быть `nullptr` (jsonrpc-запрос без параметров). Если **callback** равно `nullptr` то это уведомление (ответ не требуется). В штатном режиме в **callback** первым параметром передается ответ, вторым nullptr (нет ошибок). Сообщение об ошибке передается вторым параметром (объект jsonrpc::error), в этом случае первый параметр игнорируется. Ответ может быть `nullptr` (`{ ..."result":null ...}`). Пример:

```cpp
struct foo_handler
{
  template<typename T>
  void operator()(T& t, std::unique_ptr<int> params,  
      std::function< void(
        std::unique_ptr<int> result, 
        std::unique_ptr<wfc::jsonrpc::error> err
      ) > callback
  ) const
  {
    if ( callback != nullptr )
      callback(std::move(params), nullptr);
  }
};
```

Типы-члены класса invoke

| тип | определение | описание |
|------|----------------------|----------------|
| `params_json` | `JParams`  | |
| `result_json`    | `JResult` ) |  |
| `error_json`      | `JError` |  |
| `params_type` | `params_json::target` |  |
| `result_type` | `result_json::target` |  |
| `error_type` | `error_json::target` |  |
| `params_ptr` | `std::unique_ptr<params_type>` |  |
| `result_ptr` | `std::unique_ptr<result_type>` |  |
| `error_ptr` | `std::unique_ptr<error_type>` |  |

Функции-члены класса invoke

```cpp
  template<typename T, typename TT>
  void operator()(
    T& t, 
    TT&,
    typename T::holder_type holder, 
    typename T::outgoing_handler_t outgoing_handler
  ) ;
```
Параметры: 
**t** - контекст вызова, определяется реализацией. Если `method` включен список методов `jsonrpc::handler` то это ссылка на [jsonrpc::handler](jsonrpc_handler)
**tt** - второй контекст вызова, определяется реализацией. Если `invoke` используется в  `method` то это ссылка на объект `method`
**holder** - входящий запрос см. [jsonrpc::incoming_holder](jsonrpc_incoming_holder)
**outgoing_handler** - обработчик результата (принимает сериализованный jsonrpc-объект)

Десереализует параметры (JParams), формирует `callback` и вызывает `Handler::operator()`. В случае ошибки десериализации JParams отправляется ошибка invalid_params, а обработчик не вызывается. Перехватывает все исключения обработчика, отправляет server_error и пробрасывает исключение дальше. 

#### Исходящие запросы `call`

```cpp
template<typename JParams, typename JResult>
struct call;
```

* *JParams* - json описание запроса
* *JResult*   - json описание ответа

Обработчик ответа задается, при вызове  `method::call`

Типы-члены класса invoke

| тип | определение | описание |
|------|----------------------|----------------|
| `params_json` | `JParams`  | |
| `result_json`    | `JResult` ) |  |
| `error_json`      | `JError` |  |
| `params_type` | `params_json::target` |  |
| `result_type` | `result_json::target` |  |
| `error_type` | `error_json::target` |  |
| `params_ptr` | `std::unique_ptr<params_type>` |  |
| `result_ptr` | `std::unique_ptr<result_type>` |  |
| `error_ptr` | `std::unique_ptr<error_type>` |  |

Функции-члены класса ```call```:
```cpp
  template<typename T, typename TT>
  void operator()(
    T& t, 
    TT& tt, 
    params_ptr req, 
    std::function< void (result_ptr, error_ptr)>&& callback
  ) const
```
Параметры: 
* **t** - контекст вызова, определяется реализацией. Если `method` включен список методов `jsonrpc::handler` то это ссылка на [jsonrpc::handler](jsonrpc_handler)
* **tt** - второй контекст вызова, определяется реализацией. Если `invoke` используется в  `method` то это ссылка на объект `method`
* **req** - запрос 
* **callback** - функция обратного вызова, для обработки ответа. Аргументы  callback функции:
  * **result_ptr** - ответ `std::unique_ptr< JResult::target >` ( JResult::target - исходный тип запроса, заданный в json)
  * **error_ptr** - сообщение об ошибке

#### Функции члены `method`

```cpp
const char* name() const 
```
Возвращает имя метода. Предоставляется структурой `name` из шаблонных параметров

```cpp
template<typename T>
void operator()(T& t, typename T::holder_type holder, typename T::outgoing_handler_t outgoing_handler) const
```
Обработчик входящего запроса. Десериализует  
Параметры: 
* **t** - контекст вызова, определяется реализацией. Если `method` включен список методов `jsonrpc::handler` то это ссылка на [jsonrpc::handler](jsonrpc_handler)
* **holder** - входящий запрос см. [incoming_holder](incoming_holder)
* **outgoing_handler** - обработчик результата (принимает сериализованный jsonrpc-объект)

```cpp
template<typename T, typename ResultPtr, typename Callback>
void call(T& t, ResultPtr req, Callback callback) const
```
Осуществляет удаленный вызов. Сериализует и отправляет запрос, принимает и десериализует ответ 
* **t** - контекст вызова, определяется реализацией. Если `method` включен список методов `jsonrpc::handler` то это ссылка на [jsonrpc::handler](jsonrpc_handler)
* **params** - запрос `std::unique_ptr< JParams::target >` ( JParams::target - исходный тип запроса, заданный в json)
* **callback** - функция обратного вызова, для отправки ответа. Формат функции:
  * **result** - ответ `std::unique_ptr< JResult::target >` ( JResult::target - исходный тип запроса, заданный в json)
  * **err** - сообщение об ошибке

[<< Назад](home)