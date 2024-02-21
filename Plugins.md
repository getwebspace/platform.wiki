## Installing plugins
Place it in the `plugin` folder and connect it to `installed.php` by adding the line:
```php
<?php declare(strict_types=1);

/** @var \DI\Container $container */

// file for setup plugins
// by $plugins register your plugin
$plugins = $container->get('plugin');

// Example
$plugins->register(\Plugin\Example\ExamplePlugin::class);

// or..
$plugins->register(new \Plugin\Example\ExamplePlugin($container));
```

## Plugins

### Turbo App plugin for WebSpace Engine

Link [platform-plugin-turbo](https://github.com/getwebspace/platform-plugin-turbo)

### Russian language for WebSpace Engine
Официальный перевод на русский язык

Link [platform-lang-russian](https://github.com/getwebspace/platform-lang-russian)

### Ukrainian language for WebSpace Engine
Офіційний переклад українською мовою

Link [platform-lang-ukrainian](https://github.com/getwebspace/platform-lang-ukrainian)

### SearchOptimization
Search engine optimization plugin, generates XML files: SiteMap, Google Merchant Feed, Hotline, Yandex Market

Link [platform-plugin-seo](https://github.com/getwebspace/platform-plugin-seo)