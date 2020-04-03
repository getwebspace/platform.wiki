`App\Domain\Entities\Catalog\Order`

### Поля
|Поле|Тип|Описание|
|--- |--- |--- |
|uuid *|Uuid(36)|Уникальный идентификатор|
|serial|String(7)|Уникальный идентификатор заказа|
|user_uuid|Uuid(36)|Идентификатор пользователя получателя|
|delivery|array[client,address]|Параметры доставки|
|shipping|DateTime|Дата доставки|
|comment|String(500)|Комментарий к заказу|
|phone|String(50)|Телефон клиента|
|email|String(50)|Телефон клиента|
|list|array|Список товаров в заказе|
|status|CatalogOrderStatusType|Статус заказа|
|date|DateTime|Дата создания|
|external_id|String|Внешний идентификатор заказа|
|export|String|Метка отвечающая за происхождение заказа|

### Методы
-
