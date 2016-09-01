#### [wfc](home)::[jsonrpc](jsonrpc)::[incoming_holder](../blob/master/wfc/jsonrpc/incoming/incoming_holder.hpp)

Класс `incoming_holder` предназначен для парсинга jsonrpc-строки и десериализации конкретных полей (**id**, **params**,  **result**, **error**). Строка (`std::vector<char>`) с сериализованным jsonrpc-объектом отдается во владение (std::unique_ptr) объекта `incoming_holder`. Это перемещаемый, но не копируемый объект. Для десериализации используется пакет [wfc::json](json), который накладывает ряд ограничений на формат передаваемых данных. Кроме того не поддерживаются пакеты запросов (batch). 

Предполагаемый алгоритм использования:

1. создания объекта `incoming_holder`
2. парсинг
3. проверка на валидность и определение типа запроса
4. десериализация данных полей запроса (в зависимости от типа ) 

TODO: Пример здесь, + ссылка на jsonrpc service

Типы-члены класса incoming_holder

| тип | определение | описание |
|------|----------------------|----------------|
| `data_type` | `::wfc::io::data_type` ( `std::vector<char>` )             | Тип входных/выходных данных |
| `data_ptr`    | `::wfc::io::data_ptr` ( `std::unique_ptr<data_type>` ) | Тип указателя  `data_type`         |
| `iterator`      | `data_type::iterator`                                              | Тип итератор для `data_type`      |
| `raw_t`        | `std::pair< iterator, iterator>`    | Пара итераторов   |
| `clock_t`     | `std::chrono::high_resolution_clock clock_t` | Тип временной отметки |

Инициализация и парсинг.  

| Метод | описание |
|------|----------------------|
| `incoming_holder(data_ptr d)` | Конструктор (выбрасывает исключение )|
| `operator bool ()` | `!empty()` объект инициализирован не нулевым указателем на входные данны |
| `bool empty()` | Нулевой указатель на данные. Объект был инициализирован nullptr, был вызван метод detach либо перемещен |
| `data_ptr parse()` | Парсинг данных на json-валидность и инициализация объекта [incoming](../blob/master/wfc/jsonrpc/incoming/incoming.hpp) ( набор пар итераторов для основных сущностей). Если в буфере не json-объект, либо он не правильный с точки зрения json, то выбрасывается исключение `json::json_error` ("Parse error."). Более подробное сообщение об ошибке можно  получить методом `error_message`. Если в хвосте буфера есть данные (непробельные символы), то их возвращает копию, которой можно инициализировать новый объект `incoming_holder`. |

Методы проверки входного объекта. Вызывать имеет смысл только после парсинга, который прошел без выкидывания исключения.  Метод `is_valid` проверяет что это правильный jsonrpc объект. Определить тип объекта можно соответствующими функциями (`is_request`, `is_response`, `is_notify`, `is_error`)

| Метод | описание |
|------|----------------------|
| `bool has_method() const` |  Есть поле **method** |
| `bool has_result() const` |  Есть поле **result** |
| `bool has_error() const` | Есть поле **error**  |
| `bool has_id() const` |  Есть поле **id** |
| `bool has_params() const` | Есть поле **params** |
| `bool is_request() const` | Это запрос (есть поля **params** и **id**) |
| `bool is_response() const` | Это ответ на запрос (есть поля **result** и **id**) |
| `bool is_notify() const` |    Это уведомление (есть поле **params**, но нет **id**) |
| `bool is_error() const` |   Это ошибка в ответ на запрос (есть поля **error**) |
| `bool is_request_error() const` | Это ошибка в ответ на конкретный запрос  (есть поля **error** и **id**!=null) |
| `bool is_other_error() const` |   Это прочие ошибки (есть поля **error**, но нет **id** или **id**==null )  |
| `bool is_valid() const` | Это корректный jsonrpc запрос ( is_request, is_response, is_notify или is_error ) |

Методы десериализации полей входного объекта. Используются после проверки входного объекта и определения его типа (запрос, уведомление, ответ, ошибка). 

| Метод | описание |
|------|----------------------|
| `bool method_equal_to(const char* name)` | Проверка значения поля **method**. Проверка по сырым данным без учета кавычек (hex-коды и экранированные символы не преобразуются) |
| `std::string method() const` | Возвращает копию строки значения поля **method**  (в сыром виде без кавычек) |
| `raw_t raw_method() const` | Пара итераторов на начало и конец значения поля **method** в json-объекте включая кавычки  |
| `raw_t raw_id() const` | Пара итераторов на начало и конец значения поля **id** в json-объекте включая кавычки (если это строка) |
| `V get_id<V, J = json::value<V> > () const` | Возвращает десериализованное значение поля **id**. V - тип поля, J - json-описание для типа. Для простых типов можно использовать `int id = holder.get<int>()`. Исключение `json::json_error` если поля нет, или формат не соответствует json-описанию J |
| `std::unique_ptr<J::target> get_params<J>() const` | Создает и возвращает десериализованный объект поля **params**. J - json-описание для типа. Сам тип определен в  `J::target`. Исключение `json::json_error` если поля нет, или формат не соответствует json-описанию J |
| `std::unique_ptr<J::target> get_result<J>() const`   | Создает и возвращает десериализованный объект поля **result**. J - json-описание для типа. Сам тип определен в  `J::target`. Исключение `json::json_error` если поля нет, или формат не соответствует json-описанию J |
| `std::unique_ptr<J::target> get_error<J>() const`    | Создает и возвращает десериализованный объект поля **error**. J - json-описание для типа. Сам тип определен в  `J::target`. Исключение `json::json_error` если поля нет, или формат не соответствует json-описанию J |

Методы парсинга и десериализации конкретных полей jsonrpc объекта могут выкидывать исключения, в случае неправильного формата. C помощью `json::json_error::what()` можно получить краткое описание ошибки. Для более полной информации (строка с копией объекта и помеченным местом где произошло исключение символами `>>>`) используются нижеследующие методы. Важно использовать только те соответствующие методы, например если исключение в методе get_result, то сообщение об ошибке можно получить только в `result_error_message`. Другие методы дадут не правильный результат.

| Метод | описание |
|------|----------------------|
| `std::string error_message(const json::json_error& e) const` | Сообщение для исключения json::json_error из метода `parse`  |
| `std::string params_error_message(const json::json_error& e) const` | Сообщение для исключения json::json_error из метода `get_params`   |
| `std::string result_error_message(const json::json_error& e) const` | Сообщение для исключения json::json_error из метода `get_result` |
| `std::string error_error_message(const json::json_error& e) const` |  Сообщение для исключения json::json_error из метода `get_error` |
| `std::string id_error_message(const json::json_error& e) const` | Сообщение для исключения json::json_error из метода `get_id` |

Прочий функционал

| Метод | описание |
|------|----------------------|
| `const incoming& get()  const ` | Возвращает ссылку на объект [incoming](../blob/master/wfc/jsonrpc/incoming/incoming.hpp)|
| `clock_t::time_point time_point() const` | |
| `data_ptr detach()` | Отвязывает входной буфер от объекта. Инициализированные итераторы сбрасываются |
| `data_ptr acquire_params()` | |
