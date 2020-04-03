`App\Domain\Entities\GuestBook`

### Поля
|Поле|Тип|Описание|
|--- |--- |--- |
|uuid *|Uuid(36)|Уникальный идентификатор|
|name *|String(50)|Имя автора|
|email *|String(50)|E-Mail адрес автора|
|message *|String|Текст сообщения|
|response|String|Текст сообщения|
|status|GuestBookStatusType|Статус записи|
|date *|DateTime|Дата публикации|

### Методы
-