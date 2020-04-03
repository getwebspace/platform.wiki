`App\Domain\Entities\User`

### Поля
|Поле|Тип|Описание|
|--- |--- |--- |
|uuid *|Uuid(36)|Уникальный идентификатор|
|username *|String(50)|Имя пользователя (логин)|
|email *|String(120)|E-Mail адрес пользователя|
|phone|String(25)|Телефон пользователя|
|password *|String(140)|Хешированный пароль пользователя|
|firstname|String(50)|Имя пользователя|
|lastname|String(50)|Фамилия пользователя|
|status *|UserStatusType|Статус пользователя|
|level *|UserLevelType|Уровень доступа пользователя|
|register|DateTime|Дата регистрации пользователя|
|change|DateTime|Дата последнего изменения пользователя|

### Методы
|Сигнатура|Описание|
|--- |--- |
|addFile(App\Domain\Entities\File $file)|Добавление файла|
|addFiles(array $files)|Добавление нескольких файлов|
|removeFile(App\Domain\Entities\File $file)|Удаление файла|
|removeFiles(array $files)|Удаление нескольких файлов|
|clearFiles()|Удаление всех файлов|
|getFiles($raw = false)|Получение списка файлов|
|hasFiles()|Вернет true если есть файлы|
