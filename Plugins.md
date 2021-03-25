## Installing plugins
Place it in the `plugin` folder and connect it to` index.php` by adding the line:
```php
// awesome plugin
$plugins->register(new \Plugin\Awesome\AwesomePlugin($container));
```

## Plugins
### SearchOptimization
Search engine optimization plugin, generates XML files: SiteMap, Google Merchant Feed, Yandex Market

Link [platform-plugin-seo](https://github.com/0x12f/platform-plugin-seo)

### ClearCache
Plugin for clearing data cache

Link [platform-plugin-clearcache](https://github.com/0x12f/platform-plugin-clearcache)

### TradeMaster
The plugin implements the functionality of integration with the merchant and warehouse accounting system

Link [platform-plugin-tm](https://github.com/0x12f/platform-plugin-tm)

### Commerce ML
The plugin implements the functionality of integration with 1C through the Commerce ML 3 protocol.

Link [platform-plugin-cml](https://github.com/0x12f/platform-plugin-cml)