Connects JavaScript library [reCAPTCHA](https://www.google.com/recaptcha/intro/v3.html) from Google.

### Options in Settings (CUP)
- `integration_recaptcha` - enable disable checkreCAPTCHA
- `integration_recaptcha_public` - public key
- `integration_recaptcha_private` - private key

### Method `grecaptcha.getToken`
After loading the library, the mixin adds an `async getToken()` method to the `grecaptcha` object.
When used, a reCAPTCHA token is returned.

### Passive Form Processor
Add the `data-grecaptcha` attribute to the `form` tag and the `submit` event will receive a reCAPTCHA token, which will be added as `input` to the form and the `submit` event will be thrown again.

### SRC
[/src/Template/mixin/recaptcha.twig](https://github.com/getwebspace/platform/blob/master/src/Template/mixin/recaptcha.twig)