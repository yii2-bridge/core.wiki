Now, in your project config you can override bridge views. For example:

```php
'components' => [
    'view' => [
        'theme' => [
            'pathMap' => [
                '@bridge/views' => '@app/views/bridge'
            ]
        ]
    ],
]
```