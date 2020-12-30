`App\Domain\Entities\Catalog\Order`

### Поля
|Поле|Тип|Описание|
|--- |--- |--- |
|uuid *|Uuid(36)|UUID|
|serial|String(7)|Unique ID of order|
|user_uuid|Uuid(36)|UUID of client user|
|delivery|array[client,address]|Delivery params|
|shipping|DateTime|Date of delivery|
|comment|String(500)|Order comment|
|phone|String(50)|Client phone|
|email|String(50)|Client email|
|list|array|List of product in order|
|status|CatalogOrderStatusType|Order status|
|date|DateTime|Date of creation order|
|external_id|String|External unique order ID|
|export|String|System field|
|system|String|System field|

### Методы
-
