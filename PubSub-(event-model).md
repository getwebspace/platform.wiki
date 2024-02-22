##### Table of Contents  
[Overview](#overview)   
[Events name](#list)   
[Example](#example)   

<a name="overview"><h2>Overview</h2></a>
Since version 2.0, all controllers raise an event when interacting with them.

#### SRC
[/src/Application/PubSub.php](https://github.com/getwebspace/platform/blob/master/src/Application/PubSub.php)

<a name="list"><h2>Events name</h2></a>
All events have their own name according to a given pattern: [layer]:[entity]{:[subentity]}:[action], where:  
1. `layer` - one of: `auth`, `common`, `cup`, `plugin` or `api`;  
2. entity - model name;  
3. subentity - sub model name;  
4. action - produced action (such as the `list`, `add`, `edit`, `delete`, and other `login`, `register`, `send`, `upload`).  
  
Example: `api:[entity]:create`, `api:[entity]:edit`, `plugin:order:payment`, `auth:user:logout`, `common:user:login`, `cup:catalog:attribute:create`, `cup:catalog:order:delete`, `common:file:upload`, `task:mail:send`

<a name="example"><h2>Example</h2></a>
Take a look at the code in [src/Application/Actions/Cup/Catalog/Category/CategoryUpdateAction.php:47](https://github.com/getwebspace/platform/blob/master/src/Application/Actions/Cup/Catalog/Category/CategoryUpdateAction.php#L47)
```php
$this->container->get(\App\Application\PubSub::class)->publish('cup:catalog:category:edit', $category);
```

In plugin constructor:
```php
$this
    ->subscribe(
        ['cup:catalog:data:import', 'cup:catalog:category:add', 'cup:catalog:category:edit', 'cup:catalog:category:delete', 'cup:catalog:product:add', 'cup:catalog:product:edit', 'cup:catalog:product:delete'],
        function (mixed $model) {
            // some action
        }
    )
```