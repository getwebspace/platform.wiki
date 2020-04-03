`App\Domain\Entities\Publication\Category`

### Поля
|Поле|Тип|Описание|
|--- |--- |--- |
|uuid *|Uuid(36)|Уникальный идентификатор|
|address *|String(255)|Уникальный адрес категории|
|title *|String(255)|Заголовок категории|
|description *|String(255)|Описание категории|
|parent|Uuid(36)|Уникальный идентификатор родительной категории|
|pagination|Integer|Количество публикаций на страницу в категории|
|children|Boolean|Флаг отвечающий за выборку публикаций вложенных категорий|
|public|Boolean|Флаг отвечающий за выборку категорий в список|
|sort|array[by,direction]|Опрос в публикации|
|meta|array[title,description,keywords]|Мета теги|
|template|array[list,short,full]|Шаблоны|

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