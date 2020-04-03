## Примесь `mixin/recaptcha.twig`
Подключает JavaScript библиотеку [reCAPTCHA](https://www.google.com/recaptcha/intro/v3.html) от Google.

### Параметры в настройках
- `integration_recaptcha` - включает выключат проверку reCAPTCHA
- `integration_recaptcha_public` - публичный ключ
- `integration_recaptcha_private` - приватный ключ

### Метод `grecaptcha.getToken`
После загрузки библиотеки миксин добавляет в объект `grecaptcha` метод `async getToken()`.  
При использовании которого возвращается токен reCAPTCHA.

### Пассивный обработчик форм
Добавьте тегу `form` атрибут `data-grecaptcha` и при событии `submit` будет получен токен reCAPTCHA, который будет добавлен как `input` в форму и событие `submit` будет брошено снова.

### SRC
[/src/Template/mixin/recaptcha.twig](https://github.com/0x12f/platform/blob/master/src/Template/mixin/recaptcha.twig)